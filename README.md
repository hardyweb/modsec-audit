# ModSec Audit Tool

A tool for analyzing ModSecurity audit logs with statistics, GeoIP lookups, and a web dashboard.

## Features

- Parse ModSecurity audit logs
- Filter alerts by date range
- Identify false positives (private IP addresses)
- GeoIP lookups for alerting IP addresses
- Generate statistics on alerts
- Web dashboard for visualizing alerts and statistics

## Usage

```
modsec-audit.exe -logfile=/path/to/modsec_audit.log [options]
```

### Options

- `-logfile`: Path to modsec_audit.log (required)
- `-start`: Start date (YYYY-MM-DD) for filtering alerts
- `-end`: End date (YYYY-MM-DD) for filtering alerts
- `-geoip`: Path to GeoIP database file (GeoLite2-City.mmdb)
- `-stats`: Path to save statistics JSON file
- `-dashboard`: Start dashboard server after processing
- `-periodic`: Enable periodic parsing mode
- `-interval`: Interval for periodic parsing (default: 10s)

### Examples

Parse all alerts:
```
modsec-audit.exe -logfile=modsec_audit.log
```

Parse alerts within a date range:
```
modsec-audit.exe -logfile=modsec_audit.log -start=2023-01-01 -end=2023-12-31
```

Parse alerts with GeoIP lookups:
```
modsec-audit.exe -logfile=modsec_audit.log -geoip=GeoLite2-City.mmdb
```

Generate statistics and save to file:
```
modsec-audit.exe -logfile=modsec_audit.log -stats=statistics.json
```

Start dashboard after processing:
```
modsec-audit.exe -logfile=modsec_audit.log -dashboard
```

Periodically parse the log file:
```
modsec-audit.exe -logfile=/var/www/modsec_audit.log.1 -periodic -interval=30s
```

## Windows Usage

On Windows, use backslashes or forward slashes for paths:

**Command Prompt:**
```
modsec-audit.exe -logfile=C:\logs\modsec_audit.log
modsec-audit.exe -logfile="C:\Program Files\nginx\logs\modsec_audit.log"
```

**PowerShell:**
```
modsec-audit.exe -logfile=C:\logs\modsec_audit.log
modsec-audit.exe -logfile="C:\Program Files\nginx\logs\modsec_audit.log"
```

**PowerShell with date range:**
```
modsec-audit.exe -logfile=C:\logs\modsec_audit.log -start=2023-01-01 -end=2023-12-31
```

**Dashboard on Windows:**
```
modsec-audit.exe -logfile=C:\logs\modsec_audit.log -dashboard
```

Open `http://localhost:7681` in your browser to view the dashboard.

## Dashboard

When using the `-dashboard` flag, a web server will start on port 7681. Visit `http://localhost:7681` to view the dashboard with:

- Alert details table
- Statistics summary
- Top countries
- Top IP addresses

## Dependencies

- [GeoIP2 Go](https://github.com/oschwald/geoip2-golang) for GeoIP lookups

To install dependencies:
```
go mod tidy
```

## GeoIP Database

To use GeoIP functionality, you'll need a GeoIP database file. You can download a free GeoLite2 City database from MaxMind:

1. Sign up at [MaxMind](https://www.maxmind.com/en/geolite2/signup)
2. Download the GeoLite2 City database
3. Use the `-geoip` flag to specify the path to the database file