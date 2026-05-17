# Monitoring Setup Task

**Task Type:** Observability  
**Priority:** High  
**Estimated Time:** [X] hours

---

## Task Summary
[One sentence description of monitoring setup]

## Monitoring Stack

**Components:**
- [ ] Application Performance Monitoring (APM)
- [ ] Infrastructure Monitoring
- [ ] Log Aggregation
- [ ] Error Tracking
- [ ] Uptime Monitoring

**Tools:**
| Purpose | Tool |
|---------|------|
| APM | [Datadog/New Relic/Sentry] |
| Logs | [CloudWatch/ELK/Loki] |
| Metrics | [Prometheus/Grafana] |
| Uptime | [Better Uptime/Pingdom] |

## Metrics to Monitor

### Application Metrics
| Metric | Threshold | Alert |
|--------|-----------|-------|
| Response time (P95) | < [X]ms | Alert if > [Y]ms |
| Error rate | < [X]% | Alert if > [Y]% |
| Request volume | - | Track trends |

### Infrastructure Metrics
| Metric | Threshold | Alert |
|--------|-----------|-------|
| CPU usage | < [X]% | Alert if > [Y]% |
| Memory usage | < [X]% | Alert if > [Y]% |
| Disk usage | < [X]% | Alert if > [Y]% |

### Business Metrics
| Metric | Threshold | Alert |
|--------|-----------|-------|
| Signups | Track daily | Alert if drop > [X]% |
| Revenue | Track daily | Alert if drop > [X]% |
| Conversions | Track daily | Alert if drop > [X]% |

## Alert Configuration

**Alert Channels:**
- [ ] Email
- [ ] Slack
- [ ] PagerDuty
- [ ] SMS (critical only)

**Alert Rules:**
```yaml
- name: high_error_rate
  condition: error_rate > 5%
  duration: 5m
  severity: critical
  notification:
    - slack: '#alerts'
    - email: ops@company.com
```

## Dashboards

- [ ] Overview dashboard (key metrics)
- [ ] Application performance
- [ ] Infrastructure status
- [ ] Business metrics
- [ ] User journey tracking

---

**Created:** [Date]
**Task ID:** [TASK-MON-XXXX]