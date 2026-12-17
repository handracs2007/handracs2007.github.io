## Handra

### [Home](/) | [Blog](/blog) | [Disclaimer](/disclaimer) | [Terms and conditions](/tnc)

[<<go back](..)

### Post-Quantum Certificates with OpenSSL 3.5
In this post, we are going to issue a post-quantum certificate chain using OpenSSL 3.5 and the ML-DSA signature algorithm, then use it in a TLS 1.3 handshake. In my [previous post](/blog/smpqcejbca) we discussed why post-quantum readiness matters. This time we get our hands dirty with the commands.

---
#### Background
Shor's algorithm, running on a sufficiently large quantum computer, would break RSA and elliptic curve cryptography. NIST has standardised the replacements in 2024:
 - *ML-KEM* ([FIPS 203](https://csrc.nist.gov/pubs/fips/203/final)) for key establishment.
 - *ML-DSA* ([FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)) for digital signatures.
 - *SLH-DSA* ([FIPS 205](https://csrc.nist.gov/pubs/fips/205/final)) for hash-based digital signatures.

OpenSSL 3.5 is the first LTS release with all three built into the default provider. No external provider such as oqsprovider is needed any more.

---
#### Scope
We will:
 - Create an ML-DSA-65 root CA.
 - Issue an ML-DSA-44 server certificate from it.
 - Verify the chain and run a TLS 1.3 handshake.
 - Verify the same chain using Go 1.27.

Note that this is a pure post-quantum chain, not a hybrid (composite) one. OpenSSL 3.5 does not support composite signature certificates. Hybrid protection is available today only at the key exchange level, which we will see in the handshake.

---
#### Check your OpenSSL version
```bash
$ openssl version
OpenSSL 3.5.0 8 Apr 2025 (Library: OpenSSL 3.5.0 8 Apr 2025)

$ openssl list -signature-algorithms | grep -i ml-dsa
  { 2.16.840.1.101.3.4.3.17, id-ml-dsa-44, ML-DSA-44, MLDSA44 } @ default
  { 2.16.840.1.101.3.4.3.18, id-ml-dsa-65, ML-DSA-65, MLDSA65 } @ default
  { 2.16.840.1.101.3.4.3.19, id-ml-dsa-87, ML-DSA-87, MLDSA87 } @ default
```
If you see nothing, your OpenSSL is older than 3.5. Older LTS distributions (for example Ubuntu 24.04 and Debian 12) ship 3.0 or 3.2, so you may need to build from source. Newer ones, such as Debian 13, already ship 3.5.

---
#### Create the root CA
Generate the key and a self-signed certificate. ML-DSA-65 corresponds to NIST security category 3.
```bash
openssl genpkey -algorithm ML-DSA-65 -out ca.key

openssl req -x509 -new -key ca.key \
  -subj "/CN=PQC Demo Root CA/O=Demo" -days 3650 \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,cRLSign" \
  -out ca.pem
```
There is no `-sha256` or similar here. ML-DSA handles hashing internally (it uses SHAKE256), so no external digest option is used.

---
#### Issue the server certificate
Create the key and CSR using ML-DSA-44 (category 2), which keeps the handshake smaller.
```bash
openssl genpkey -algorithm ML-DSA-44 -out leaf.key
openssl req -new -key leaf.key -subj "/CN=pqc.example.test" -out leaf.csr
```
Create `ext.cnf`:
```
basicConstraints=CA:FALSE
keyUsage=digitalSignature
extendedKeyUsage=serverAuth
subjectAltName=DNS:pqc.example.test
```
Sign it with the CA:
```bash
openssl x509 -req -in leaf.csr -CA ca.pem -CAkey ca.key -CAcreateserial \
  -days 365 -extfile ext.cnf -out leaf.pem
```

---
#### Verify the chain
```bash
$ openssl verify -CAfile ca.pem leaf.pem
leaf.pem: OK

$ openssl x509 -in leaf.pem -noout -text | grep -E "Signature Algorithm|Public Key Algorithm"
        Signature Algorithm: ML-DSA-65
            Public Key Algorithm: ML-DSA-44
```
The certificate is signed by the CA using ML-DSA-65, while its own key is ML-DSA-44.

Observe the size cost. The classic ECDSA P-256 certificate is around 700 bytes in PEM. Ours:
```bash
$ wc -c ca.pem leaf.pem
 7599 ca.pem
 6770 leaf.pem
```
Public keys and signatures are in the kilobytes. ML-DSA-65 signatures are 3,309 bytes and ML-DSA-44 public keys are 1,312 bytes. This matters for TLS handshakes, CRLs and OCSP responses.

---
#### TLS 1.3 handshake
Start a test server and connect to it:
```bash
openssl s_server -accept 4433 -cert leaf.pem -key leaf.key -www -tls1_3 &

echo | openssl s_client -connect localhost:4433 -CAfile ca.pem \
  -verify_hostname pqc.example.test -brief
```
```
CONNECTION ESTABLISHED
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Peer certificate: CN=pqc.example.test
Signature type: mldsa44
Verification: OK
Verified peername: pqc.example.test
Negotiated TLS1.3 group: X25519MLKEM768
```
Two things to note:
 - *Signature type: mldsa44*. The server authenticated using a post-quantum signature.
 - *X25519MLKEM768*. OpenSSL 3.5 negotiates a hybrid key exchange (X25519 plus ML-KEM-768) by default. This is the part that protects traffic against "harvest now, decrypt later" attacks, and it is hybrid, so you are not betting on ML-KEM alone.

---
#### Verifying the chain in Go
Go 1.27 supports ML-DSA: there is a new `crypto/mldsa` package, and `crypto/x509` can parse and verify ML-DSA certificates. Nothing special is needed, so the code looks the same as for any other chain:
```go
package main

import (
	"crypto/x509"
	"encoding/pem"
	"fmt"
	"log"
	"os"
)

func load(path string) *x509.Certificate {
	b, err := os.ReadFile(path)
	if err != nil {
		log.Fatal(err)
	}
	blk, _ := pem.Decode(b)
	c, err := x509.ParseCertificate(blk.Bytes)
	if err != nil {
		log.Fatal(err)
	}
	return c
}

func main() {
	ca, leaf := load("ca.pem"), load("leaf.pem")
	fmt.Println(leaf.Subject, leaf.SignatureAlgorithm, leaf.PublicKeyAlgorithm)

	roots := x509.NewCertPool()
	roots.AddCert(ca)
	_, err := leaf.Verify(x509.VerifyOptions{Roots: roots, DNSName: "pqc.example.test"})
	fmt.Println("verify error:", err)
}
```
```
CN=pqc.example.test ML-DSA-65 ML-DSA
verify error: <nil>
```
The chain we issued with OpenSSL validates in Go without any extra libraries. The certificate is reported with an `ML-DSA-65` signature algorithm (the CA's) and an `ML-DSA` public key algorithm. On Go 1.26 and earlier, the same certificate parses but both algorithms are reported as unknown (I checked 1.24, 1.25 and 1.26), so make sure you are on 1.27 or later.

---
#### Conclusion
Issuing a post-quantum chain is now a handful of commands, and OpenSSL 3.5 already negotiates hybrid key exchange by default. The practical gaps are in the ecosystem: public CAs and browsers do not yet accept ML-DSA in the WebPKI, and composite certificates are not available in OpenSSL. For internal PKI and testing, however, this is a good time to experiment. In a future post, we will do the same through EJBCA.

Cheers

---
> Copyright &copy; 2020-2026 Handra. All Rights Reserved.
