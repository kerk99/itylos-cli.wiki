# How the CLI works

This guide explains how to use itylos from the command line. No expertise needed, everything is explained step by step.

## Installation

Three ways to install itylos:

**Windows (PowerShell):**
```powershell
irm https://raw.githubusercontent.com/kerk99/itylos-cli/main/scripts/install.ps1 | iex
```

**macOS and Linux:**
```bash
curl -fsSL https://raw.githubusercontent.com/kerk99/itylos-cli/main/scripts/install.sh | sh
```

**From source (Rust 1.85+):**
```bash
cargo install itylos-cli
```

To check everything works:
```bash
itylos --version
```

## Sending a secret

### Simple text message

Want to send a password to someone? Type:

```bash
itylos send "the wifi password is Sunshine2026"
```

Quotes `"..."` are required when your secret contains spaces. If it's a single word with no spaces, you can skip them:

```bash
itylos send MyPassword123
```

The CLI gives you a secret link. Copy it and send it to your recipient (by email, text message, chat...). The secret lasts 1 hour by default.

### Choosing the lifetime

Three durations available. Add `-d` followed by the duration:

```bash
itylos send "secret" -d 1h     # lasts 1 hour (default if you don't add -d)
itylos send "secret" -d 24h    # lasts 24 hours
itylos send "secret" -d 7j     # lasts 7 days
```

If you don't add `-d`, the secret lasts 1 hour.

### Sending a file

You can send any file up to 8 MB (PDF, photo, document...). Use `-f` followed by the file name:

```bash
itylos send -f document.pdf
itylos send -f photo.jpg -d 24h
itylos send "Here is the report" -f report.pdf -d 7j
```

You can add a text message along with the file (like in the last example). The file is encrypted on your machine before being sent. The server only sees noise.

### Protecting with a password

If you want extra security, add `-p` at the end. The recipient will need to know the password to read the secret:

```bash
itylos send "safe code: 4521" -p
```

The CLI asks you to type the password, then confirm it (you won't see it on screen, that's normal, it's for security).

Tip: send the link through one channel and the password through another. For example: the link by email, the password by text message.

You can combine file + password + duration:

```bash
itylos send -f contract.pdf -d 7j -p
```

## Reading a secret

When someone sends you an itylos link, paste it into the `read` command:

```bash
itylos read https://itylos.com/v/abc123def456#MySecretKey
```

The CLI:
1. Fetches the encrypted capsule from the server
2. Decrypts it on your machine (the server sees nothing)
3. Displays the content
4. Destroys the capsule on the server
5. Verifies the destruction proof

If the capsule is password-protected, the CLI automatically asks you for it.

### The Proof ID

After reading, the CLI shows a **Proof ID**:

```
  Proof ID : a3380d6b6895ef22034d54c38f1eaf27
  Send this proof_id to the sender so they can verify the destruction:
  itylos verify a3380d6b6895ef22034d54c38f1eaf27
```

This Proof ID proves that the secret was destroyed. Send it to the person who sent you the secret so they can verify.

### Where is the Proof ID in the link?

The itylos link looks like this:

```
https://itylos.com/v/abc123def456#MySecretKey
                     ^^^^^^^^^^^^^^
                     This is the secret_id (not the proof_id)
```

The **proof_id** is different from the secret_id. It is generated at the moment of destruction and displayed by the CLI after reading. This is what you send to the sender.

## Verifying a destruction proof

The sender receives the Proof ID from the recipient. They paste it into `verify`:

```bash
itylos verify a3380d6b6895ef22034d54c38f1eaf27
```

The CLI fetches the proof from the server and verifies the Ed25519 signature. If everything checks out:

```
  PROOF AUTHENTIC - destruction confirmed cryptographically by ITYLOS
```

You can also verify a JSON proof file if you have one:

```bash
itylos verify proof.json
```

## Updating

To get the latest version:

```bash
itylos update
```

The CLI checks GitHub Releases and automatically installs the new version.

## Command summary

| What you want to do | Command | Note |
|---|---|---|
| Send a text secret | `itylos send "my secret"` | Quotes required if spaces |
| Send a single word | `itylos send MySecret` | No quotes needed |
| Send a file | `itylos send -f document.pdf` | |
| Choose duration (24h) | `itylos send "secret" -d 24h` | 1h, 24h or 7j |
| Add a password | `itylos send "secret" -p` | CLI asks for the password |
| File + password + 7 days | `itylos send -f doc.pdf -d 7j -p` | |
| Read a secret | `itylos read <link>` | Paste the link you received |
| Verify a proof | `itylos verify <proof_id>` | Paste the Proof ID you received |
| Update | `itylos update` | |
| See help | `itylos --help` | |
| See version | `itylos --version` | |

## How it works (in simple terms)

1. You type your secret in the terminal
2. It gets encrypted on your machine with a randomly generated key
3. The encrypted secret (unreadable) is sent to the server
4. The key stays in the link (after the `#`) and is never sent to the server
5. The recipient pastes the link, the key is extracted, the secret is decrypted on their machine
6. The server destroys the secret and generates a signed proof
7. Nobody else could have read the secret
