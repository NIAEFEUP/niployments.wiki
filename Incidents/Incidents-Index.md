# Incident Reports

Post-incident reports for production outages and near misses. Each report records the impact, root cause, resolution, and the preventive actions that came out of it.

## Reports

- 2026-12-05, Critical, resolved: [Cluster API down: SELinux policy desync and etcd quorum loss](2026-12-05-Cluster-API-Down-SELinux-Etcd)
- 2026-09-21, High, resolved: [Harbor replica PVC not mounted](2026-09-21-Harbor-Replica-PVC-Not-Mounted)
- 2026-06-09, High, resolved: [PostgreSQL replica read-only filesystem](2026-06-09-PostgreSQL-Read-Only-Filesystem)

## Report structure

1. Summary: what broke, for whom, and how it looked.
2. Root cause: the mechanism that produced the failure.
3. Resolution: the commands or actions that restored service.
4. Prevention: changes that reduce the chance of recurrence.

Related pages: [Troubleshooting & PVC Recovery](Troubleshooting), [Architecture & Dependencies](Architecture-and-Dependencies).
