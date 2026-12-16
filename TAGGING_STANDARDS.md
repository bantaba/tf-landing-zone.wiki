# Tagging Standards

## Overview
Every resource in the project must include standardized tags to ensure consistency, observability, and cost management. This is managed via the `src/common/tags` module.

## How it Works
The `tags` module generates a standardized set of tags and allows for additional custom tags via the `extra_tags` variable.

## Module Details
- **Path**: `src/common/tags`
- **Inputs**:
  - `extra_tags`: A map of additional tags to include.
- **Outputs**:
  - `tags`: A map of standardized tags.

## Implementation
Modules should call the `tags` module and merge the output into the resource's `tags` attribute.

Example usage in a module's `main.tf`:
```hcl
module "tags" {
  source     = "../../../common/tags"
  extra_tags = var.extra_tags
}

resource "azurerm_resource_group" "example" {
  name     = module.tags.tags
  location = var.location
  # ... other attributes
}
```
*(Note: The actual implementation may vary based on how the tags are merged with other attributes.)*

## Mandatory Tags
The standard tags usually include:
- **Module**: The name of the module.
- **Environment**: The target environment (e.g., dev, prod).
- **Project**: The specific project the resource belongs to.
- **DeployedOn**: The date of deployment.
