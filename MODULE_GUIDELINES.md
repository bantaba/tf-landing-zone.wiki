# Module Guidelines

## Design Philosophy
We follow a "Platform-as-a-Service" model where modules are "thin" and focused on a single responsibility. This ensures high reusability and ease of maintenance.

## Key Standards
- **Single Responsibility**: A module should do one thing well (e.g., create a VNet, or manage a VM).
- **Zone Separation**:
  - **Platform Modules**: Foundational infrastructure components.
  - **Workload Modules**: Consumer of platform modules for specific app deployments.
- **Common Logic**: Always use the modules in `src/common/` for naming and tagging.
- **Mandatory Attributes**: Every resource must include the following attributes:
  - `name`
  - `location`
  - `tags`

## Structure
Most modules follow a standard structure:
- `main.tf`: Primary resource definitions.
- `variables.tf`: Input variables.
- `outputs.tf`: Output values.
- `versions.tf`: Provider and requirements.

## Implementation Checklist
- [ ] Is the module "thin" and focused?
- [ ] Does it use `src/common/tags` for tagging?
- [ ] Does it use `src/common/naming` for naming?
- [ ] Does it consume platform outputs instead of creating foundational resources? (For workload modules)
- [ ] Are all resources assigned the correct mandatory attributes?
