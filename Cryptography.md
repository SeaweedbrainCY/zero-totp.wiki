A summary of the cryptographic flows used in Zero-TOTP

# Keys generation process
In the different cryptographic flows, we use different keys. This section defines these keys and details their generation process.
## User derived key
- Name : **User derived key**.
- Notation : `derived_key`.
- Purpose : Encrypt/decrypt the `zke_key`.
- Storage : **NOT stored**.
- Generation process : 
   - The `derived_key` is a cryptographic derivation from the user's passphrase. 
   - The salt is retrieved from the database.
   - Algorithm : PBKDF2 with 700 000 iterations and SHA256 as hash algorithm. The key is derived into an AES-GCM 256 key.
   - Where : In the browser, by the frontend ([deriveKey()](https://github.com/SeaweedbrainCY/zero-totp/blob/main/frontend/src/app/common/Crypto/crypto.ts))
# User creation flow
# User login flow
# Vault encryption flow
# Vault decryption flow