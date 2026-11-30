# OTP Key Generation Based On DNA Cryptography

An educational Jupyter notebook exploring DNA-sequence-based one-time-pad (OTP) key generation and reconstruction. The workflow follows the approach described by Beggas and Lounici in *BioSystems* 234 (2023), 105064 ([doi:10.1016/j.biosystems.2023.105064](https://doi.org/10.1016/j.biosystems.2023.105064)).

> **Security notice:** This is a research/learning prototype, not a production cryptographic system. Do not use it to protect real messages, credentials, or other sensitive information. See [Security limitations](#security-limitations) before running or adapting it.

## What it demonstrates

The notebook, [DNA_Cryptography.ipynb](./DNA_Cryptography.ipynb), implements three related workflows:

1. **Generate an OTP bitstream:** fetch GenBank records, derive 60 DNA components, encode them as bits, balance blocks, and apply the notebook's transposition, shifting, and crossover transformations.
2. **Form and transmit reconstruction parameters:** encode the parameters as DNA, combine them with a GenBank carrier sequence, and encode the result. The carrier identifier, encoding rule, and padding count are encrypted with RSA-OAEP.
3. **Reconstruct the OTP bitstream:** use the RSA-encrypted metadata and encoded payload to recover the parameters, retrieve the needed GenBank records, and repeat the generation steps.

The notebook also runs the NIST SP 800-22 frequency and runs tests on the generated key. These limited statistical checks are demonstrations, not proof of cryptographic security.

## Architecture

```mermaid
flowchart LR
    NCBI[(NCBI GenBank<br/>public sequence database)]

    subgraph Sender["Sender — notebook, Process 1"]
        S1["Choose records and component locations<br/>using operating-system randomness"]
        S2["Build DNA components<br/>complement and order"]
        S3["Encode to bits; balance blocks;<br/>transpose, shift, and cross over"]
        OTP["Generated OTP bitstream"]
        S1 --> S2 --> S3 --> OTP
    end

    subgraph Setup["Demo key setup"]
        RSA["Receiver creates an RSA-2048 key pair<br/>public key shared with sender"]
    end

    subgraph Transfer["Sender — notebook, Process 2"]
        P1["Serialize reconstruction parameters<br/>as DNA"]
        P2["XOR with a fetched GenBank carrier;<br/>codify as characters"]
        Public["Encoded payload<br/>(public-channel demo)"]
        Metadata["Carrier ID, rule, padding<br/>encrypted with RSA-OAEP / SHA-256"]
        P1 --> P2 --> Public
        P1 --> Metadata
    end

    subgraph Receiver["Receiver — notebook, Process 3"]
        R1["Decrypt metadata with RSA private key"]
        R2["Fetch carrier and source records;<br/>decode and rebuild parameters"]
        R3["Regenerate the OTP bitstream"]
        R1 --> R2 --> R3
    end

    Check["Optional frequency and runs checks"]

    NCBI --> S1
    NCBI --> P2
    NCBI --> R2
    RSA --> Metadata
    Public --> R2
    Metadata --> R1
    OTP -. compare in demonstration .-> R3
    R3 --> Check
```

The RSA key pair is generated locally by the notebook for the demonstration. The diagram describes the notebook's simulated workflow; it does not imply that the channels or key exchange are production-secure.

## Requirements and setup

- Python 3
- Jupyter Notebook or another Jupyter-compatible notebook environment
- An internet connection to retrieve records from NCBI Entrez
- An email address configured for NCBI Entrez requests

Install the notebook dependencies:

```powershell
python -m pip install biopython==1.81 numpy==1.26.4 cryptography==41.0.7 jupyter==1.0.0
```

Configure the email address used by NCBI Entrez in PowerShell before starting Jupyter:

```powershell
$env:NCBI_EMAIL = "you@example.com"
jupyter notebook "DNA Cryptography.ipynb"
```

For macOS/Linux, use:

```bash
export NCBI_EMAIL="you@example.com"
jupyter notebook "DNA Cryptography.ipynb"
```

Run the cells from top to bottom. The notebook prompts for an even OTP key length in bits and uses `1024` when the prompt is left blank. GenBank responses and random selections mean that runs may take different amounts of time and produce different results.

The first notebook cell also installs the Python libraries with `%pip` when run interactively. The explicit installation command above is useful when preparing an environment in advance.

## Data and privacy

- The notebook downloads public nucleotide sequence records from NCBI Entrez; no private genomic data is included in this repository.
- `NCBI_EMAIL` is contact information for NCBI, not an API key. Keep personal contact details out of source control and configure them in your local environment.
- The notebook is designed not to print OTP bits or secret reconstruction parameters. Avoid adding those values to notebook output, logs, screenshots, or shared files.
- Before committing a notebook you have run, clear its cell outputs and verify that it does not contain local paths, private data, or credentials.

## Security limitations

This project is an educational implementation of a published technique, not an independently reviewed cryptographic library:

- The notebook generates key material; it does not provide a complete, authenticated message-encryption application.
- An OTP is secure only when its key is uniformly random, at least as long as the message, kept secret, and never reused. The notebook's statistical tests do not establish these properties.
- GenBank carrier sequences are public. XOR with a public/retrievable sequence does not by itself provide confidentiality.
- RSA-OAEP provides encryption for the small metadata payload, but this demo does not authenticate the receiver's public key, authenticate the sender, or provide integrity for the overall exchange.
- The RSA private key is generated in memory for the demo and is not protected for persistent storage. Do not reuse it or save it in a notebook or repository.
- The custom sequence, mutation, and transformation steps have not been independently audited for security.

Use established, reviewed cryptographic libraries and protocols for real applications.

## Repository contents

```text
.
├── DNA_Cryptography.ipynb   # End-to-end research demonstration
├── README.md                # Setup, architecture, and security notes
└── .gitignore               # Excludes local environments and key material
```

## Reference

Beggas, Y. and Lounici, A. “Generation of random sequences using DNA cryptography for OTP encryption.” *BioSystems*, vol. 234, 2023, 105064. [https://doi.org/10.1016/j.biosystems.2023.105064](https://doi.org/10.1016/j.biosystems.2023.105064).
