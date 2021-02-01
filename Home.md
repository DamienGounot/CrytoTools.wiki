# Welcome to the CrytoTools wiki!

## What is the project ?
MultiProtect is a python script that you can use to cipher and sign data to send it to multiple recipient.
## How it works ? 
### Encryption
* Input file is ciphered using AES-CBC-256.
* A random Kc and IV are generated each time you want to cipher a new document.

For each recipient(s):
* The SHA256 of the recipient's public key is compute.
* Kc and IV are cipher with the recipient's public key.

Then:

* The whole data is hashed using SHA256.
* After, hash is encrypt using private key of sender (signature).
* Signature is added at the end of the data.
* Write it to output file.

Output data is organized like this:

_0x00 || SHA256(kpub-1) || RSA_kpub-1(Kc || IV) || ... || 0x00 || SHA256(kpub-N) || RSA_kpub-N(Kc || IV) || 0x01 || Cipher || Signature_

### Decryption

* Signature is extracted from input file.
* Decrypt of signature, using sender's public key.
* SHA256 of whole data is compute.
* SHA256 of the recipient's public key is compute.
* Compare expected hash with actual hash.
* If hashs are matching then continue.


For each _0x00_ block :

* check if SHA256 match SHA256 of recipient's public key
* If it's the case, decrypt next 256 bytes (which is Kc and IV) using recipient's private key

Finaly :

For _0x01_ block :

* Decrypt it using AES-CBC-256 with Kc and IV
* Decrypted data is write to output file

## Examples

### MultiProject
* Encryption
![Encryption MultiProtect](https://githubimage.000webhostapp.com/CryptoTools/multiprotect-encryption.png)
* Decryption
![Decryption MultiProtect](https://githubimage.000webhostapp.com/CryptoTools/multiprotect-decryption.png)
### Symetric Only 
* In symetric subfolder
![Simetric Only](https://githubimage.000webhostapp.com/CryptoTools/symetric.png)
### Assymetric Only 
* In assymetric subfolder
![Assymetric Only](https://githubimage.000webhostapp.com/CryptoTools/assymetric.png)


