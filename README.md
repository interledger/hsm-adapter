# hsm-adapter

Protobuf definitions for the Interledger HSM Adapter — a gRPC interface for hardware security module (HSM) operations used in payment processing (PIN management, key derivation, cryptogram verification, etc.).

Each concrete implementation (e.g. Atalla AT1000, Thales 10K) is provided by the ASE (Account Serving Entity) and must implement the contracts defined here.

## Services

| Proto                     | Service                     | Description                                                   |
|---------------------------|-----------------------------|---------------------------------------------------------------|
| `hsm/adapter/merchant/v1` | `HSMMerchantAdapterService` | Merchant-side PIN, DUKPT, key-management, and data operations |
| `hsm/adapter/issuer/v1`   | `HsmIssuerAdapterService`   | Issuer-side operations: CVV, PIN verification, EMV ARQC/ARPC  |

## Prerequisites

- [Buf CLI](https://buf.build/docs/installation) — `brew install buf`
- Node.js (see `.nvmrc`) and pnpm, for changesets

## Validate / build

```bash
buf build
```

## Lint

```bash
buf lint
```

## Breaking-change detection

```bash
buf breaking --against '.git#branch=main'
```

## Code generation

```bash
buf generate
```

See `buf.gen.yaml` for the configured output plugins (Go, TypeScript, etc.).

## Contributing

Pull request titles follow [Conventional Commits](https://www.conventionalcommits.org/).

A pull request that changes the proto module needs a [changeset](https://github.com/changesets/changesets) that describes the change and its version bump:

```bash
pnpm install
pnpm changeset:add
```

Every commit to `main` is pushed to the BSR. Changesets on `main` open a release pull request. Merging it tags the version, creates a GitHub release and labels the BSR commit with that version.

## Repository layout

```
hsm-adapter/
├── proto/
│   └── interledger/
│       └── hsm/
│           └── adapter/
│               ├── issuer/
│               │   └── v1/
│               │       └── hsm_issuer_adapter.proto
│               └── merchant/
│                   └── v1/
│                       └── hsm_merchant_adapter.proto
├── .changeset/
├── .github/
│   ├── actions/
│   │   └── setup-node-pnpm/
│   └── workflows/
│       ├── pr-checks.yml
│       ├── pr_title_check.yml
│       └── release.yml
├── buf.yaml
├── buf.gen.yaml
├── package.json
├── LICENSE
└── README.md
```

## License

[Apache 2.0](LICENSE)
