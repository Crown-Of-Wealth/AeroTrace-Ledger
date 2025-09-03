# AeroTrace-Ledger: Decentralized Aerospace Parts Traceability

## Overview

AeroTrace-Ledger is a blockchain-based solution built on the Stacks blockchain that provides a decentralized ledger for tracking aerospace component origins, maintenance history, and ownership. This system ensures supply chain integrity and compliance in the aerospace industry.

## Features

- **Part Registration**: Authorized manufacturers can register new aerospace parts with detailed information
- **Ownership Tracking**: Secure transfer and verification of part ownership
- **Maintenance Records**: Immutable history of all maintenance events
- **Inspection Tracking**: Authorized inspectors can record inspection results
- **Status Updates**: Track part lifecycle status changes (Manufactured, In Service, Under Maintenance, etc.)
- **Authorization System**: Role-based access control for manufacturers and inspectors
- **Complete History**: Each part maintains a comprehensive event history

## Smart Contract

The core of the system is the `aerotrace-parts-registry.clar` Clarity smart contract that implements:

- Data structures for storing part information and history
- Role-based access control for manufacturers and inspectors
- Functions for part registration, ownership transfer, and status updates
- Event history tracking for complete part lifecycle transparency

## Getting Started

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) - Clarity smart contract development environment
- [Node.js](https://nodejs.org/) - For running tests

### Installation

1. Clone the repository
2. Install dependencies:
   ```
   npm install
   ```

### Testing

Run the test suite to verify contract functionality:

```
npm test
```

### Contract Deployment

To deploy the contract to the Stacks blockchain:

1. Configure your deployment settings in `Clarinet.toml`
2. Deploy using Clarinet:
   ```
   clarinet deploy
   ```

## Contract Functions

### Administrative Functions
- `register-manufacturer`: Register an authorized manufacturer
- `deactivate-manufacturer`: Deactivate a manufacturer
- `register-inspector`: Register an authorized inspector
- `deactivate-inspector`: Deactivate an inspector

### Part Management Functions
- `register-new-part`: Register a new aerospace part
- `transfer-part-ownership`: Transfer ownership of a part
- `update-part-status`: Update the status of a part
- `record-maintenance-event`: Record a maintenance event
- `record-inspection-event`: Record an inspection event

### Read-Only Functions
- Various getter functions to retrieve part information and history

## License

[MIT License](LICENSE)

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.