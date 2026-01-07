An on-chain notary service for verified document timestamping on the Stacks blockchain.

## Overview

NotaryNet provides a decentralized, tamper-proof document notarization service. Users can submit document hashes to create immutable timestamp records, verify document authenticity, and track notarization history. This system eliminates the need for traditional notary services while providing cryptographic proof of document existence at specific points in time.

## Features

### Core Functionality
- **Document Notarization**: Submit document hashes with optional metadata for timestamping
- **Verification System**: Verify when documents were notarized and by whom
- **Notary Management**: Register and manage authorized notaries
- **Fee Structure**: Configurable notarization fees with revenue collection
- **Batch Processing**: Support for notarizing multiple documents in a single transaction
- **Search & Discovery**: Query notarizations by various criteria

### Security Features
- **Hash-based Storage**: Only document hashes are stored, preserving privacy
- **Immutable Records**: All notarizations are permanently recorded on-chain
- **Access Control**: Role-based permissions for notaries and administrators
- **Fraud Prevention**: Built-in mechanisms to prevent duplicate and fraudulent notarizations

## Smart Contract Architecture

### Data Structures
- **Notarizations**: Maps document hashes to notarization records
- **Notaries**: Registry of authorized notary accounts
- **User Records**: Track user activity and statistics
- **Fee Configuration**: Flexible fee structure management

### Key Functions
- `notarize-document`: Create new document notarization
- `batch-notarize`: Notarize multiple documents at once
- `verify-document`: Check if document is notarized
- `get-notarization-details`: Retrieve full notarization record
- `register-notary`: Add new authorized notary
- `update-fees`: Modify notarization fee structure

## Usage

### For Document Owners
1. Generate SHA-256 hash of your document
2. Call `notarize-document` with the hash and optional metadata
3. Pay the required notarization fee
4. Receive confirmation with block height and timestamp

### For Verifiers
1. Obtain document hash from owner
2. Call `verify-document` to check notarization status
3. View detailed notarization record including timestamp and notary

### For Notaries
1. Register as an authorized notary (if system allows)
2. Set your notarization fees and metadata
3. Process notarization requests from users
4. Collect fees from successful notarizations

## Technical Specifications

### Requirements
- Stacks blockchain connection
- Clarinet development environment
- STX tokens for transaction fees

### Dependencies
- Clarity smart contracts
- No external contract calls or traits required

### Testing
Run the test suite with:
```bash
clarinet test
```

Check contract syntax:
```bash
clarinet check
```

## Security Considerations

- Documents are identified by cryptographic hashes only
- Original documents are never stored on-chain
- All operations are logged and auditable
- Role-based access controls prevent unauthorized actions
- Fee mechanisms prevent spam and abuse

## Development

### Project Structure
```
notary-net/
├── contracts/
│   └── notary-service.clar
├── tests/
│   └── notary-service_test.ts
├── settings/
│   ├── Devnet.toml
│   ├── Testnet.toml
│   └── Mainnet.toml
├── docs/
│   ├── pr-description.md
│   ├── pr-title.txt
│   └── commit-message.txt
├── Clarinet.toml
├── package.json
└── README.md
```

### Getting Started
1. Clone the repository
2. Install dependencies: `npm install`
3. Run tests: `clarinet test`
4. Deploy to testnet: Follow Clarinet deployment guide

## License

This project is open source and available under the MIT License.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.