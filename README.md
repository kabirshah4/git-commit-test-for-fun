# git commit test (for fun)

A repo with **1,000,000+ commits**, made just to see how git and GitHub handle a huge history.

- Every commit except this one is empty ("commit 1" through "commit 1000000").
- They were generated in about 14 seconds with `git fast-import`.
- They're authored by a placeholder "Demo" identity, so they aren't anyone's real work.

Try it:

```sh
git clone https://github.com/kabirshah4/git-commit-test-for-fun.git
git rev-list --count HEAD
```
