# Maritime Insurance & Compliance Management Platform

A comprehensive decentralized platform built on the Stacks blockchain for maritime vessel management, including vessel registration, dynamic risk assessment, automated insurance processing, regulatory compliance monitoring, and claims management for the shipping industry.

## Overview

The Maritime Insurance & Compliance Management Platform is a smart contract solution that digitizes and automates critical maritime industry processes. The platform provides a secure, transparent, and efficient way to manage vessel registrations, conduct risk assessments, process insurance claims, and maintain regulatory compliance.

## Features

### Core Functionality

- **Vessel Registration**: Comprehensive vessel registration system with detailed vessel information tracking
- **Dynamic Risk Assessment**: Multi-factor risk evaluation with weighted scoring algorithm
- **Insurance Management**: Automated premium calculation and policy management
- **Claims Processing**: Streamlined insurance claim submission and processing workflow
- **Regulatory Compliance**: Compliance monitoring and certification tracking
- **Role-Based Access Control**: Secure authorization system with multiple permission levels

### Key Benefits

- Automated risk-based insurance premium calculation
- Transparent claims processing with blockchain immutability
- Real-time compliance status tracking
- Secure multi-party access control
- Comprehensive audit trail for all operations

## Architecture

### Smart Contract Structure

The platform consists of several interconnected components:

1. **Data Storage Maps**:
   - `registered-maritime-vessels`: Core vessel registration data
   - `comprehensive-risk-evaluations`: Detailed risk assessment records
   - `maritime-insurance-claims`: Insurance claims tracking
   - `regulatory-compliance-documentation`: Compliance inspection records
   - `platform-user-authorization-roles`: User role management

2. **Access Control System**:
   - Contract Administrator (Level 1): Full platform control
   - Maritime Inspector (Level 2): Risk assessment and compliance inspection authority
   - Vessel Operator (Level 3): Basic vessel management permissions

3. **Risk Assessment Engine**:
   - Vessel age risk component (15% weight)
   - Maintenance history risk component (25% weight)
   - Operational route risk component (20% weight)
   - Crew competency risk component (15% weight)
   - Weather exposure risk component (15% weight)
   - Cargo classification risk component (10% weight)

## Installation

### Prerequisites

- Stacks blockchain environment
- Clarity smart contract development tools
- Stacks wallet for deployment and interaction

### Deployment

1. Clone the repository
2. Compile the smart contract using Clarity tools
3. Deploy to Stacks blockchain
4. Initialize contract administrator permissions

```bash
# Example deployment command
clarinet deploy --network testnet
```

## Usage

### Initial Setup

1. Deploy the smart contract
2. The deployer automatically receives administrator privileges
3. Assign roles to maritime inspectors and vessel operators
4. Begin vessel registration process

### Vessel Registration

Register a new maritime vessel:

```clarity
(contract-call? .maritime-platform register-new-maritime-vessel
  "VESSEL001"           ; vessel-identifier
  "SS Maritime Express" ; vessel-name
  "Container Ship"      ; vessel-type
  "IMO1234567"         ; imo-registration-number
  "US"                 ; flag-state-code
  u50000               ; gross-tonnage
  u2020                ; construction-year
)
```

### Risk Assessment

Conduct comprehensive risk assessment:

```clarity
(contract-call? .maritime-platform conduct-comprehensive-risk-assessment
  "VESSEL001"    ; vessel-identifier
  u30           ; age-risk-component
  u20           ; maintenance-risk-component
  u40           ; route-risk-component
  u25           ; crew-competency-component
  u35           ; weather-exposure-component
  u30           ; cargo-classification-component
  "Assessment completed successfully" ; assessment-notes
)
```

### Insurance Purchase

Purchase maritime insurance coverage:

```clarity
(contract-call? .maritime-platform purchase-maritime-insurance-coverage
  "VESSEL001"    ; vessel-identifier
  u10000000000   ; declared-vessel-value (in microSTX)
  u365           ; insurance-coverage-duration (days)
)
```

### Claims Submission

Submit an insurance claim:

```clarity
(contract-call? .maritime-platform submit-maritime-insurance-claim
  "VESSEL001"           ; vessel-identifier
  u1000000000          ; requested-claim-amount
  "Engine Failure"     ; incident-category
  u150000              ; incident-date (block height)
  "Main engine suffered catastrophic failure during routine operation" ; incident-description
)
```

## API Reference

### Public Functions

#### Administrative Functions

- `assign-platform-user-role(principal, uint)`: Assign role to user
- `revoke-platform-user-role(principal)`: Revoke user role
- `configure-emergency-system-pause(bool)`: Enable/disable emergency pause
- `deactivate-smart-contract-operations()`: Permanently deactivate contract

#### Vessel Management

- `register-new-maritime-vessel(...)`: Register new vessel
- `update-vessel-operational-status(string-ascii, bool)`: Update vessel status

#### Risk Assessment

- `conduct-comprehensive-risk-assessment(...)`: Perform risk evaluation

#### Insurance Operations

- `purchase-maritime-insurance-coverage(...)`: Purchase insurance policy
- `submit-maritime-insurance-claim(...)`: Submit insurance claim
- `process-maritime-insurance-claim(...)`: Process submitted claim

#### Compliance Management

- `conduct-regulatory-compliance-inspection(...)`: Conduct compliance inspection

### Read-Only Functions

#### Data Retrieval

- `get-vessel-registration-information(string-ascii)`: Get vessel details
- `get-risk-assessment-details(string-ascii, uint)`: Get risk assessment data
- `get-insurance-claim-details(uint)`: Get claim information
- `get-compliance-inspection-record(string-ascii, uint)`: Get compliance records
- `get-user-authorization-details(principal)`: Get user role information

#### Status Verification

- `get-vessel-risk-classification(string-ascii)`: Get risk level classification
- `verify-vessel-full-compliance(string-ascii)`: Check complete compliance status
- `verify-contract-administrator-status(principal)`: Check admin status
- `verify-user-role-permissions(principal, uint)`: Verify user permissions

### Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| 100 | ERR-UNAUTHORIZED-ACCESS | User lacks required permissions |
| 101 | ERR-VESSEL-REGISTRATION-NOT-FOUND | Vessel not found in registry |
| 102 | ERR-VESSEL-ALREADY-REGISTERED | Vessel already exists |
| 103 | ERR-RISK-ASSESSMENT-SCORE-INVALID | Invalid risk score value |
| 104 | ERR-INSURANCE-CLAIM-NOT-FOUND | Claim record not found |
| 105 | ERR-INSURANCE-CLAIM-ALREADY-PROCESSED | Claim already processed |
| 106 | ERR-INSURANCE-PREMIUM-INSUFFICIENT | Insufficient premium payment |
| 107 | ERR-VESSEL-INSURANCE-EXPIRED | Insurance policy expired |
| 108 | ERR-INSPECTION-DATE-INVALID | Invalid inspection date |
| 109 | ERR-COMPLIANCE-CERTIFICATE-EXPIRED | Compliance certificate expired |

## Security

### Access Control

The platform implements a three-tier role-based access control system:

1. **Contract Administrator**: Complete platform control
2. **Maritime Inspector**: Risk assessment and compliance authority
3. **Vessel Operator**: Vessel management permissions

### Input Validation

Comprehensive input validation includes:

- String length and format validation
- Numerical range validation
- Principal address validation
- Date and timestamp validation

### Emergency Controls

- Emergency pause functionality for system maintenance
- Contract deactivation capability for migration scenarios
- Role revocation for security incidents