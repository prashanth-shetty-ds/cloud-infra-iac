# Infrastructure Design Decisions

## Environment Separation
Each environment has isolated state and configuration to reduce blast radius.

## Remote State
Remote state and locking are mandatory to prevent concurrent modification.

## Modularity
Infrastructure is composed of reusable modules to enable consistency
and reduce duplication.

## Security Considerations
- Least privilege IAM roles
- Encrypted state
- No secrets stored in code
