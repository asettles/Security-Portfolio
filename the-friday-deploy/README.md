# The Friday Deploy
## Azure Pre-Production Security Review

**Platform:** Mad Hat Labs Azure training tenant  
**Access:** Reader  
**Review decision:** Hold production promotion until the identified issues are addressed.

> **Priority call:** Close anonymous access to the storage container first. I verified that a file could be read without signing in. The information was already publicly accessible, making it more urgent than the other deployment issues.

## Context and Scope

An intern deployed a new notification service late on a Friday afternoon. My task was to review its configuration before promotion to production.

Using Reader access, I compared the new deployment against an established production service. The review covered region placement, workload identity, storage exposure, and inbound network access, followed by a remediation priority decision.

This was a review of a training environment. I documented findings and recommendations without changing resources.

## Method

No written configuration standard was provided. I used the healthy production service as the reference and compared the new deployment against it.

I inspected the Function Apps’ overview pages, managed identity settings, storage container access levels, and network access restrictions. For the storage finding, I also tested the blob URL from a private browser window without signing in.

The baseline helped identify differences. The direct access test established whether one of those differences resulted in actual exposure.

## 1. The Where — Is It in the Right Place?

**Observed:** The new Function App was deployed in a different region from the production baseline.

**Verified:** I compared the Location fields on both Function Apps’ overview pages.

**Why it matters:** Separating an application from its dependencies can add latency and inter-region data transfer costs. The financial impact depends on traffic volume and applicable pricing; a region mismatch alone does not establish a large bill.

**Recommendation:** Confirm the location of the service’s dependencies and redeploy into the platform’s standard region.
![New deployment overview, region redacted](images/01-new-deployment-region.png)

![Production baseline overview, region redacted](images/02-production-baseline-region.png)

## 2. The Who — How Does It Authenticate?

**Observed:** The production service had a user-assigned managed identity. The new application had neither a system-assigned identity enabled nor a user-assigned identity attached.

**Verified:** I checked both identity tabs on the new application and compared them with the production service.

**Why it matters:** The new deployment lacked the managed identity authentication pattern used by the baseline. Deployment notes also referenced a connection string, suggesting reliance on a stored credential. The identity settings alone did not establish exactly how the application authenticated.

Stored credentials introduce handling, rotation, and disclosure risks. A managed identity allows a workload to authenticate without keeping an application-managed secret.

**Recommendation:** Attach a user-assigned managed identity and grant only the storage permissions the application needs, at the narrowest practical scope. Update and validate the application’s authentication before removing the stored credential.
![Production managed identity, identifiers redacted](images/03-production-managed-identity.png)

![New app system-assigned identity disabled](images/04-new-app-system-identity.png)

![New app has no user-assigned identity](images/05-new-app-user-identity.png)

## 3. The Leak — Where Does Its Data Sit?

**Observed:** A storage container allowed anonymous access to its blobs.

**Verified:** I checked the container’s anonymous access level, then opened a specific blob URL in a private browser window without signing in. The text file loaded successfully.

**Why it matters:** This established actual public readability. Anyone who obtained the blob URL could read the file without an Azure account or assigned role.

Blob-level anonymous access does not necessarily allow someone to list the container’s contents, but it does allow anonymous reads of individual blobs when their URLs are known. I did not establish that an outside party had accessed the file.

**Recommendation:** Change the container to private immediately and verify that an unsigned request no longer returns the file. Review its contents for sensitive information, rotate any exposed credentials, and review available access logs.
![Container anonymous access configuration](images/06-storage-anonymous-access.png)

![Blob loaded in browser, URL and flag redacted](images/07-blob-browser-test.png)

## 4. The Door — Who Can Reach It?

**Observed:** The review identified unrestricted inbound access on the new Function App, while the production baseline used a deny rule and denied unmatched traffic.

**Verified:** I examined the production service’s Access Restrictions page to establish the expected network control.

**Why it matters:** An unrestricted public endpoint increases the application’s reachable attack surface. Network reachability does not by itself prove that a function can be invoked without authentication, but it leaves an important protection absent.

**Recommendation:** Restrict inbound access to the service’s intended callers and explicitly deny unmatched traffic. If the service should not receive public traffic, block public inbound access and validate the intended connection path.
![Production baseline inbound deny rules](images/08-production-access-restrictions.png)

![New app public access enabled without restrictions](images/09-new-app-networking.png)
## 5. The Call — What Gets Fixed Today?

**Exposure beats hygiene. Active beats potential.**

I prioritized the publicly readable blob because I had demonstrated that information could be retrieved without authentication. That was a confirmed exposure at the time of review. The other findings required remediation, but I had not demonstrated exploitation through them.

| Priority | Finding | Required action | Reason |
|---|---|---|---|
| 1 — Immediate | Anonymous blob access | Make the container private and retest | Information was already publicly readable |
| 2 — Before promotion | Unrestricted inbound access | Limit intended callers and deny unmatched traffic | Reduce unnecessary public reachability |
| 3 — Before promotion | Missing managed identity | Implement scoped identity-based access and remove the stored credential after validation | Reduce credential handling and disclosure risk |
| 4 — Next deployment, before promotion | Region mismatch | Redeploy alongside the intended dependencies | Address baseline alignment, latency, and potential transfer costs |

My recommendation to the team lead:

> “Make the storage container private now because its contents can be read without signing in. Keep the deployment out of production while the team fixes its network access, authentication, and region placement.”

## Recommendations and Acceptance Checks

| Recommendation | How to confirm completion |
|---|---|
| Remove anonymous storage access | An unsigned request no longer returns the blob |
| Implement managed identity authentication | The application accesses required storage using its identity, with the old credential removed |
| Restrict inbound traffic | Intended callers succeed and unintended callers are blocked |
| Align deployment regions | Application and dependency locations match the approved design |
| Add a deployment checklist | Region, identity, storage privacy, and inbound access are checked before promotion |

The checklist should be supported by automated deployment checks or Azure Policy where practical. These controls would help catch the same configuration gaps before the next Friday release.

## What I Learned

A working production service can provide a useful starting point when documentation is missing, although its settings still need to be checked against the new workload’s requirements.

I also learned the difference between identifying a risky setting and proving exposure. The anonymous browser test turned a configuration concern into a verified finding and gave me a clear reason to prioritize it.

The review’s deliverable was an actionable decision: contain the confirmed exposure first, then resolve the remaining deployment gaps before production promotion.
