# system-axioms

A framework for automated system hardening, workflow analysis, and secure infrastructure provisioning.

`system-axioms` provides a comprehensive set of automated scripts, build definitions, and evaluation routines designed to standardize, secure, and manage complex system operational workflows. It acts as a cohesive pipeline to accelerate the setup, hardening, and secure deployment of infrastructure.

## Features

*   **Automated System Hardening:** Includes instructions and scripts for secure boot configuration, TPM setup, and artifact review workflows to enforce compliance policies.
*   **Infrastructure Provisioning:** Tools for automating the setup of core services, including ingress controllers and Docker environments, and handling AWS IAM setup.
*   **Workflow Analysis:** Framework components designed to analyze operational workflows, estimate resource costs, and manage deployment integrity using comprehensive tracing mechanisms.
*   **Security Management:** Dedicated mechanisms for securely setting up keychains, establishing credential workflows, and implementing secure communication protocols.
*   **CI/CD Integration:** Centralized scripts and makefile structures to streamline the entire operational lifecycle, ensuring repeatable and traceable deployment and testing procedures.

## Setup

`system-axioms` is structured as a modular collection of shell scripts and configuration files, designed to be executed sequentially to achieve specific hardening, installation, or provisioning goals.

### Prerequisites

Before using this framework, ensure the operating environment meets the prerequisites for the desired tasks (e.g., necessary system permissions, specific Docker configuration access, necessary AWS credentials placeholders if provisioning tools are implemented).

### Installation and Execution

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/rfergy191/system-axioms.git
    cd system-axioms
    ```

2.  **Review Configuration:** The repository utilizes `makefile` and various shell scripts (e.g., `setup_script.sh`, `install_aws_iam_authenticator.sh`, `setup_docker.sh`) to define and enforce the system configuration. Review the setup files to understand the specific workflow needed.

3.  **Execute Workflows:** Workflows are typically executed through designated setup scripts to achieve system hardening, configuration synchronization, or application deployment.
    *Example Execution Flow:*
    ```bash
    ./setup_script.sh
    # Follow the specific flow dictated by the requirements, 
    # such as running system hardening workflows:
    ./src/artifact_review_workflow.sh 
    ./src/setup_docker.sh 
    ./src/secure_boot_tpm_instructions.sh
    ```

4.  **Testing and Validation:** Framework includes various testing scripts designed to validate the integrity and functionality of the deployed system:
    ```bash
    ./tests/bats_tests.sh
    ```

## Usage

The scripts within the repository define reusable workflows for complex operations:

*   **Artifact Review Workflow:** Facilitates the structured review process for system artifacts or deployment components.
*   **System Installation and Sync:** Scripts ensure consistent initial system setups and synchronize critical file paths.
*   **Security & Access Setup:** Scripts guide the configuration of essential security infrastructure, including keychains and endpoint synchronization settings.
*   **Infrastructure Deployment:** Automated steps are provided for provisioning container platforms and necessary cloud/IAM authentication components.
*   **Benchmarking:** Includes routines to establish benchmark metrics and perform pattern coverage checks, verifying the successful execution and integrity of the workflow.