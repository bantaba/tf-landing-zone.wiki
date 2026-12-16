# Naming Conventions

## Overview
To maintain a consistent and professional infrastructure, all resources must follow a predefined naming convention. This is managed via the `src/common/naming` module.

## Governance
- **Consistency**: All modules must use the naming module to generate resource names.
- **Uniqueness**: The naming module ensures that names are unique across the environment.

## Module Details
- **Path**: `src/common/naming`
- **Purpose**: Provides standardized names for various types of resources based on common attributes like project, environment, and resource type.

## Usage
Modules should consume the naming module's outputs to set the `name` attribute for each resource.

## Principles
- **Predictability**: Names should be easily identifiable by their purpose.
- **Standardization**: Use of prefixes and suffixes to categorize resources.
- **Automation**: Avoid hardcoded names where possible; use the naming module to derive names from variables.
