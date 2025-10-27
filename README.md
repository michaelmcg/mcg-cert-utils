# mcg-cert-utils

Generate SSL/TLS Certificate Signing Requests (CSR) securely in your browser.

## Features

- **✏️ Generate CSR** - Create certificate signing requests with customizable options
- **🔍 Decode CSR** - View and verify existing CSR details
- **🔒 100% Client-Side** - All cryptographic operations performed locally in your browser
- **🔐 Secure** - Your private key never leaves your device
- **⚡ No Installation** - Works directly in any modern web browser

## Key Features

### Generate CSR
- Customizable certificate details (CN, Organization, Location, etc.)
- Multiple key sizes (2048, 3072, 4096 bits)
- Signature algorithms (SHA-256, SHA-384, SHA-512)
- Subject Alternative Names (SAN) support
- Key Usage and Extended Key Usage configuration
- Real-time domain validation
- Download CSR and private key
- OpenSSL command equivalents

### Decode CSR
- Upload or paste existing CSR
- View all certificate details
- Verify signature validity
- Display Subject Alternative Names
- Show Key Usage and Extended Key Usage

## Usage

Simply open `index.html` in your web browser, or visit the hosted version.

### Generate a New CSR

1. Navigate to "Generate CSR"
2. Fill in your certificate details
3. Configure cryptographic settings
4. Select Key Usage options
5. Click "Generate CSR"
6. Download your CSR and private key

### Decode an Existing CSR

1. Navigate to "Decode CSR"
2. Upload a CSR file or paste the PEM content
3. View comprehensive certificate details

## Security

- All operations are performed locally in your browser
- No data is transmitted to any server
- Private keys are never exposed or stored permanently
- Generated CSR data expires after 30 minutes in browser storage

## Technology

- Pure HTML/CSS/JavaScript
- [node-forge](https://github.com/digitalbazaar/forge) for cryptographic operations
- No backend required

## License

Apache License 2.0

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

## Repository

[https://github.com/michaelmcg/mcg-cert-utils](https://github.com/michaelmcg/mcg-cert-utils)
