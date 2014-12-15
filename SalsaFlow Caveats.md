AKA what you should be aware of when using SalsaFlow.

## Review Board ##

* Do not use **Fix it, then Ship it!** (mark the review request as `Ship It` and leave some review issues open) because there is no way to hook into RB to know when the open issues are marked as fixed. So there is no way to get echo when the review request is actually really closed...