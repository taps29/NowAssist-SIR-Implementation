# Now Assist for Security Incident Response (SIR)

## Overview
This project implements **Now Assist capabilities for Security Incident Response (SIR)** within ServiceNow, enabling AI-assisted investigation, response acceleration, and improved analyst productivity.

The solution integrates generative AI features directly into the SIR workflow to assist security analysts with contextual insights, recommendations, and automated summarization.

---

## Key Features

- AI-generated incident summaries
- Context-aware response suggestions
- Faster triage and investigation workflows
- Integration with Security Incident Response module
- Improved analyst decision-making through guided insights

---

## Architecture

The implementation is built using native ServiceNow components:

- Flow Designer for automation workflows
- UI Actions for triggering AI assistance
- System Properties for configuration control
- Now Assist capabilities integrated within workspace

---

## Components Included

| Component Type        | Description |
|----------------------|------------|
| Update Sets          | Core implementation and configurations |
| UI Enhancements      | AI-enabled actions within SIR workspace |
| Automation Flows     | AI-triggered workflows |
| Configuration        | System properties and feature toggles |

---

## Update Sets

| File Name                     | Description |
|------------------------------|------------|
| nowassist-sir-core.xml       | Core logic, flows, and UI integrations |
| nowassist-sir-config.xml     | Configuration and system properties |

---

## Setup Instructions

1. Import update sets in sequence:
   - `nowassist-sir-core.xml`
   - `nowassist-sir-config.xml`

2. Commit update sets

3. Verify:
   - Now Assist features enabled
   - SIR module accessible
   - Workspace UI actions visible

4. Configure system properties as needed

---

## Usage

1. Navigate to Security Incident workspace
2. Open an incident record
3. Trigger Now Assist features
4. Review AI-generated:
   - Summaries
   - Recommendations
   - Insights

---

## Screenshots

Refer to `/screenshots` directory for implementation visuals:
- Incident workspace integration
- AI suggestions panel
- Configuration setup

---

## Use Cases

- Security incident triage acceleration
- Analyst workload reduction
- Standardized response guidance
- Faster resolution times

---

## Best Practices

- Use role-based access control for AI features
- Validate AI outputs before action
- Maintain audit logs for compliance
- Optimize prompts/configurations for accuracy

---

## Future Enhancements

- Integration with threat intelligence platforms
- Custom prompt engineering for domain-specific responses
- Advanced automation using AI-driven workflows

---

## Author

ServiceNow Developer (CSA Path)  
Focused on AI-driven workflow optimization and enterprise automation

---

## Disclaimer

This implementation is designed for demonstration and learning purposes but follows industry-aligned practices for enterprise deployment.