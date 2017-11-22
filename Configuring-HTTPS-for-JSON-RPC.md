## Creating new certificate and keystore

For using JSON-RPC through HTTPS a keystore has to be created. For this first a password has to be created:
```
export PW=`pwgen -Bs 10 1`           #Any other password can be used
echo $PW > path/to/passwordFile
```

Also, a keystore with the certificate needs to be created, which is unlocked with the previously created password:
```
keytool -genkeypair -v \
  -alias mantisCA \
  -dname "CN=127.0.0.1" \
  -keystore mantisCA.jks \
  -keypass:env PW \
  -storepass:env PW \
  -keyalg RSA \
  -keysize 4096 \
  -ext KeyUsage:critical="keyCertSign" \
  -ext BasicConstraints:critical="ca:true" \
  -validity 9999
```

For using the created certificate and password the following configuration needs to be used:
```
mantis.rpc.certificate-keystore-path = "path/to/mantisCA.jks"
mantis.rpc.certificate-keystore-type = "jks"
mantis.rpc.certificate-password-file = "path/to/passwordFile"
```

## Importing keystore

Keystores and certificates for using HTTPS can also be imported, which requires having both a certificate file (for example with `.crt` extension) and a key file.

First a password file has to be created:

```
export PW=`pwgen -Bs 10 1`        #Any other password can be used
echo $PW > path/to/passwordFile
```

Also, a keystore has to be re-created by passing with the certificate and key files:
```
export RANDFILE=/dev/urandom
openssl pkcs12 -export -name mantisCA -in {path/to/daedalus}/tls/server.crt
       -inkey {path/to/daedalus}/tls/server.key -out path/to/keystore -nodes
       -password file:path/to/passwordFile
```

Optionally, if needed, other certificates can be imported:
```
keytool -import -trustcacerts -v \
    -alias ca \
    -keystore path/to/keystore \
    -keyalg RSA \
    -keysize 4096 \
    -keypass:env PW \
    -storepass:env PW \
    -ext KeyUsage:critical="keyCertSign" \
    -ext BasicConstraints:critical="ca:true" \
    -validity 9999 -file "path/to/cert/to/import" -storetype pkcs12
```

After that, the Mantis client has to be configured to used the re-created keystore:

```
mantis.rpc.certificate-keystore-path = path/to/keystore.p12
mantis.rpc.certificate-keystore-type = "PKCS12"
mantis.rpc.certificate-password-file = path/to/passwordFile
```