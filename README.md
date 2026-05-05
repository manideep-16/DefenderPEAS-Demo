# DefenderPEAS

A security analysis engine that models attacker behavior to identify privilege escalation paths across Windows and Linux systems.

## Note

- This is a demonstration repository.
- The full implementation is maintained in a private repository.
- Access to the complete version can be shared upon request.

## Core Idea

- Collect system security data from Windows and Linux environments.
- Normalize raw data into a structured format.
- Simulate attacker state, capabilities, and actions.
- Build realistic privilege escalation paths.
- Generate clear findings and attack chain reports.

## Architecture
Collectors
   |
   v
Normalizers
   |
   v
Core Engine
   |
   v
Intelligence Layer
   |
   v
Report Builder
   |
   v
   UI
   ```

## Components

- **Collectors**: Gather system data such as files, services, permissions, and configuration details.
- **Normalizers**: Convert raw collector output into structured data for analysis.
- **Core Engine**: Simulates attacker state, available actions, and state transitions.
- **Intelligence Layer**: Uses YAML-driven attack logic to identify escalation opportunities.
- **Report Builder**: Generates findings, evidence, and valid attack paths.
- **UI Layer**: Visualizes results for easier review and analysis.

## How It Works

System Data
   |
   v
Normalization
   |
   v
Attacker State
   |
   v
Capabilities
   |
   v
Actions
   |
   v
State Transitions
   |
   v
Valid Attack Chains

## Screenshots

- Screenshots will be added to demonstrate the dashboard, findings view, and attack path visualization.

## Tech Stack

- **Python**: Core engine and analysis logic
- **React**: Frontend interface
- **YAML**: Intelligence layer and attack logic
- **Linux & Windows System APIs**: Platform data collection

## Author

- **Manideep Kallepu**
- BTech Cybersecurity