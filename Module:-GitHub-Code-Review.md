It is possible to use GitHub for code reviews by specifying

```yaml
code_review_tool: "github"
```

in the local configuration file.

The review process is not the typical GitHub one since this module implements the review process by using special review issues instead of pull requests. The module works in this way so that we don't need to group the commits for the given story on a single git branch and do pre-merge review.