# 0.8.3

**Breaking:** `backend.image.imagePullPolicy` and `frontend.image.imagePullPolicy` are removed: use `backend.image.pullPolicy` and `frontend.image.pullPolicy`.

The chart used two keys for the same setting. The backend Deployment read `imagePullPolicy` while the CMS and metadata CronJobs read `pullPolicy`, and the frontend Deployment read `imagePullPolicy` while its default was `pullPolicy`. Setting one key left the other workloads on `IfNotPresent`, so the CronJobs could run a stale cached image of a moving tag such as `:dev`. All templates now read `image.pullPolicy`.

# 0.8.2

Add a backend `startupProbe` (up to 3 minutes) and make the backend startup, liveness and readiness probes configurable (`backend.startupProbe`, `backend.livenessProbe`, `backend.readinessProbe`). The backend takes ~30s to start its workers, so the liveness probe killed it before it was up.

# 0.8.1

Upgrade the phoenix-helm dependency from 2.0.35 to 2.0.44 (Phoenix 11.38.0). Since 2.0.43 the Phoenix Deployment is no longer a `pre-install,pre-upgrade` Helm hook ([Arize-ai/phoenix#9486](https://github.com/Arize-ai/phoenix/pull/9486)). ArgoCD ran it as a PreSync hook before its PVC, secret and configmap existed, which deadlocked first installs.

# 0.5.0

Expose WordPress CMS configuration (CMS_BASE_URL and related keys) through values and secrets so the backend can be configured from the chart.
