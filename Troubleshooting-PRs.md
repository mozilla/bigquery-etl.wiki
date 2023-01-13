Failures in:

### Verify DAGs Up to Date

- **On changes to a DAG besides the one you're working on**

Example:
<img width="1066" alt="Screen Shot 2023-01-13 at 3 59 55 PM" src="https://user-images.githubusercontent.com/5744164/212427231-af42c0ad-6695-447d-89f1-a3a167ca7bac.png">

`.\bqetl dag generate <specific dag>` only updates the task in the tag, even if it has dependencies. If those dependencies require updates, too, they also need to be generated. So you need to run the command again for the task that yours depends on.

### Pull Down Private SQL Content

- **With an authentication error**

Example: 
<img width="1460" alt="Screen Shot 2023-01-13 at 4 03 11 PM" src="https://user-images.githubusercontent.com/5744164/212427674-8fee53ba-851b-4170-8c16-d3601b913d3d.png">

If this happens and you haven't rebased in 48 hours, rebase. We're rotating authentication keys on a two-day basis, so yours are out of date. Of note: once you cannot authenticate, you may also see import errors in other CI steps:

<img width="1534" alt="Screen Shot 2023-01-13 at 4 04 55 PM" src="https://user-images.githubusercontent.com/5744164/212427831-96e15002-06f5-4e00-bae0-b9e249b10049.png">


