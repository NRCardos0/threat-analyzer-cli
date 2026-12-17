# Threat Analyzer CLI

A command-line tool in Python that reads security logs, separates the noise from what matters and points out suspicious IP addresses.

It was built as a group project for the Cybersecurity course at ATEC (UC00606).

## What it does

- Reads a log file and skips invalid lines
- Ignores trusted IPs from a whitelist
- Classifies events: authentication failures, SQL injection attempts and port scans
- Flags an IP as brute force after 5 or more authentication failures
- Shows every event from one IP, sorted by risk
- Exports a final report with the 3 riskiest IPs

## How to run it

You need Python 3.10 or later. There is nothing else to install.

```bash
python main.py
```

Choose option 1 and give it a log file and a whitelist file. You can use `input_1.txt` and `whitelist_1.txt` to try it.

Log format:

```
2026-06-16 00:01:10 ; 192.168.1.50 ; failed password
```

Whitelist format, one IP per line:

```
10.10.10.10
192.168.1.100
```

## Example

With `input_1.txt` and `whitelist_1.txt`, the tool processed 39 events and found this:

```
IPs classified as brute force (≥5 authentication failures):
  • 192.168.1.50 → 29 attempts
```

## Files

| File | What it has |
| --- | --- |
| `main.py` | Menu, file reading and log parsing with regex |
| `models.py` | Event classes and risk calculation |
| `analyzer.py` | Brute force detection, search by IP and report |
| `input_*.txt` | Sample logs |
| `whitelist_*.txt` | Sample trusted IPs |

## Team

Nuno Cardoso, Mayã Mendes and Gonçalo Braga.
