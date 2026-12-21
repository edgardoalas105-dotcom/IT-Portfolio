# JARVIS - Linux IT Support and Automation Lab

## Project Overview

JARVIS is a modular personal assistant developed
in Python for Linux.

This project serves as a hands-on technical lab
for developing skills in IT support, system
administration, troubleshooting, automation,
software testing, and security.

## Lab Environment

- Dell OptiPlex 7020
- Intel Core i5-4590
- 11.59 GiB of RAM
- Linux Mint
- Python 3.12
- Git and GitHub

## IT Support Skills Demonstrated

- Linux system diagnostics
- CPU and RAM monitoring
- Storage monitoring
- Process management diagnostics
- Network configuration inspection
- Linux service monitoring
- Package management
- Software installation troubleshooting
- Dependency management
- System resource optimization

## Technical Implementation

- Modular Python architecture
- Local AI integration with Ollama
- External AI integration with Groq
- Voice recognition and synthesis
- Local memory integration
- Authorization for sensitive operations
- API usage monitoring
- Automated software quality checks

## Troubleshooting and Optimization

The project involved identifying and resolving
dependency, configuration, performance, and
integration issues.

Local AI models were evaluated to balance response
quality, processing speed, and memory consumption.

A separate installation was created from the
GitHub repository to validate dependency installation,
automated tests, and basic application functionality.

## Security Practices

- Private credential storage
- Git secret scanning with Gitleaks
- Authorization before sensitive operations
- Local handling of detected private information
- Preventive API request limits
- Automated quality gates
- Private source code repository

These controls reduce risk but do not guarantee
complete security.

## Verified Results

| Metric | Result |
|---|---:|
| Published version | v0.9.7 |
| Automated tests passed | 541 |
| Code coverage | 96.64% |
| Entry-point coverage | 99.15% |
| Minimum CI coverage | 95% |
| Independent installation tests | 541/541 |
| Basic commands validated | 11/11 |
| Continuous integration | Passing |
| Ruff | Passing |
| Gitleaks | No detections |

Results recorded on December 21, 2026.

## Tools and Technologies

Python, Linux Mint, Git, GitHub, GitHub Actions,
SQLite, Ollama, Groq, Pytest, Hypothesis, Ruff,
Gitleaks, Vosk, and Piper.

## Project Limitations

This is a personal learning project.

The independent installation was validated on
the same physical computer. Full installation
on other computers has not yet been verified.

The source code remains private. This portfolio
provides a technical case study of the project.

## Learning Outcomes

This project strengthened my practical understanding
of Linux administration, technical troubleshooting,
software installation, system monitoring,
automation, testing, and security practices.
## System Architecture

JARVIS uses a modular architecture that separates
system diagnostics, security, memory, voice interaction,
and artificial intelligence providers.

[View system architecture and workflow diagrams](architecture.md)

## Project Screenshots

### Command-Line Interface

Centralized terminal interface for Linux administration
and technical support.

![JARVIS Terminal](screenshots/jarvis-terminal.png)

### System Monitoring

Monitoring of system resources, storage, temperatures,
and service availability.

![System Monitoring](screenshots/system-monitoring.png)

### Automated Testing and Code Coverage

541 automated tests passed with 96.64% code coverage,
exceeding the required minimum of 95%.

![Automated Testing](screenshots/automated-testing.png)

### Continuous Integration

Automated testing, static code analysis, coverage
verification, and secret detection using GitHub Actions.

![GitHub Actions](screenshots/github-actions.png)

## Source Code Availability

The source code is maintained in a private repository.
This public portfolio presents technical documentation,
architecture diagrams, and verified project results.
