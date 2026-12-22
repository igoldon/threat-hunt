# 🎯 threat-hunt

> I find the ghosts hiding in your logs.

Log threat-hunting engine: Sigma-style detection rules, anomaly scoring, IOC correlation.

## Features
- 📜 Sigma-style YAML rules, hot-reloadable
- 🧠 Baseline anomaly detection per host/user
- 🔗 IOC correlation across log sources
- 🚨 Alert export: webhook / syslog / JSON

## Quick start
```bash
python -m threat_hunt hunt --logs /var/log/auth.log --rules rules/
```
