# Proof Framework

A decentralized verification protocol built on Stacks that provides a robust mechanism for managing multi-stage collaborative projects with transparent, secure, and auditable progress tracking. The Proof Framework eliminates traditional barriers to collaboration by providing a trustless environment for task allocation, milestone verification, and dispute resolution.

## Overview

Proof Framework enables:
- Dynamic task and milestone definition
- Transparent progress tracking
- Secure fund escrow and conditional release
- Comprehensive dispute resolution mechanism
- Reputation and performance scoring
- Low-overhead verification processes

## Architecture

```mermaid
graph TD
    A[Collaborator 1] -->|Defines Task| B[Verification Project]
    C[Collaborator 2] -->|Submits Milestone| B
    A -->|Validates Milestone| D[Milestone Review]
    D -->|Meets Requirements| E[Payment Release]
    D -->|Discrepancy| F[Dispute Resolution]
    F -->|Arbitration| G[Neutral Resolution]
    E --> H[Verification Fee]
    E --> I[Collaborator Reward]
```

The system uses multiple data maps to track:
- Project stages and current status
- Milestone definitions and requirements
- Progress validation and tracking
- Dispute and resolution mechanisms
- Collaborator performance and reputation

## Contract Documentation

### Main Contract: proof-protocol

Core functionalities:

1. **Project Management**
   - Define multi-stage collaborative projects
   - Set milestone requirements
   - Track progress and validation
   - Conditional fund release

2. **Verification Mechanisms**
   - Secure escrow of project funds
   - Milestone-based verification
   - Performance scoring
   - Transparent audit trails

3. **Dispute Resolution**
   - Objective milestone validation
   - Evidence-based dispute handling
   - Neutral arbitration
   - Fair fund distribution

## Getting Started

### Prerequisites
- Clarinet installation
- Stacks wallet
- STX tokens for transactions

### Basic Usage

**1. Creating a Verification Project**
```clarity
(contract-call? .proof-protocol create-project 
    "Software Development Sprint" 
    "Milestone-based development project" 
    u5000 ;; total project budget
    u10   ;; number of milestones
)
```

**2. Defining a Milestone**
```clarity
(contract-call? .proof-protocol define-milestone 
    u1 ;; project-id
    "Backend API Implementation" 
    u1500 ;; milestone budget
    {
        unit-tests-coverage: u90
        security-audit-passed: true
    }
)
```

**3. Submitting Milestone Proof**
```clarity
(contract-call? .proof-protocol submit-milestone-proof 
    u1 ;; project-id
    u1 ;; milestone-id
    {
        unit-tests-coverage: u95
        security-audit-passed: true
    }
)
```

## Function Reference

### Project Management
- `create-project`: Initialize a new collaborative project
- `define-milestone`: Set milestone requirements
- `submit-milestone-proof`: Provide evidence of milestone completion
- `validate-milestone`: Verify milestone requirements

### Payment Handling
- `release-milestone-funds`: Conditionally release funds
- `add-project-funds`: Increase project budget
- `calculate-performance-score`: Compute collaborator rating

### Dispute Resolution
- `initiate-milestone-dispute`: Challenge milestone validation
- `submit-dispute-evidence`: Provide supporting documentation
- `resolve-milestone-dispute`: Neutral arbitration

## Development

### Testing
Run tests using Clarinet:
```bash
clarinet test
```

### Security Considerations

1. **Fund Safety**
   - All funds are held in escrow
   - Milestone-based releases
   - Dispute resolution mechanism

2. **Access Control**
   - Role-based function access
   - Validation of principals
   - Status-based operation checks

3. **Edge Cases**
   - Deadline enforcement
   - Payment validation
   - Status transitions

### Important Limitations
- Dispute resolution requires approved arbiters
- Platform fee is fixed at 2.5%
- Job modifications after posting are limited
- All amounts are in STX tokens only