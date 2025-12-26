# Backup & DR (Disaster Recovery) Implementation Plan
**Managing Cluster (grc-managingcluster) - Automated Backup System**

- **Date:** December 9, 2025
- **Cluster:** grc-managingcluster (157.180.19.33)
- **Timeline:** 10 business days
- **RTO (Recovery Time Objective):** 4 hours
- **RPO (Recovery Point Objective):** 1 hour

---

## 1. Executive Summary

### Goal
Automated backup system for managing cluster and databases using Argo Workflows + Hetzner Object Storage

### Approach
- **Automation:** Argo Workflows with CronWorkflows
- **Storage:** Hetzner Object Storage (S3-compatible)
- **Retention:** Automated cleanup policies
- **Testing:** Monthly restore validation

### Success Criteria
- All backups running automatically on schedule
- Successfully stored in Hetzner Object Storage
- Tested restore procedures
- RTO: 4 hours, RPO: 1 hour

---

## 2. Backup Strategy

| Component | Schedule | Retention | Est. Size | Storage Path |
|-----------|----------|-----------|-----------|--------------|
| Cluster etcd | Every 6h | 7 days | 500MB | /etcd/ |
| MongoDB | Daily 02:00 | 14 days | 5GB | /mongodb/ |
| PostgreSQL | Daily 03:00 | 14 days | 3GB | /postgresql/ |
| Redis | Every 6h | 3 days | 100MB | /redis/ |
| PVCs | Daily 04:00 | 30 days | Variable | /pvc/ |

---

## 3. Architecture

```
┌─────────────────────────────────────┐
│      Argo Workflows (Automation)    │
│                                     │
│  ┌────────┐  ┌────────┐  ┌────────┐│
│  │ etcd   │  │   DB   │  │  PVC   ││
│  │Workflow│  │Workflow│  │Workflow││
│  └───┬────┘  └───┬────┘  └───┬────┘│
│      │           │           │     │
│      └───────────┴───────────┘     │
│                  │                 │
│                  ▼                 │
│      ┌──────────────────────┐     │
│      │ Hetzner Object Store │     │
│      │   (S3 Compatible)    │     │
│      └──────────────────────┘     │
└─────────────────────────────────────┘
```

---

## 4. Implementation Phases

### Phase 1: Infrastructure Setup (Day 1-2)

**Hetzner Object Storage**
- Create bucket: digrc-backups
- Generate S3 credentials
- Configure folder structure
- Test connectivity

**Argo Workflows**
- Deploy Argo to cluster
- Install Argo CLI
- Configure RBAC
- Verify UI access

**Secrets**
- Create S3 credential secrets
- Create database credential secrets
- Verify secret access

---

### Phase 2: Workflow Development (Day 3-5)

**Cluster Etcd Backup**
- Create etcd snapshot on master
- Upload to S3 /etcd/
- Retention: 7 days
- Schedule: Every 6 hours

**MongoDB Backup**
- Run mongodump
- Compress backup
- Upload to S3 /mongodb/
- Retention: 14 days
- Schedule: Daily 02:00 UTC

**PostgreSQL Backup**
- Run pg_dump with compression
- Upload to S3 /postgresql/
- Retention: 14 days
- Schedule: Daily 03:00 UTC

**Redis Backup**
- Trigger BGSAVE
- Copy RDB file
- Upload to S3 /redis/
- Retention: 3 days
- Schedule: Every 6 hours

**PVC Backup**
- Archive volume data
- Upload to S3 /pvc/
- Retention: 30 days
- Schedule: Daily 04:00 UTC

---

### Phase 3: Testing & Validation (Day 6-7)

**Unit Testing**
- Test each workflow individually
- Verify S3 uploads
- Check file naming
- Validate retention cleanup

**Integration Testing**
- Run all workflows together
- Monitor resource usage
- Check for conflicts
- Verify schedules

**Restore Testing**
- Test etcd restore
- Test MongoDB restore
- Test PostgreSQL restore
- Test Redis restore
- Test PVC restore
- Document issues

---

### Phase 4: Monitoring & Alerting (Day 8-9)

**Workflow Monitoring**
- Track workflow status
- Configure failure alerts
- Monitor execution time
- Track resource usage

**Storage Monitoring**
- Monitor S3 bucket size
- Track storage costs
- Set capacity alerts
- Verify retention execution

**Health Checks**
- Daily backup verification
- Weekly size validation
- Monthly restore testing

---

### Phase 5: Documentation & Handoff (Day 10)

**Documentation**
- Workflow architecture
- Restore procedures
- Troubleshooting guide
- Runbook

---

## 5. Technical Requirements

### Infrastructure
- Argo Workflows installed in grc-managingcluster
- Hetzner Object Storage account
- 100GB temporary workflow storage
- Network connectivity to S3 (from 157.180.19.33)

### Storage
- Hetzner Object Storage bucket (200GB initial)
- Monthly storage: 130GB
- Network bandwidth: Max 10GB/day uploads

### Access
- Managing cluster admin access
- Hetzner Cloud account
- Database credentials
- S3 API credentials

---

## 6. Disaster Recovery

### Complete Cluster Failure
1. Provision new Hetzner servers
2. Install K3s cluster
3. Restore etcd snapshot from S3
4. Install Argo and restore apps
5. Restore databases
6. Restore PVCs
7. Verify services

**Expected Time:** 4 hours

### Database Corruption
1. Stop application
2. Download backup from S3
3. Restore database
4. Verify integrity
5. Restart application

**Expected Time:** 1 hour

### Single Node Failure
1. Drain node
2. Provision new node
3. Join cluster
4. Verify pods

**Expected Time:** 30 minutes

---

## 7. Monitoring Plan

### Daily
- Verify workflows completed
- Check backup file sizes
- Monitor S3 uploads
- Review logs

### Weekly
- Test random restore
- Review storage usage
- Check for errors
- Update docs if needed

### Monthly
- Full restore test
- Review costs
- Team training
- Update DR docs

### Quarterly
- Complete DR drill
- Review RTO/RPO
- Assess effectiveness
- External audit

---

## 8. Success Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| Backup success rate | 99% | Completed/Total |
| RTO | 4 hours | Disaster to operational |
| RPO | 1 hour | Backup frequency |
| Storage usage | <200GB | S3 bucket size |
| Restore success | 100% | Monthly tests |

---

## 9. Risk Assessment

| Risk | Impact | Mitigation |
|------|--------|------------|
| Workflow failures | High | Retry logic, alerts |
| S3 connectivity | Medium | Local fallback |
| Storage capacity | Medium | Monitoring, alerts |
| Database locks | Low | Off-peak scheduling |
| Untested restores | High | Monthly testing |

---

## 10. Rollback Plan

**Phase 1 Failure:**
- Delete bucket
- Uninstall Argo
- Document issues
- Continue manual backups

**Phase 2 Failure:**
- Disable workflows
- Keep Argo installed
- Fix issues
- Retry deployment

**Phase 3 Failure:**
- Fix identified issues
- Retest thoroughly
- Delay go-live
- Update procedures

---

## 11. Dependencies

### External
- Hetzner Object Storage availability
- S3 API reliability
- Network connectivity

### Internal
- Cluster stability
- Database availability
- Team availability

---

## 12. Timeline

**Week 1:**
- Mon-Tue: Infrastructure setup
- Wed-Fri: Workflow development
- Sat-Sun: Buffer

**Week 2:**
- Mon-Tue: Testing
- Wed-Thu: Monitoring setup
- Fri: Documentation & training

**Go-live:** End of Week 2

---

## 13. Contact Information

**Primary:** DevOps Team
**Emergency:** [Emergency contact]
**Hetzner Support:** https://www.hetzner.com/support

**Escalation:**
1. DevOps Engineer: Shahroz Akbar (0-30 min)
2. CTO: Sam (1-2 hours)
3. External Support (2+ hours)

---

**Document Version:** 2.0 (Concise)
**Author:** DevOps Team
**Last Updated:** December 9, 2025
**Next Review:** January 9, 2026
**Status:** Pending Approval
