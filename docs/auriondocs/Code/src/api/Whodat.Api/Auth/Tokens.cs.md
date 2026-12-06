# Tokens

> **File:** `src/api/Whodat.Api/Auth/Tokens.cs`  
> **Kind:** class

```csharp
public static class Tokens
```


The `Tokens` class provides cryptographic token utilities used in authentication workflows. The `Generate` method returns a fresh, cryptographically random token that begins with `wd_` and appends a 32-byte random payload encoded as lowercase hexadecimal; this is produced from a stack-allocated buffer for performance. The `Hash` method computes a SHA-256 digest of the input token by UTF-8 encoding the string and returning the result as lowercase hexadecimal.

## Remarks
Keeping `Generate` and `Hash` together ensures consistent encoding and formatting rules (lowercase hex, UTF-8). The `wd_` prefix helps distinguish these tokens from other random values, and the stack-allocated buffer usage reduces allocations in hot paths.

## Notes
- Ensure callers treat the tokens as opaque secrets; do not log or expose plaintext tokens.
- The hex payload is lowercase by design; maintain this convention when storing or comparing hashes.
