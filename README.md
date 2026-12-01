# LSC Labs Root Certificates

Public CA certificates for the LSC Labs certificate hierarchy.

## Certificates in this repository

- `LSC_(Root)_CA.crt` is the self-signed root CA. This is the certificate to
  add to a system or browser trust store, after verifying its fingerprint.
- `LSC_Labs_CA.crt` is the LSC Labs intermediate CA, issued by the root. Do not
  install it as a trusted root. Servers should send this intermediate when
  presenting a certificate issued by it.
- `Chain-LSC_Labs_CA.pem` contains the intermediate and root certificates.

These are public certificates, not private keys. Private keys must never be
committed or shared. Installing the root CA means trusting certificates it
issues; only do so if you trust the CA administrator and intended use.

## Verify the root certificate

Before installing, compare its SHA-256 fingerprint with one obtained from a
trusted LSC Labs administrator through a separate channel:

```text
E6:DF:59:ED:77:3F:7B:E1:B8:C6:50:81:BC:EE:A9:BE:4C:04:BE:D6:9C:6C:B2:61:78:C7:9B:8C:10:23:E4:8A
```

You can display the fingerprint locally with:

```sh
openssl x509 -in 'LSC_(Root)_CA.crt' -noout -fingerprint -sha256
```

## macOS

1. Open **Keychain Access**.
2. Select the **System** keychain, then choose **File → Import Items…** and
   select `LSC_(Root)_CA.crt`. Authenticate if prompted.
3. Find the imported `LSC-CA` certificate, open it, expand **Trust**, and set
   **When using this certificate** to **Always Trust**. Close the window and
   authenticate to save.

Alternatively, from this directory, the following installs and trusts the
root system-wide (administrator privileges are required):

```sh
sudo security add-trusted-cert -d -r trustRoot \
  -k /Library/Keychains/System.keychain 'LSC_(Root)_CA.crt'
```

Safari and browsers that use the macOS keychain generally use this trust.

## Windows

Import the root into the **Local Computer** certificate store:

1. Open the Start menu, run `mmc`, then choose **File → Add/Remove Snap-in…**.
2. Add **Certificates**, choose **Computer account**, then **Local computer**.
3. Under **Trusted Root Certification Authorities → Certificates**, choose
   **All Tasks → Import…** and select `LSC_(Root)_CA.crt`.
4. Confirm the destination is **Trusted Root Certification Authorities**.

Administrator privileges may be required. Chrome and Edge use the Windows
certificate store. Do not place the intermediate certificate in the trusted
root store.

## Linux

Install the root certificate in the system CA store. These commands require
administrator privileges.

### Debian and Ubuntu

```sh
sudo install -m 0644 'LSC_(Root)_CA.crt' \
  /usr/local/share/ca-certificates/LSC-Root-CA.crt
sudo update-ca-certificates
```

### Fedora, RHEL, and compatible distributions

```sh
sudo install -m 0644 'LSC_(Root)_CA.crt' \
  /etc/pki/ca-trust/source/anchors/LSC-Root-CA.crt
sudo update-ca-trust
```

Restart applications that were open during installation. Browser use of the
system trust store varies by distribution and browser.

## Browsers

- **Safari** uses the macOS System keychain; follow the macOS instructions.
- **Chrome and Edge** use the Windows certificate store on Windows and
  generally use the system trust configuration on macOS. On Linux, behavior
  depends on the distribution and browser build.
- **Firefox** can use its own certificate store. Open **Settings → Privacy &
  Security → Certificates → View Certificates… → Authorities → Import…**,
  select `LSC_(Root)_CA.crt`, and enable trust for identifying websites when
  prompted. Restart Firefox.

Install only the root certificate as a trust anchor. The intermediate
certificate is normally delivered by the TLS server as part of its chain.
