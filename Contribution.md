## GIT FLOW

I think that we could use the GitHub flow and about the versioning. 

## VERSIONING 

Suppose that we want to create a wrapper for `rxjs` library at version `5.0.0`. Assuming that the library wrapped is following the semantic versioning, this means that we have `{major}.{minor}.{revision}` and that our binding will work for any of the `5.0.*`.

So I was thinking to follow the wrapped library version, but using the `minor` as our control. For example, we will use the `rxjs@{major}.{minor}.{ignored}` to be mapped by the `kodando-rxjs@{major}.{minor}.0+`.

## BRANCHING

We could branching by library. So, if we want to create a new wrapper for rxjs, we will create the new project based on a template project (We can discuss about it too) following the git flow and versioning definitions defined above.

...CONTINUE