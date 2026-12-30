# EnMoDS Web Reporting API Timeout Incident

**Date reported:** September 28, 2026

**Date resolved:** December 30, 2026

**Environment:** Production

**Application:** EnMoDS Web Reporting

**Status:** Resolved and verified

## Problem

The Web Reporting API returned HTTP 504 Gateway Timeout when report generation exceeded approximately 30 seconds.

The issue affected the public production hostname:

https://enmodswr.nrs.gov.bc.ca

The backend was configured to allow exports to run for up to five minutes.

## Root cause

The production vanity Route, `web-reporting-vanity`, did not have an explicit HAProxy timeout annotation.

Consequently, the Route inherited a shorter timeout that terminated long-running API requests.

The standard production Route already had a 15-minute timeout and did not exhibit the problem.

## Resolution

Updated the following OpenShift resource:

```yaml
Namespace: d23a53-prod
Kind: Route
Name: web-reporting-vanity
``` 

Added:
```yaml
metadata:
  annotations:
    haproxy.router.openshift.io/timeout: 15m
```

This makes the production vanity route match the standard production route and the standard test route, which both had this and both worked.

No application code changes or Pod restarts were required.

## Verification

Used the API endpoint:

`/api/v1/search/downloadReport?locationName=E209381`

The production vanity Route successfully completed an export that previously failed.

## Important operational note

The vanity Route appears to have been created outside the current Helm release.

The timeout annotation was applied directly in OpenShift.

If the vanity Route is recreated, this annotation must be restored.

## Recommended follow-up

Manage the vanity Route declaratively through the application's Helm chart or another approved infrastructure-as-code mechanism.
