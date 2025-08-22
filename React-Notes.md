# Summary
This page will be used to document all the tools used in the application

## `useMemo()`
To optimize performance, `useMemo()` is used to keep algorithms from repeating when they don't need to. This is used when an algorithm is needed to be ran without recomputing the results every re-render by caching the results. The result is only re-rendered when the props changed. 

More Information and Examples
[Free Code Camp useMemo](https://www.freecodecamp.org/news/how-to-work-with-usememo-in-react/)