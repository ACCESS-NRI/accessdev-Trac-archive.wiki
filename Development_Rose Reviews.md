# Reviewing Rose Suites

## Requesting a Review

```
$ rosie checkout au-aa123
$ cd ~/roses/au-aa123

# Make your changes ...

$ rose review
Review request #234 posted
https://accessdev.nci.org.au/review/r/234/
```

## Your Suite is Reviewed

## Updating the Review

```
# Make any requested fixes

$ rose review --update 234
Review request #234 posted
https://accessdev.nci.org.au/review/r/234/
```

## Ship it!

## Full Reviews vs. Incremental Reviews

```
$ rose review --revisions 456:HEAD
Review posted to https://accessdev.nci.org.au/review/r/345
```

------


We should clarify exactly how users should use the tool for the development life of a suite.

Need to decide whether we follow a pre-commit or post-commit review model or both.

eg

    Creation of Suite
    User requests a review
    Reviewers review suite.
    If reviewers have requested changes: a) Update the code in your tree and generate a new diff. b) Upload the new diff. How to do this???? c) Publish the new diff. 

Jump back to step 2.

5) If reviewers are happy with changes the approve it by selecting "Ship it"

6) User commits the suite into the the repository.

I know some of this is in the reviewboard help. But it would be helpful to have clear steps and what to do at each step.# Attachments

- [filled-review.png](https://accessdev.nci.org.au/trac/attachment/Development/Rose Reviews/filled-review.png)
- [new-review.png](https://accessdev.nci.org.au/trac/attachment/Development/Rose Reviews/new-review.png)
- [review-changes.png](https://accessdev.nci.org.au/trac/attachment/Development/Rose Reviews/review-changes.png)
- [review-list.png](https://accessdev.nci.org.au/trac/attachment/Development/Rose Reviews/review-list.png)
- [review-progress.png](https://accessdev.nci.org.au/trac/attachment/Development/Rose Reviews/review-progress.png)
