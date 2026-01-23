# angular2

## Overview

test

## Technology Stack

- **Framework:** Angular 18

- **Secrets Management:** HashiCorp Vault
- **Vault Address:** http://localhost:8200

## Getting Started

### Prerequisites

- Node.js 18.x or later
- npm or yarn

### Installation

```bash
npm install
```

### Development

```bash
npm start
```

The application will be available at http://localhost:4200

## Project Structure

```
├── src/
│   ├── app/
│   │   ├── components/
│   │   └── services/
│   └── environments/
├── angular.json
├── package.json
└── README.md
```

## Configuration

### Environment Variables

Copy `.env.example` to `.env` and configure:



#### Vault
- `VAULT_ADDR`: Vault server address
- `VAULT_TOKEN`: Vault access token

## Building

```bash
npm run build
```

## Testing

```bash
npm test
```

## Deployment

### Docker

```bash
docker build -t angular2 .
docker run -p 80:80 angular2
```

## Links

- [Repository](https://github.com/tossapol-rit/angular2)
- [CI/CD Pipeline](https://github.com/tossapol-rit/angular2/actions)
