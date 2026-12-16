# Workload Modules

Workload modules are designed to deploy specific applications and services. They are built on top of the Platform modules and must consume their outputs.

## Modules Overview
- **workload-iaas**: Used for deploying standard Infrastructure as a Service (IaaS) workloads.
- **workload-microservices**: Tailored for microservices architectures, facilitating rapid deployment of containerized or distributed services.
- **workload-paas**: Designed for Platform as a Service (PaaS) offerings.

## Deployment Principles
- **Consumption**: Workload modules must consume outputs from the Platform zone (e.g., VNet IDs, Subnet IDs, Storage Account names).
- **No Direct Modification**: Workload modules must never directly modify Platform-level resources.
- **Tagging & Naming**: All workload modules must strictly adhere to the naming and tagging standards defined in `src/common/`.
- **Focus**: Workload modules should be high-level abstractions that simplify the deployment of specific business units.
