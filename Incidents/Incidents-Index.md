# Incident Reports

Post-incident reports for production outages and near misses. Each report records the impact, root cause, resolution, and the preventive actions that came out of it.

## Reports

- 2026-12-05, Critical, resolved: [[Incidents/2026-12-05-Cluster-API-Down-SELinux-Etcd|Cluster API down: SELinux policy desync and etcd quorum loss]]
- 2026-09-21, High, resolved: [[Incidents/2026-09-21-Harbor-Replica-PVC-Not-Mounted|Harbor replica PVC not mounted]]
- 2026-06-09, High, resolved: [[Incidents/2026-06-09-PostgreSQL-Read-Only-Filesystem|PostgreSQL replica read-only filesystem]]

## Report structure

1. Summary: what broke, for whom, and how it looked.
2. Root cause: the mechanism that produced the failure.
3. Resolution: the commands or actions that restored service.
4. Prevention: changes that reduce the chance of recurrence.

Related pages: [[Troubleshooting|Troubleshooting & PVC Recovery]], [[Architecture-and-Dependencies|Architecture & Dependencies]].
