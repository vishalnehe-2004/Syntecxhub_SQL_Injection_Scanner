# SQL Injection Scanner

A simple Python script to test web applications for SQL injection vulnerabilities using common payloads.

## Features

- Tests multiple SQL injection payloads (24+ common patterns)
- Detects vulnerabilities by checking for SQL error messages across multiple databases
- Concurrent scanning with thread pool (3 workers for optimal rate limiting)
- Built-in rate limiting (0.5 seconds between requests)
- URL encoding of payloads to handle special characters
- Comprehensive error handling and logging
- Logs results to `report.txt` with timestamps

## Requirements

- Python 3.x
- requests library

Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

1. Ensure you have permission to test the target application.
2. Run the scanner:
```bash
python scanner.py <target_url>
```
Example:
```bash
python scanner.py http://localhost/dvwa/vulnerable.php?id=1
```

## Notes

- The scanner automatically URL-encodes payloads to handle special characters
- Rate limiting prevents overwhelming target servers
- Connection errors are displayed but don't stop the scan
- Only vulnerabilities are logged to report.txt

## Ethical Use

This tool is intended for educational purposes and testing on applications you own or have explicit permission to test. Do not use on production systems or without authorization.

Recommended targets:
- DVWA (Damn Vulnerable Web Application)
- Local development environments
- Authorized penetration testing engagements

## Files

- `scanner.py`: Main scanning script
- `payloads.txt`: List of SQL injection payloads
- `requirements.txt`: Python dependencies
- `report.txt`: Generated log file with scan results

## Disclaimer

Use responsibly. Unauthorized testing may violate laws and terms of service.