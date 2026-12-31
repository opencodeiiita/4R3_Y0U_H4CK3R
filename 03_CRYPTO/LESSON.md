# Encoding vs Encryption vs Hashing

## 1. Encoding

### Base64

Base64 converts binary data into a readable ASCII format using 64 characters. It is commonly used for transferring data over text-based systems.

It is **not encryption** because it does not use a secret key. Anyone can decode it back to the original data.

```bash
$ echo -n "hello" | base64
aGVsbG8=

$ echo -n "aGVsbG8=" | base64 -d
hello
```

### Hex

Hexadecimal represents data using 16 characters (0-9 and A-F). Each byte is represented by two hexadecimal digits.

It is commonly used in debugging, memory dumps, cryptography and representing binary data.

```bash
$ echo -n "hello" | xxd -p
68656c6c6f

$ echo "68656c6c6f" | xxd -r -p
hello
```

## 2. Classical encryption

### Caesar

Caesar cipher shifts every letter by a fixed number of positions in the alphabet.

The key is the number of positions shifted. For example, with key 3, A becomes D.

It can be broken easily using brute force because there are only 25 possible non-zero shifts. Frequency analysis can also help.

```bash
$ echo "ATTACKATDAWN" | tr 'A-Z' 'D-ZA-C'
DWWDFNDWGDZQ
```

### Vigenère

Vigenère improves on Caesar by using a keyword instead of a single fixed shift. Each letter of the keyword determines the shift applied to the corresponding plaintext letter.

Its weakness is that repeated keywords create patterns. With enough ciphertext, frequency analysis and methods like the Kasiski examination can reveal the key length and help break the cipher.

**CyberChef:** https://gchq.github.io/CyberChef/#recipe=Vigen%C3%A8re_Encode('LEMON')&input=QVRUQUNLQVREQVdO

- Operation: Vigenère Encode
- Key: `LEMON`
- Input: `ATTACKATDAWN`
- Output: `LXFOPVEFRNHR`

### XOR

XOR encryption combines each byte of the plaintext with a key using the XOR operation.

An interesting property is that XORing the result with the same key again restores the original data.

```bash
$ python3 -c "data=b'HELLO'; key=23; encrypted=bytes(b^key for b in data); print('Encrypted:', encrypted.hex()); print('Decrypted:', bytes(b^key for b in encrypted).decode())"

Encrypted: 5f525b5b58
Decrypted: HELLO
```

## 3. Modern encryption: AES

AES (Advanced Encryption Standard) is a modern symmetric encryption algorithm.

Symmetric means the same secret key is used for both encryption and decryption.

The output changes between runs because AES can use a randomly generated salt and initialization vector (IV). This makes encrypting the same message with the same password produce different ciphertexts.

```bash
$ echo -n "Hello World" > message.txt

# Encryption
$ openssl enc -aes-256-cbc -salt -pbkdf2 -a -in message.txt -out encrypted.txt -pass pass:mysecret

# View encrypted data
$ cat encrypted.txt
<encrypted ciphertext - changes on each run>

# Decryption
$ openssl enc -d -aes-256-cbc -pbkdf2 -a -in encrypted.txt -out decrypted.txt -pass pass:mysecret

$ cat decrypted.txt
Hello World
```

## 4. Hashing

### MD5

MD5 generates a fixed-length 128-bit hash from input data.

It cannot normally be reversed because hashing is a one-way process. Unlike encryption, there is no decryption key.

However, attackers can compare hashes against precomputed values or perform brute-force guessing to find the original input.

MD5 is unsafe for security purposes because it has known collision vulnerabilities, meaning different inputs can produce the same hash.

```bash
$ echo -n "hello" | md5sum
5d41402abc4b2a76b9719d911017c592  -
```

### SHA-256

SHA-256 is part of the SHA-2 family and generates a 256-bit hash.

Even changing one letter in the original input produces a significantly different hash. This is known as the avalanche effect.

```bash
$ echo -n "hello" | sha256sum
2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824  -

$ echo -n "Hello" | sha256sum
185f8db32271fe25f561a6fc938b2e264306ec304eda518007d1764826381969  -
```

Notice that changing just the first letter from lowercase to uppercase completely changes the resulting hash.

### Salts

A salt is a random value added to a password before hashing.

It prevents identical passwords from producing identical stored hashes and makes precomputed attacks such as rainbow table attacks much harder.

Each password should have its own unique salt.

```bash
$ python3 -c "import hashlib; p=b'password123'; print('Salt 1:',hashlib.pbkdf2_hmac('sha256',p,b'salt1',100000).hex()); print('Salt 2:',hashlib.pbkdf2_hmac('sha256',p,b'salt2',100000).hex())"

Salt 1: e457c492840f880df9d78a50583470a8d284a1f476facb9d1f287ab594028867
Salt 2: 54c4908ea4b423b0711c57426ef491be0ebee044fed0a0f56d30e5516e41e7a4
```

The password is identical, but changing the salt produces a different hash.

In real applications, password-specific algorithms such as Argon2id, scrypt or bcrypt should be used instead of plain SHA-256.

## 5. Comparison table

| Method | Type | Can it be reversed? | Does it need a key? |
|---|---|---|---|
| Base64 | Encoding | Yes, decoded | No |
| Hex | Encoding | Yes, decoded | No |
| Caesar | Encryption | Yes, decrypted | Yes |
| Vigenère | Encryption | Yes, decrypted | Yes |
| XOR | Encryption | Yes, decrypted | Yes |
| AES | Encryption | Yes, decrypted | Yes |
| MD5 | Hashing | No, one-way | No |
| SHA-256 | Hashing | No, one-way | No |

**Conclusion:**

Encoding changes the representation of data, encryption protects data using a key, and hashing produces a one-way fingerprint of data. They serve different purposes and should not be treated as interchangeable.
