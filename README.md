# NET2008 PA3

This pipeline processes an access log using Docker, creates infrastructure using Terraform, and configures a report server using Ansible.

## Requirements
Docker, Terraform, Ansible with community.docker, Python 3, Bash and curl.

## Usage
- Run `./run.sh` to build and configure the infrastructure.
- Open http://localhost:8800 to view the report.
- Run `./run.sh destroy` to remove the infrastructure.
- Destroy the infrastructure before running with a new log file.

The pipeline saves its results in the evidence folder.