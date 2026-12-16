# Project Architecture: Azure Landing Zone

## Overview
This project follows a "Platform-as-a-Service" model, separating foundational infrastructure from application deployments. This approach allows for consistent, scalable, and reusable infrastructure across different workloads.

## Architecture Zones
The repository is organized into three primary zones:

### 1. Common Zone (`src/common/`)
Contains shared logic that provides consistency across the entire project. This includes:
- **Naming**: Standardized naming conventions.
- **Tags**: Standardized tagging logic.
- **Connectivity**: Common connectivity patterns.

### 2. Platform Zone (`src/modules/`)
Defines the foundational infrastructure of the platform. These modules are designed to be "thin" and focused on a single responsibility. Key components include:
- **Compute**: Virtual Machines, VMSS, Availability Sets, and Managed Disks.
- **Connectivity**: VNet, VPN Gateway, Bastion, DNS, and Firewall.
- **Identity**: Identity management components.
- **Networking**: General networking infrastructure.
- **Resource Group**: Standardized Resource Group creation.
- **Security**: Core security modules.
- **Services**: Storage and Endpoints.

### 3. Workload Zone (`src/modules/workload-*`)
Application-specific modules that consume outputs from the Platform zone. These are designed for rapid deployment of specific business workloads:
- `workload-iaas`: Infrastructure as a Service workloads.
- `workload-microservices`: Microservices-based workloads.
- `workload-paas`: Platform as a Service workloads.

## Governance and Standards
- **Zone Separation**: Workloads must never directly modify Platform resources. They must consume Platform outputs.
- **Common Logic**: All modules should consume the `src/common/` modules for naming and tagging.
- **Module Design**: Modules must be "thin" and maintain a single responsibility.
- **Mandatory Attributes**: Every resource must include `name`, `location`, and `tags`.
