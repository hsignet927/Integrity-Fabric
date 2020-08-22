# Integrity-Fabric

**Integrity-Fabric** is an automated platform designed to manage and guarantee the integrity, compliance, and secure deployment lifecycle of complex infrastructure. It orchestrates cross-cutting functions, enabling secure artifact building, stringent compliance checking, and comprehensive end-to-end testing for complex systems.

## ✨ Features

*   **Automated Compliance Checking:** Enforces cross-cutting compliance checks across the infrastructure lifecycle.
*   **Secure Artifact Building:** Implements workflows for secure artifact generation and signing.
*   **End-to-End Testing Workflows:** Provides comprehensive testing harnesses to validate system behavior against security and functionality requirements.
*   **Declarative Infrastructure Management:** Utilizes Terraform for defining and provisioning infrastructure components.
*   **Pipeline Orchestration:** Facilitates CI/CD workflows for secure deployment and testing across various components.
*   **Protocol Testing:** Includes guided protocols and post-deployment validation processes.

## 🛠️ Setup and Installation

The Integrity-Fabric repository relies on a standardized framework defined primarily through Terraform and a set of specific automation scripts.

### Prerequisites

Before beginning the setup, ensure you have the following installed:

*   **Terraform:** For infrastructure provisioning.
*   **Specific Automation Tools:** All prerequisite binaries and runtime environments required by the specific scripts (e.g., Rust, necessary development packages).
*   **Git:** For source control management.
*   Appropriate credentials for cloud/environment providers.

### Deployment Workflow

1.  **Cloning the Repository:**
    ```bash
    git clone https://github.com/hsignet927/Integrity-Fabric.git
    cd Integrity-Fabric
    ```

2.  **Configuration Variables:**
    Use `variables.tf` to configure runtime environment variables and dependencies.

3.  **Terraform Setup:**
    Initialize and apply infrastructure configurations (via setup determined by `terraform_plan`).

4.  **Environment Preparation:**
    Run installation and setup scripts to prepare the build environment and required dependencies:
    ```bash
    ./scripts/installer.sh
    ./scripts/dosr_setup.sh
    ```

5.  **Artifact and Build Flow:**
    Execute the complete artifact and build flow scripts to generate artifacts and verify checks:
    ```bash
    ./scripts/pkgbuild.sh
    ./scripts/artifact_publish.sh
    ```

6.  **Testing and Validation:**
    Run comprehensive end-to-end tests and verification suites:
    ```bash
    ./scripts/end_to_end_test_runner.sh
    ./tests/smoke_test.sh
    ./scripts/command_substitution_tests.sh
    ./scripts/e2e_harness.sh
    ```

## 🚀 Usage

This project implements various workflow handlers depending on the goal:

*   **Infrastructure Provisioning:** Managed using the `.tf` structure defining resource definitions.
*   **Security Workflow:** Handled through scripts governing secure boot, TPM setup, and signing guides (`scripts/secure_boot_tpm_instructions.sh`, `src/signing_guide.bash`).
*   **CI/CD Pipelines:** The core automation is guided by comprehensive CI scripts (`scripts/ci.sh`, `scripts/e2e_harness.sh`).
*   **Watchdog and Monitoring:** Scripts like `scripts/codex_poll_watchdog.sh` manage continuous monitoring and compliance feedback.

For detailed steps on protocol verification and system operations, please refer to the dedicated documentation:

*   [Project Guide](docs/project_guide.md)
*   [Protocol Test Guide](docs/protocol_test_guide.md)