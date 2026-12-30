# Code Review & Software Engineering AI Assessment Checklist

Applies to: **DataAnnotation Coding**, **Turing**, **Anyone AI**, **micro1 (engineering roles)**, **Mercor (SWE roles)**, and **AfterQuery (coding pools)**.

Interactive free Python code-review practice task (graded against an answer key):
https://aitraining.jobs/practice/dataannotation?field=software&src=gh-practice&utm_source=github&utm_medium=prep-repo&utm_campaign=specialist-practice-2027&utm_content=checklist-swe

## What Reviewers Actually Flag

1. **Silent correctness bugs over style.** Code that compiles and runs cleanly on happy paths but returns wrong outputs on edge cases (off-by-one pagination slices, empty lists, `page <= 0`, `per_page <= 0`, negative offsets, `None`/null inputs, timezone/DST transitions, integer overflow, floating-point rounding) matters far more than formatting opinions.
2. **State leaks and mutability.** Mutable default arguments in Python (`seen=[]`), shared module-level caches, or mutating caller inputs in place.
3. **Security and injection boundaries.** Unparameterized SQL string interpolation, missing auth/ownership checks, unvalidated redirects, or unhandled race conditions in async batch imports.
4. **Minimal reproducible failing inputs.** Never just write "the pagination math is wrong." State the exact input (for example `paginate([1, 2, 3], page=0, per_page=2)`), the buggy output the code returns, the expected output, and the exact fix.
5. **Independent verification of library calls.** AI models routinely invent method names, swap argument order, or assume deprecated defaults. Verify every standard-library and framework call before declaring a snippet correct.

## Practice Next

- Turing coding & AI interview practice: https://aitraining.jobs/practice/turing?field=software&src=gh-practice&utm_source=github&utm_medium=prep-repo&utm_campaign=specialist-practice-2027&utm_content=checklist-turing
- Anyone AI technical screen practice: https://aitraining.jobs/practice/anyone-ai?field=software&src=gh-practice&utm_source=github&utm_medium=prep-repo&utm_campaign=specialist-practice-2027&utm_content=checklist-anyone
