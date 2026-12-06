---
version: 0.139.1
templates: [repo-turbo, updates]
tenant: plexus
publishes_packages: false
private_packages_scope: ''
ci_strategy: github
ci_overlay: none
pr_reviewers: davidjalbers
update_max_age: 7
ci_service_account: true
postgres: ""
turbo_cache_host: ""
repo: web
environments:
  production:
    promotes_from: main
    auto_promote: true
---
