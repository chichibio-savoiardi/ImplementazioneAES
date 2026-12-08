# ImplementazioneAES

A from-scratch implementation of the **AES-128** block cipher in C#, with a small command-line tool to encrypt and decrypt files.

Written as a final-year high school project (December 2021) by Iuri Antico and Alessio Giacobini. The goal was to understand AES by building it directly from the official specification, [NIST FIPS 197](https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.197.pdf), without using any cryptographic library for the cipher itself.

> ⚠️ This is an educational project. It is **not** meant to protect real data: see [Limitations](#limitations).

## Features

- **Full AES-128 cipher and inverse cipher** (FIPS 197, sections 5.1 and 5.3): `SubBytes`, `ShiftRows`, `MixColumns`, `AddRoundKey` and their inverses.
- **Key expansion** (section 5.2) producing the 11 round keys.
- **Arithmetic in GF(2⁸)** for `MixColumns`, implemented by hand.
- **Parallel processing**: blocks are encrypted and decrypted concurrently with `Parallel.For`.
- **Tests** for each transformation, the key schedule and the full cipher, using the example vectors from FIPS 197 (appendices A.1, B and C.1) and checking that decryption restores the input.
- **CLI** with `encrypt`, `decrypt`, `test` and a built-in multi-page `help` manual (in Italian).

## Project structure

| File | Responsibility |
|---|---|
| `CipherCore.cs` | Block-level `Cipher` / `InvCipher` and whole-file `Encrypt` / `Decrypt` |
| `Encryptor.cs` | Round transformations used for encryption |
| `Decryptor.cs` | Inverse round transformations used for decryption |
| `Utility.cs` | S-boxes, key schedule, GF(2⁸) multiplication, byte/matrix helpers |
| `Tests.cs` | Tests against the FIPS 197 vectors |
| `Program.cs` | Command-line interface and help pages |

## Build and run

Requires the [.NET 6 SDK](https://dotnet.microsoft.com/download) or newer (change `TargetFramework` in the `.csproj` to build with a newer SDK).

```bash
git clone https://github.com/chichibio-savoiardi/ImplementazioneAES
cd ImplementazioneAES

# Encrypt: creates file.txt.aes
dotnet run --project ImplementazioneAES -- encrypt file.txt mypassword

# Decrypt: restores file.txt
dotnet run --project ImplementazioneAES -- decrypt file.txt.aes mypassword

# Run the tests
dotnet run --project ImplementazioneAES -- test

# Help manual (pages 0-5)
dotnet run --project ImplementazioneAES -- help 1
```

## How it works

```
password ──MD5──▶ 128-bit key ──key expansion──▶ 11 round keys
                                                       │
file ──split into 16-byte blocks──▶ AES-128 on each block (in parallel) ──▶ file.aes
```

Each 16-byte block goes through an initial `AddRoundKey`, nine full rounds (`SubBytes`, `ShiftRows`, `MixColumns`, `AddRoundKey`) and a final round without `MixColumns`. Decryption applies the inverse transformations in reverse order.

## Limitations

These are known simplifications, kept on purpose to stay focused on the cipher itself:

- **ECB mode**: every block is encrypted independently with the same key, so identical plaintext blocks produce identical ciphertext blocks. A real tool would use an authenticated mode such as GCM.
- **Zero padding**: the last block is padded with zero bytes, which are not removed after decryption. PKCS#7 padding would fix this.
- **Key derivation with MD5**: the password is hashed once with MD5. A real tool would use a slow, salted KDF such as PBKDF2 or Argon2.
- **AES-128 only**: 192- and 256-bit keys are not supported.

## License

[MIT](LICENSE)
