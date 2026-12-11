---
layout: post
title: "DevOps - The Power of 10: Writing Code Like It Has to Fly"
date: 2026-12-11 16:50:47 +00
categories: devops code
tags: nasa safety flight-software code-review static-analysis reliability
---

A bug in a web app is an inconvenience. A bug in a flight control system can bring down an aircraft. The rules for the second kind are surprisingly useful for the first.

I write web services and data pipelines. I do not work on flight software. But I have read the Power of 10 more than once, and it changed how I review ordinary code. Writing code like it has to fly does not mean pretending the stakes are the same. It means borrowing the discipline. The rules are blunt, they are old, and they are still a good lens.

## Where the Rules Come From

In 2006, Gerard J. Holzmann of the NASA/JPL Laboratory for Reliable Software published the Power of 10. The paper is short. The rules target C. They are meant to remove the habits that make code hard to review or analyse, and they became part of the JPL coding standard alongside MISRA C.

The rules have a reputation because of the Toyota unintended acceleration investigation. NASA found at least 243 violations of the rules in the electronic throttle control firmware. That does not prove the violations caused the crashes. It shows how far production code can drift from a discipline that a safety review needs.

The rules are not about clever code. They are about code that another person can read, bound, and test.

## The Ten Rules, in Practice

The original rules are written for C. The wording below is mine. The code samples use Go, but the rules are not about Go. They are about structure, bounds, and trust.

**1. Keep the control flow simple.** No `goto`, no recursion. If your language has `goto`, you do not need it. Use a loop and an explicit stack in a parser. Return early. Do not use exceptions or panics for ordinary control flow. If you need recursion, bound it and test the bound.

**2. Bound every loop.** Every loop has a cap you can state. Page size, batch size, retries, lines, depth. An unbounded `for` or `while` in a handler or a worker is a defect, even if the data is small today.

**3. Bound memory after start-up.** If your language has manual memory, do not allocate after initialisation. If it has a garbage collector, the syntax does not apply, but the intent does: every cache, buffer, upload, and collection needs a ceiling. A global map that only grows is a leak with a nice name. Use a size limit and, where freshness matters, a TTL. Or stream the data.

**4. Keep functions short.** About 60 lines. A view or a handler can be longer, but split it by responsibility. If the function needs a paragraph to explain which half does what, it is two functions.

**5. Assert the invariants.** Some languages have `assert`; some do not. Use explicit checks and return errors. Validate at the boundary, then check the state inside. At least two invariants per function. A crash is not an assertion; it is a last resort. A type check does not count. An assertion is a statement about what must be true, not a comment about what you hope is true.

**6. Keep data in the smallest scope.** Declare values where they are used. Keep module-level mutable state out of the request path. A cache is the exception, and it is an exception you have to bound and name.

**7. Check returns and parameters.** Every non-void return is checked. Every parameter is validated. If the language returns errors, do not ignore one with a blank identifier. If it throws, do not write an empty catch. Add context and keep the cause. A silent failure is worse than a loud one.

**8. Limit the escape hatches.** Every language has a way to turn off its safety: macros, unsafe blocks, `any`, reflection, build tags, global declarations, environment variables read all over the place. Treat them like macros. Use them at the edge, with a reason. Read the environment once, at start-up, and validate it. Do not turn off the type system because a type is inconvenient.

**9. Limit the layers of trust.** No double pointers, no unsafe casts, no reflection at a trust boundary. One level of indirection and an explicit nil or null check. Do not share mutable state across a boundary without ownership. Do not pass a callback across a trust boundary without validating what it receives. The C rule is about pointers. The modern version is about ownership and indirection.

**10. Keep the build at zero warnings.** Use the strictest compiler settings, the linter, the tests, and a dependency audit. Treat a warning as an error. A warning that stays in the build is a warning nobody reads.

## What Does Not Transfer Literally

Rules 3, 8, and 9 are the ones that do not transfer literally. They describe C memory, the preprocessor, and pointers. Other languages expose these differently, or not at all.

Do not quote the C wording to justify an unsafe cast or an unbounded cache. Translate the intent, not the syntax. The rule against dynamic allocation becomes a rule about memory ceilings. The rule against macros becomes a rule about escape hatches. The rule about pointers becomes a rule about ownership and indirection.

## Where the Rules Earn Their Keep

The rules are not a uniform. Tier the code.

Tier 1 is the code that can lose data, leak data, or take the service down: auth, money, personal data, untrusted input, files, jobs, storage. Apply every rule there. Tier 2 is a view, a local script, a document. Apply the useful rules there. Do not add two assertions to a button that renders a label.

A rule set that applies to everything becomes ceremony, and ceremony gets ignored.

## A Small Example

Here is a function that fetches a result and keeps it in a cache. The code is Go. The rules are not.

```go
var cache = map[string]Result{}

func GetResult(id string) Result {
    if r, ok := cache[id]; ok {
        return r
    }
    resp, _ := http.Get("https://api.example.com/results/" + id)
    var r Result
    json.NewDecoder(resp.Body).Decode(&r)
    cache[id] = r
    return r
}
```

It works until it does not. The cache has no limit. The error from `http.Get` is ignored. The body is not closed. The status is not checked. The JSON is trusted. The map is written without a lock, so two requests can race. The context is missing, so a slow server can hold the request open.

Here is the same function after the rules.

```go
const maxCache = 500

var (
    cacheMu sync.Mutex
    cache   = map[string]Result{}
    client  = &http.Client{Timeout: 10 * time.Second} // shared; safe for concurrent use
)

func validateID(id string) error {
    if id == "" || len(id) > 64 {
        return errors.New("invalid id")
    }
    for _, c := range id {
        if !(c >= 'a' && c <= 'z' || c >= '0' && c <= '9' || c == '-') {
            return errors.New("invalid id")
        }
    }
    return nil
}

func GetResult(ctx context.Context, id string) (Result, error) {
    if err := validateID(id); err != nil {
        return Result{}, err
    }

    cacheMu.Lock()
    if r, ok := cache[id]; ok {
        cacheMu.Unlock()
        return r, nil
    }
    cacheMu.Unlock()

    req, err := http.NewRequestWithContext(ctx, http.MethodGet, "https://api.example.com/results/"+id, nil)
    if err != nil {
        return Result{}, fmt.Errorf("build request: %w", err)
    }
    resp, err := client.Do(req)
    if err != nil {
        return Result{}, fmt.Errorf("get result %s: %w", id, err)
    }
    defer resp.Body.Close()

    if resp.StatusCode != http.StatusOK {
        return Result{}, fmt.Errorf("get result %s: HTTP %d", id, resp.StatusCode)
    }

    var r Result
    if err := json.NewDecoder(resp.Body).Decode(&r); err != nil {
        return Result{}, fmt.Errorf("decode result %s: %w", id, err)
    }
    if err := r.Validate(); err != nil {
        return Result{}, fmt.Errorf("validate result %s: %w", id, err)
    }

    cacheMu.Lock()
    if len(cache) >= maxCache {
        // shortcut: clear when full; upgrade to an LRU if the hit rate matters.
        cache = map[string]Result{}
    }
    cache[id] = r
    cacheMu.Unlock()

    return r, nil
}
```

The second version is longer. It is also reviewable. The cache has a bound, the client has a timeout, the request carries a context, the errors are wrapped, the status is checked, the body is closed, and the data is validated. The cache clear is a crude bound, and the comment says so. That is the trade the Power of 10 asks for, in any language.

## Exceptions

An exception is allowed. It needs four things:

- A reason in the pull request.
- A `shortcut:` comment at the code site. State the ceiling and the upgrade path.
- A reviewer who owns the code.
- A test or a monitoring signal that catches the failure.

Do not add an exception because the rule is inconvenient. Add it because the alternative is worse and you can see the edge.

## The Honest Limit

The Power of 10 does not make code correct. It makes code easier to review, analyse, and bound. It cannot tell you that the requirement is wrong. It cannot tell you that the PDF was wrong or the race result was wrong. It cannot replace tests or judgement. It is a set of habits that makes the failure modes smaller.

That is also why it suits ordinary code. Most of us are not building flight software. We are building small services that should not fall over because a cache grew without a limit or a request was left waiting on a slow server. The stakes are lower. The discipline still pays.

The Power of 10 is not a badge. It is a lens. Use it on the code that matters, skip the ceremony where it does not, and write down the exceptions. Write like it has to fly, even when it only has to serve a request. The rules are old because the problems are old.

The original paper is G. J. Holzmann, "The Power of 10: Rules for Developing Safety-Critical Code", IEEE Computer 39(6): 95-99, 2006. The [Wikipedia page](https://en.wikipedia.org/wiki/The_Power_of_10:_Rules_for_Developing_Safety-Critical_Code) is a good summary and a useful link to the paper.
