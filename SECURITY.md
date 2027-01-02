# Security Policy

## Supported Versions

Security updates are provided for the latest published release of **DCN AI Assistant** (Community & Pro Editions) on [GitHub Releases](https://github.com/digitalcloudnest/dcn-ai-assistant/releases/latest).

## Release Checksum & GPG Signature Verification

Every official release on [GitHub Releases](https://github.com/digitalcloudnest/dcn-ai-assistant/releases/latest) includes `SHA256SUMS.txt` alongside a detached OpenPGP signature (`SHA256SUMS.txt.asc`) signed with our official Ed25519 release signing key (`DCN-RELEASE-SIGNING-KEY.asc`):

- **Signer Identity**: `DigitalCloudNest Release Signing <security@DigitalCloudNest.com>`
- **Algorithm**: `Ed25519` (`[SC]`)
- **Primary Key Fingerprint**: `973D E5F2 4A6C 4F94 4C8C  A6BE C610 7F93 2DA2 D9DE`
- **Public Key URL**: [`DCN-RELEASE-SIGNING-KEY.asc`](https://raw.githubusercontent.com/digitalcloudnest/dcn-ai-assistant/main/DCN-RELEASE-SIGNING-KEY.asc) (also available at [`https://ai-ide.digitalcloudnest.com/DCN-RELEASE-SIGNING-KEY.asc`](https://ai-ide.digitalcloudnest.com/DCN-RELEASE-SIGNING-KEY.asc))

```bash
# 1. Import & verify key fingerprint matches 973D E5F2 4A6C 4F94 4C8C  A6BE C610 7F93 2DA2 D9DE
gpg --import DCN-RELEASE-SIGNING-KEY.asc
gpg --fingerprint security@DigitalCloudNest.com

# 2. Verify SHA256SUMS.txt cryptographic signature & binary hash
gpg --verify SHA256SUMS.txt.asc SHA256SUMS.txt
sha256sum -c SHA256SUMS.txt --ignore-missing   # macOS: shasum -a 256 -c SHA256SUMS.txt --ignore-missing
```

## Reporting a Vulnerability

If you discover a security issue in DCN AI Assistant, please report it privately rather than opening a public GitHub issue:

- **Email**: `security@DigitalCloudNest.com`
- **Subject**: `[AI Chat] [SECURITY] <Short Summary>`
- **Include**:
  - Operating system & architecture (e.g., Windows 11 x64, Ubuntu 24.04 amd64, macOS arm64)
  - Edition & release tag (e.g., `v2027.01.02` Community or Pro)
  - Steps to reproduce and potential impact

We aim to acknowledge reports within **48 hours** and coordinate a fix before any public disclosure.
