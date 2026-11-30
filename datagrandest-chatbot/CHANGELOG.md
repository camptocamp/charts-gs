# 0.8.1

Upgrade the phoenix-helm dependency from 2.0.35 to 2.0.44 (Phoenix 11.38.0). Since 2.0.43 the Phoenix Deployment is no longer a `pre-install,pre-upgrade` Helm hook ([Arize-ai/phoenix#9486](https://github.com/Arize-ai/phoenix/pull/9486)). ArgoCD ran it as a PreSync hook before its PVC, secret and configmap existed, which deadlocked first installs.

# 0.5.0

Expose WordPress CMS configuration (CMS_BASE_URL and related keys) through values and secrets so the backend can be configured from the chart.
