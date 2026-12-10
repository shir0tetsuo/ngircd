# [ngIRCd](https://ngircd.barton.de) - Internet Relay Chat Server

## shir0tetsuo's modifications

✨ **TLS v1.3 with ML-KEM-1024** for the PQC future

- `ML-KEM-1024` protects the key exchange.
- `ML-DSA-87` provides post-quantum digital signatures for authentication.
- `AES-256-GCM` encrypts the actual traffic.

---

**The Problem with this setup:**

1. Extra configuration is needed for typical Ubuntu installations, this may require building OpenSSL from source.

2. OpenSSL configuration may need to change on the client computer and route adjacent OpenSSL to IRC client.

3. These modifications are **not backwards compatible** with TLS 1.2 and older (explicitly rejects).

Therefore:

- Rejects clients unable to negotiate `SecP384r1MLKEM1024`.
- Rejects all TLS 1.3 cipher suites except TLS_AES_256_GCM_SHA384.
- The existing ECDSA certificate is unaffected.

4. You'll have to compile this from source.

> *See [08a0c8f](https://github.com/shir0tetsuo/ngircd/commit/08a0c8f15e5fde43a7a8d02b6c2a157d08e84e67)*

## Reproducing our setup

> **IMPORTANT:**
>Our client machine is a typical Ubuntu 24.04.4 LTS x86_64 laptop, and our server machine is a **Raspberry Pi Zero 2W** with a headless Raspbian distro. Your installation paths may not be the same.

You do not necessarily need to repeat all steps depending on your setup, please do not proceed unless you can understand what's going on here (know what you're doing).

On **SERVER MACHINE,** Must change **openssl.cnf**;

Backup first:

```sh
sudo cp /etc/ssl/openssl.cnf /etc/ssl/openssl.cnf.bak
```

**Modify `/etc/ssl/openssl.cnf`**; Change the existing `[openssl_init]` section to:

```
[openssl_init]
providers = provider_sect
ssl_conf = ssl_sect
```

Append:

```
[ssl_sect]
system_default = system_default_sect

[system_default_sect]
Groups = SecP384r1MLKEM1024
```

Save.

---

>[!IMPORTANT]
>Clients will need `OpenSSL 3.5.10+`

**To build OpenSSL 3.5.10+**, On Ubuntu (client):

```sh
sudo apt update
sudo apt install -y build-essential perl zlib1g-dev curl
```

Download:

```sh
mkdir -p ~/src/openssl
cd ~/src/openssl

curl -fLO https://github.com/openssl/openssl/releases/download/openssl-3.5.10/openssl-3.5.10.tar.gz

curl -fLO https://github.com/openssl/openssl/releases/download/openssl-3.5.10/openssl-3.5.10.tar.gz.sha256
```

Check the checksum:

```sh
cat openssl-3.5.10.tar.gz.sha256
sha256sum openssl-3.5.10.tar.gz
```

Extract the archive:

```sh
tar -xzf openssl-3.5.10.tar.gz
cd openssl-3.5.10
```

Configure with a dedicated installation prefix:

```sh
./Configure linux-x86_64 \
    --prefix=/opt/openssl-3.5.10 \
    --openssldir=/opt/openssl-3.5.10/ssl \
    --libdir=lib \
    shared
```

(Compile and test):

```sh
make -j"$(nproc)"
make test
```

If everything passes, we'll want to make this installation alongside the default installation for OpenSSH:

```sh
sudo make install_sw
```

Run the new executable in its designated directory:

```sh
LD_LIBRARY_PATH=/opt/openssl-3.5.10/lib \
    /opt/openssl-3.5.10/bin/openssl version -a
```

Expected version:

```
OpenSSL 3.5.10
```

(Verify both versions):

```sh
openssl version

LD_LIBRARY_PATH=/opt/openssl-3.5.10/lib \
    /opt/openssl-3.5.10/bin/openssl version
```

Verify ML-KEM:

```sh
LD_LIBRARY_PATH=/opt/openssl-3.5.10/lib \
    /opt/openssl-3.5.10/bin/openssl list -kem-algorithms | grep -i ML-KEM
```

After this is installed.. Now we have to point irssi encryption libraries to the newer installation;

Set `LD_LIBRARY_PATH` and verify:



```sh
LD_LIBRARY_PATH=/opt/openssl-3.5.10/lib \
    ldd "$(command -v irssi)" | grep -E 'lib(ssl|crypto)'
```
You should get a result like:
```
	libssl.so.3 => /opt/openssl-3.5.10/lib/libssl.so.3 (0x0000771b2066a000)
	libcrypto.so.3 => /opt/openssl-3.5.10/lib/libcrypto.so.3 (0x0000771b20000000)
```

Now, create a dedicated OpenSSL configuration on the client machine:

```sh
cat > ~/openssl-pqc.cnf <<'EOF'
openssl_conf = openssl_init

[openssl_init]
ssl_conf = ssl_sect

[ssl_sect]
system_default = system_default_sect

[system_default_sect]
Groups = SecP384r1MLKEM1024
EOF
```

- This configuration tells OpenSSL to use the hybrid group by default.
- It does not modify Ubuntu's system-wide OpenSSL configuration.

How to test, supplement for your domain:

```

OPENSSL_CONF="$HOME/openssl-pqc.cnf" \
LD_LIBRARY_PATH=/opt/openssl-3.5.10/lib \
/opt/openssl-3.5.10/bin/openssl s_client \
    -connect example.com:6697 \
    -servername example.com \
    -tls1_3 \
    -CAfile /etc/ssl/certs/ca-certificates.crt \
    -verify_return_error \
    -brief
```

You should get a message like:

```
CONNECTION ESTABLISHED
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Peer certificate: CN=example.com
Hash used: SHA256
Signature type: ecdsa_secp256r1_sha256
Verification: OK
Negotiated TLS1.3 group: SecP384r1MLKEM1024
```


---

Open irssi:

```
OPENSSL_CONF="$HOME/openssl-pqc.cnf" \
LD_LIBRARY_PATH=/opt/openssl-3.5.10/lib \
irssi
```

Inspect:

```sh
grep -E 'lib(ssl|crypto)' /proc/$(pgrep -n irssi)/maps | head
```

Expected output:

```
71b74a400000-71b74a4e3000 r--p 00000000 103:07 11551323                  /opt/openssl-3.5.10/lib/libcrypto.so.3
71b74a4e3000-71b74a877000 r-xp 000e3000 103:07 11551323                  /opt/openssl-3.5.10/lib/libcrypto.so.3
71b74a877000-71b74a9a9000 r--p 00477000 103:07 11551323                  /opt/openssl-3.5.10/lib/libcrypto.so.3
71b74a9a9000-71b74aa25000 r--p 005a9000 103:07 11551323                  /opt/openssl-3.5.10/lib/libcrypto.so.3
71b74aa25000-71b74aa28000 rw-p 00625000 103:07 11551323                  /opt/openssl-3.5.10/lib/libcrypto.so.3
71b74aba3000-71b74abc4000 r--p 00000000 103:07 11551324                  /opt/openssl-3.5.10/lib/libssl.so.3
71b74abc4000-71b74ac75000 r-xp 00021000 103:07 11551324                  /opt/openssl-3.5.10/lib/libssl.so.3
71b74ac75000-71b74aca7000 r--p 000d2000 103:07 11551324                  /opt/openssl-3.5.10/lib/libssl.so.3
71b74aca7000-71b74acb0000 r--p 00104000 103:07 11551324                  /opt/openssl-3.5.10/lib/libssl.so.3
71b74acb0000-71b74acb5000 rw-p 0010d000 103:07 11551324                  /opt/openssl-3.5.10/lib/libssl.so.3
```

Try to connect to your server's SSL port, eg.:

```
/connect -SSL irc.example.com
```

You should now be able to enter the server with `SecP384r1MLKEM1024` negotiation enabled. Yay!

---

Great. What's next? Tackling the ECDSA to make it ML-DSA? **Yes, absolutely.**

Let's build this as a proper certificate infrastructure rather than simply replacing your existing certificate.

We'll use a private ML-DSA-87 certificate authority, issue a certificate for irc.example.com, and test it with OpenSSL before changing ngIRCd.

One important point: your existing Let's Encrypt certificate cannot simply be converted to ML-DSA-87. Let's Encrypt issued it using ECDSA. Our ML-DSA certificate will therefore have its own trust chain, rooted in a CA that we control.

Test that the **client machine** is capable of generating a test certificate:

```sh
OPENSSL=/opt/openssl-3.5.10/bin/openssl
export LD_LIBRARY_PATH=/opt/openssl-3.5.10/lib

$OPENSSL version

$OPENSSL list -signature-algorithms | grep -i ML-DSA
```

You should see an output like:

```
OpenSSL 3.5.10 1 Dec 2026 (Library: OpenSSL 3.5.10 1 Dec 2026)
  { 2.16.840.1.101.3.4.3.17, id-ml-dsa-44, ML-DSA-44, MLDSA44 } @ default
  { 2.16.840.1.101.3.4.3.18, id-ml-dsa-65, ML-DSA-65, MLDSA65 } @ default
  { 2.16.840.1.101.3.4.3.19, id-ml-dsa-87, ML-DSA-87, MLDSA87 } @ default
```

Create the test certificate, success will give you a private and public key, this is only a test so you can ignore the output.
```sh
$OPENSSL genpkey \
    -algorithm ML-DSA-87 \
    -out /tmp/mldsa87-test.key

$OPENSSL pkey \
    -in /tmp/mldsa87-test.key \
    -text -noout
```

---

On the **server machine,** verify:

```sh
openssl version

openssl list -signature-algorithms | grep -i ML-DSA
```

The output should be something like:

```
OpenSSL 3.5.10 1 Dec 2026 (Library: OpenSSL 3.5.10 1 Dec 2026)
  { 2.16.840.1.101.3.4.3.17, id-ml-dsa-44, ML-DSA-44, MLDSA44 } @ default
  { 2.16.840.1.101.3.4.3.18, id-ml-dsa-65, ML-DSA-65, MLDSA65 } @ default
  { 2.16.840.1.101.3.4.3.19, id-ml-dsa-87, ML-DSA-87, MLDSA87 } @ default
```

Also **check which OpenSSL libraries ngIRCd actually loads**;
We want to confirm that the server daemon uses OpenSSL 3.5, not an older system installation.

```sh
ldd /usr/local/sbin/ngircd | grep -E 'lib(ssl|crypto)'
```

>[!IMPORTANT]
>Proceeding interrupts Let's Encrypt!, currently unable to provide PQC until a projection of Feb. 2027. Therefore, we will be using another machine such as the setup client computer to sign as the Root CA.

In our installation:

                 ASUS (CA workstation)
                ┌──────────────────────┐
                │ ML-DSA-87 Root CA    │
                │ Private key          │
                │ Root certificate     │
                └──────────┬───────────┘
                           │ Signs intermediate
                           ▼
                ┌──────────────────────┐
                │ Intermediate CA      │
                │ Certificate + key    │
                └──────────┬───────────┘
                           │ Signs server CSR
                           ▼
                 Raspberry Pi (ircpi)
                ┌──────────────────────┐
                │ ML-DSA-87 server key │
                │ Server certificate   │
                │ Intermediate cert    │
                └──────────────────────┘

The key distinction is that a certificate authority (CA) has two parts:
- **Private key:** Used to sign certificates. Keep this secret and offline.
- **Root certificate:** The public certificate clients use to verify certificates signed by that CA. This can be distributed freely.

**You would distribute a file such as:**

> `example-root-com.crt`

(Client can explicitly reference it):

```sh
openssl s_client \
    -connect irc.example.com:6697 \
    -servername irc.example.com \
    -CAfile example-root-com.crt \
    -tls1_3 \
    -brief
```

These steps will keep the "ASUS Client" as an offline CA workstation. It generates and protects the CA keys, signs certificate requests, and distributes the public root certificate.

The Raspberry Pi server holds its own server private key. When its certificate expires, it generates a new CSR, which you transfer to the ASUS for signing. The ASUS returns the signed certificate.

### **On the ASUS (Root CA) machine:**

```sh
export OPENSSL=/opt/openssl-3.5.10/bin/openssl
export LD_LIBRARY_PATH=/opt/openssl-3.5.10/lib

mkdir -p ~/example-root-com
chmod 700 ~/example-root-com
cd ~/example-root-com
umask 077
```

Confirm `$OPENSSL version` is something like:

```
OpenSSL 3.5.10 1 Dec 2026 (Library: OpenSSL 3.5.10 1 Dec 2026)
```

**Generate the ML-DSA-87 Private Key**

```sh
$OPENSSL genpkey \
    -algorithm ML-DSA-87 \
    -aes-256-cbc \
    -out root-ca.key
```

OpenSSL will prompt you for an encryption passphrase.

>[!IMPORTANT] 
>This is your most important private key. Use a strong, unique passphrase. Do not send it to the Pi, copy it to your IRC clients, or publish it.

Create a configuration file:
```
cd ~/example-root-com

cat > root-ca.cnf <<'EOF'
[req]
prompt = no
distinguished_name = dn
x509_extensions = v3_ca

[dn]
CN = Example IRC Root CA
O = Example

[v3_ca]
basicConstraints = critical,CA:TRUE,pathlen:0
keyUsage = critical,keyCertSign,cRLSign
subjectKeyIdentifier = hash
EOF

chmod 600 root-ca.cnf
```

Then generate the root CA:

```sh
$OPENSSL req \
    -new \
    -x509 \
    -key root-ca.key \
    -out root-ca.crt \
    -days 3650 \
    -config root-ca.cnf
```

Verify it, then check the fingerprint:

```sh
$OPENSSL x509 \
    -in root-ca.crt \
    -noout \
    -text

$OPENSSL x509 \
    -in root-ca.crt \
    -noout \
    -fingerprint \
    -sha256
```

Keep this fingerprint somewhere safe. It will be our reference when verifying the certificate distributed to other clients.

Keep root-ca.key private and backed up securely. Only root-ca.crt will eventually be distributed to your clients.


---

### **On the Server (Pi):**

Create a working directory:

```sh
mkdir -p ~/irc-pki
chmod 700 ~/irc-pki
cd ~/irc-pki
umask 077
```


>[!NOTE]
>We're intentionally leaving this key unencrypted so ngIRCd can start automatically after a reboot. Its filesystem permissions will restrict access.

Generate the private key:

```sh
openssl genpkey \
    -algorithm ML-DSA-87 \
    -out irc-server.key
```

Set permissions:
```sh
chmod 600 irc-server.key
```

Create the certificate request configuration:
```sh
cat > server-req.cnf <<'EOF'
[req]
prompt = no
distinguished_name = dn
req_extensions = server_ext

[dn]
CN = irc.example.com
O = Example

[server_ext]
basicConstraints = critical,CA:FALSE
keyUsage = critical,digitalSignature
extendedKeyUsage = serverAuth
subjectAltName = DNS:irc.example.com
subjectKeyIdentifier = hash
EOF

chmod 600 server-req.cnf
```

The Subject Alternative Name (SAN) is important: modern TLS clients verify the hostname against SAN, not merely the certificate's Common Name.

Generate the CSR:

```sh
openssl req \
    -new \
    -key irc-server.key \
    -out irc-server.csr \
    -config server-req.cnf
```

This produces a certificate signing request. It contains the public key, identity information, and requested extensions, but not the private key.

Verify & check CSR:

```sh
openssl pkey \
    -in irc-server.key \
    -text \
    -noout

openssl req \
    -in irc-server.csr \
    -noout \
    -text
```

Once the DNS is verified, **transfer** only `irc-server.csr` to the ASUS (Root CA) computer.


### **Back on ASUS Root CA machine:**
```sh
cd ~/example-root-com

export OPENSSL=/opt/openssl-3.5.10/bin/openssl
export LD_LIBRARY_PATH=/opt/openssl-3.5.10/lib
export OPENSSL_CONF="$PWD/root-ca.cnf"
```

Verify CSR & Signature:

```sh
$OPENSSL req \
    -in irc-server.csr \
    -noout \
    -text

$OPENSSL req \
    -in irc-server.csr \
    -noout \
    -verify
```

You should get:

```
Certificate request self-signature verify OK
```

Create the certificate extension:

```sh
cat > server-ext.cnf <<'EOF'
[server_cert]
basicConstraints = critical,CA:FALSE
keyUsage = critical,digitalSignature
extendedKeyUsage = serverAuth
subjectAltName = DNS:irc.example.com
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid,issuer
EOF

chmod 600 server-ext.cnf
```

Sign the CSR:

```sh
$OPENSSL x509 \
    -req \
    -in irc-server.csr \
    -CA root-ca.crt \
    -CAkey root-ca.key \
    -CAcreateserial \
    -out irc-server.crt \
    -days 397 \
    -extfile server-ext.cnf \
    -extensions server_cert
```

Verify the chain:

```sh
$OPENSSL verify \
    -CAfile root-ca.crt \
    irc-server.crt
```

You should get:

```
irc-server.crt: OK
```

Once that's all done, transfer `root-ca.crt` **and** `irc-server.crt` to the server.

**On the server (Pi) computer, you should now have something like:**

```
inpw@ircpi:~/irc-pki $ ls -la
total 56
drwx------  2 inpw inpw  4096 Dec  8 04:43 .
drwx------ 11 inpw inpw  4096 Dec  8 04:18 ..
-rw-------  1 inpw inpw 10349 Dec  8 04:43 irc-server.crt
-rw-------  1 inpw inpw 10170 Dec  8 04:23 irc-server.csr
-rw-------  1 inpw inpw  6774 Dec  8 04:19 irc-server.key
-rw-------  1 inpw inpw 10247 Dec  8 04:39 root-ca.crt
-rw-------  1 inpw inpw   302 Dec  8 04:22 server-req.cnf
```

Verify the chain:

```sh
openssl verify \
    -CAfile root-ca.crt \
    irc-server.crt
```

and we should still get:

```
irc-server.crt: OK
```

Inspect the outputs of this, they must be identical:

```
openssl pkey \
    -in irc-server.key \
    -pubout -outform DER | sha256sum
openssl x509 \
    -in irc-server.crt \
    -pubkey -noout |
openssl pkey \
    -pubin -outform DER | sha256sum
```

Our intended layout; may vary for your system:

```
/etc/ngircd/
└── pki/
    ├── irc-server.crt
    ├── irc-server.key
    └── root-ca.crt
```

Because your Root CA directly signs the server certificate, ngIRCd only needs the server certificate and its matching private key. Clients will use root-ca.crt to establish trust.

Create `/etc/ngircd/pki`, but only since my installation has `ProtectHome=true`:

```sh
sudo mkdir -p /etc/ngircd/pki
sudo chown root:ngircd /etc/ngircd/pki
sudo chmod 750 /etc/ngircd/pki
```

Copy the data from `~/irc-pki/`:

```sh
sudo install -o root -g ngircd -m 0640 \
    ~/irc-pki/irc-server.crt \
    /etc/ngircd/pki/irc-server.crt

sudo install -o root -g ngircd -m 0640 \
    ~/irc-pki/irc-server.key \
    /etc/ngircd/pki/irc-server.key
```

Verify that ngircd user can read both files, since that's the user running my ngircd installation:

```sh
sudo -u ngircd test -r /etc/ngircd/pki/irc-server.crt \
    && echo "Certificate readable"

sudo -u ngircd test -r /etc/ngircd/pki/irc-server.key \
    && echo "Private key readable"
```

(Backup current configuration)

```sh
sudo cp -a /usr/local/etc/ngircd.conf \
    /usr/local/etc/ngircd.conf.pre-mldsa
```

**Update ngircd.conf configuration.** Replace `CertFile =` and `KeyFile =` with our new cert/key path:

```sh
sudo sed -i \
    's|^        CertFile = .*|        CertFile = /etc/ngircd/pki/irc-server.crt|' \
    /usr/local/etc/ngircd.conf

sudo sed -i \
    's|^        KeyFile = .*|        KeyFile = /etc/ngircd/pki/irc-server.key|' \
    /usr/local/etc/ngircd.conf
```

Confirm the changes:

```sh
sudo diff -u \
    /usr/local/etc/ngircd.conf.pre-mldsa \
    /usr/local/etc/ngircd.conf
```

My installation shows something like:

```sh
 [SSL]
-        CertFile = /etc/letsencrypt/live/irc.example.com/fullchain.pem
-        KeyFile = /etc/letsencrypt/live/irc.example.com/privkey.pem
+        CertFile = /etc/ngircd/pki/irc-server.crt
+        KeyFile = /etc/ngircd/pki/irc-server.key
         DHFile = /etc/ngircd/ngircd-dhparam.pem
```

**Restart the server daemon.**

Confirm the server logs:

```sh
sudo systemctl status ngircd --no-pager
sudo journalctl -u ngircd -n 40 --no-pager
```

For reference, our `ngircd.service` looks something like:

```
[Unit]
Description=Next Generation IRC Server (ngIRCd)
Documentation=man:ngircd(8)
After=network-online.target
Wants=network-online.target

[Service]
Type=simple

ExecStart=/usr/local/sbin/ngircd -n
#ExecReload=/bin/kill -HUP $MAINPID
#PIDFile=/run/ngircd/ngircd.pid
WorkingDirectory=/var/empty

Restart=on-failure
RestartSec=5

# Security
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true

# Logging
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

---

**Clients should launch explicitly:**
```sh
OPENSSL_CONF="$HOME/openssl-pqc.cnf" \
LD_LIBRARY_PATH=/opt/openssl-3.5.10/lib \
irssi
```

Make it permanent:

```sh
mkdir -p ~/.local/bin

cat > ~/.local/bin/irssi-pqc <<'EOF'
#!/bin/sh
export OPENSSL_CONF="$HOME/openssl-pqc.cnf"
export LD_LIBRARY_PATH="/opt/openssl-3.5.10/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
exec irssi "$@"
EOF

chmod +x ~/.local/bin/irssi-pqc
```

(Launch with)

```sh
~/.local/bin/irssi-pqc
```

---

### Client Limitation

> Clients need to obtain `root-ca.crt` separately and install it into their operating system's or application's trusted certificate store.

After successfully transferring to another computer:

```sh
sudo install -m 0644 root-ca.crt \
    /usr/local/share/ca-certificates/example-root-com.crt

sudo update-ca-certificates
```
Overview:

       IRC CLIENT                               SERVER
            |                                      |
            | -------- TLS ClientHello ----------> |
            |                                      |
            | <------- Server Certificate -------- |
            |                                      |
            |  Verify certificate against          |
            |  locally installed root-ca.crt       |
            |                                      |
            | <---- Hybrid ML-KEM key exchange --> |
            |                                      |
            | ===== Encrypted TLS connection ===== |

>[!IMPORTANT]
>Never distribute `root-ca.key`. Only distribute `root-ca.crt`.

To get the fingerprint, in the **example-root-com** directory:

```sh
export LD_LIBRARY_PATH=/opt/openssl-3.5.10/lib

/opt/openssl-3.5.10/bin/openssl x509 \
    -in root-ca.crt \
    -noout \
    -fingerprint \
    -sha256
```

**Our fingerprint is:**
```
sha256 Fingerprint=3B:7C:8A:5B:AA:3F:62:45:7C:96:C1:CB:25:8D:5C:21:5D:D6:04:DC:E3:7A:6D:A6:E1:89:4E:62:B4:2A:69:5D
```

It should match the certificate;

```sh
openssl x509 -in root-ca.crt -noout -fingerprint -sha256
```


Confirmation on ASUS for example:

```sh
LD_LIBRARY_PATH=/opt/openssl-3.5.10/lib \
OPENSSL_CONF="$HOME/openssl-pqc.cnf" \
/opt/openssl-3.5.10/bin/openssl s_client \
    -connect irc.shadowsword.ca:6697 \
    -servername irc.shadowsword.ca \
    -tls1_3 \
    -groups SecP384r1MLKEM1024 \
    -CAfile ~/shadowsword-root-ca/root-ca.crt \
    -verify_return_error \
    -brief
```
---
---

### **The rest of this readme is part of the origin repo.**

---
---


## Introduction

*ngIRCd* is a free, portable and lightweight *Internet Relay Chat* ([IRC])
server for small or private networks, developed under the terms of the GNU
General Public License ([GPL]); please see the file `COPYING` for licensing
information.

The server is quite easy to configure and runs as a single-node server or can
be part of a network of ngIRCd servers in a LAN or across the internet. It
optionally supports the IPv6 protocol, SSL/TLS-protected client-server and
server-server links, the Pluggable Authentication Modules (PAM) system for user
authentication, IDENT requests, and character set conversion for legacy
clients.

The name ngIRCd stands for *next-generation IRC daemon*, which is a little bit
exaggerated: *lightweight Internet Relay Chat server* most probably would have
been a better name :-)

## Status

Development of *ngIRCd* started back in 2001: The server has been written from
scratch in C, tries to follow all relevant standards, and is not based on the
forefather, the daemon of the IRCNet.

It is not the goal of ngIRCd to implement all the nasty behaviors of the
original `ircd` or corner-cases in the RFCs, but to implement most of the useful
commands and semantics that are used by existing clients.

*ngIRCd* is used as the daemon in real-world in-house and public IRC networks
and included in the package repositories of various operating systems.

## Advantages and strengths

- Well arranged (lean) configuration file.
- Simple to build, install, configure, and maintain.
- Supports IPv6 and SSL.
- Can use PAM for user authentication.
- Lots of popular user and channel modes are implemented.
- Supports "cloaking" of users.
- No problems with servers that have dynamic IP addresses.
- Freely available, modern, portable and tidy C source.
- Wide field of supported platforms, including AIX, A/UX, FreeBSD, HP-UX,
  IRIX, Linux, macOS, NetBSD, OpenBSD, Solaris and Windows with WSL or Cygwin.

## Documentation

The **homepage** of the ngIRCd project is <https://ngircd.barton.de>.

The `INSTALL.md` document describes how to _install_ and _upgrade_ ngIRCd. It
is included in all distribution archives and available online on
[GitHub](https://github.com/ngircd/ngircd/blob/master/INSTALL.md).

Please see the file `doc/QuickStart.md` in the `doc/` directory or on
[GitHub](https://github.com/ngircd/ngircd/blob/master/doc/QuickStart.md) for
information about _setting up_ and _running_ ngIRCd, including some real-world
configuration examples.

More information can be found in a couple of files in the `doc/` directory
(online on [GitHub](https://github.com/ngircd/ngircd/tree/master/doc)) and in
the [documentation section](https://ngircd.barton.de/documentation) on the
[homepage of ngIRCd](https://ngircd.barton.de).

In addition, ngIRCd comes with two _manual pages_: `ngircd(8)` (for the daemon)
and `ngircd.conf(5)` (for its configuration file). They have even more details
and list all possible command line parameters and configuration options. You
can read them with the `man` command (when they are installed locally on your
system, e.g. `man 8 ngircd` and `man 5 ngircd.conf`) or online here:

- Daemon:
  [ngircd(8)](https://ngircd.barton.de/man/ngircd.8.html)
- Configuration file:
  [ngircd.conf(5)](https://ngircd.barton.de/man/ngircd.conf.5.html)

## Downloads & Source Code

You can find the latest information about the ngIRCd and the most recent
stable release on the [news](https://ngircd.barton.de/news) and
[downloads](https://ngircd.barton.de/download) pages of the homepage.

Visit our source code repository at [GitHub](https://github.com/ngircd/ngircd)
if you are interested in the latest development code.

### Radicle

The *Radicle* ID of the ngIRCd repository is <rad:z2obJaCJQz3XwzHHEGszvZSmPnjNs>.

You can browse it on
[seed.radicle.garden](https://app.radicle.xyz/nodes/seed.radicle.garden/rad:z2obJaCJQz3XwzHHEGszvZSmPnjNs).

## Problems, Bugs, Patches

Please don't hesitate to contact us if you encounter problems:

- On IRC: <irc://irc.barton.de/ngircd>
- Via the mailing list: <ngircd@lists.barton.de>

See <https://ngircd.barton.de/support> for details.

If you find any bugs in ngIRCd (which most probably will be there ...), please
report them to our issue tracker at GitHub:

- Bug tracker: <https://github.com/ngircd/ngircd/issues>
- Patches, "pull requests": <https://github.com/ngircd/ngircd/pulls>

Please see the file `CONTRIBUTING.md` for how to contribute to ngIRCd.

[IRC]: https://wikipedia.org/wiki/Internet_Relay_Chat
[GPL]: https://wikipedia.org/wiki/GNU_General_Public_License
