# Encoding vs Encryption vs Hashing

- All these topics come under `cryptography` in cybersecurity.

### How encoding, encryption, and hashing work differently?

- **Encoding** is changes data in another format so that it can be sent from one device to other safely. It requires no key and anyone knowing by which encoding it was done with can reverse it like Base32, Base64 , UTF-8

- **Encryption** is like changing data into something which can only be accessed by someone with a right key and is used to keep data confidential

- **Hashing** is changing data but it cannot be reversed it can be matched only , like same input will give same output but you cannot get input from the output. It creates kind of a one-way fingerprint
 
- All these terminologies are different and sometime confuse us.

- A `cipher` is rule or algorithm which is step by step to encrypt plain text into ciphertext and back via a key 

---

## 1. Encoding (Formatting, Not Security)

Encoding changes how data is represented so systems can store or transmit it safely. It uses **no secret key** and is never secure.

### Base64

Base64 turns raw bytes into 64 ASCII characters (`A-Z`, `a-z`, `0-9`, `+`, `/`, plus `=` padding) so stuff passes cleanly through text-only channels like emails, JWTs, or data URLs.

Since no key is involved anyone can decipher it .

```bash
$ echo -n "hello" | base64
aGVsbG8=

$ echo -n "aGVsbG8=" | base64 -d
hello
```

### Why Base64 is not encryption?
- As it does not use any sort of key and anyone can decode it if they know which encoding was used.

### Hex

Hex writes bytes in base-16 (`0-9`, plus `a-f` / `A-F`), two characters per byte. Handy when reading packet bytes or MAC addresses.

```bash
$ echo -n "hello" | xxd -p
68656c6c6f

$ echo -n "68656c6c6f" | xxd -r -p
hello
```

-`xxd` is used to convert into hexadecimal format
- `-r` flag means reverse ,ie, convert hex to simple text  
---

## 2. Classical Encryption

Encryption scrambles data with a secret key like some sort of rule or pattern so only someone with the right key can reverse (decrypt) it.

### Caesar

Shifts letters along the alphabet by a fixed offset (`A` -> `D` for key 3).But its easy to break by brute force attack we just need to test for 25 possible combo . Can also use case change too.

```bash
$ echo "ATTACKATDAWN" | tr 'A-Z' 'D-ZA-C'
DWWDFNDWGDZQ
```

-`tr` means change from `'A-Z'` to `'D-ZA_C'` meaning D to Z and A to C to make it shift.


### Vigenère

Swaps a single shift for a repeating keyword, so each letter gets shifted differently.

Still cracks under enough text—repeating keys leak structure, frequency checks narrow down the key length.

- **CyberChef:** https://gchq.github.io/CyberChef/#recipe=Vigen%C3%A8re_Encode('LEMON')&input=RlJVSVQ
- **Operation:** Vigenère Encode
- **Key:** `LEMON`
- **Input:** `FRUIT`
- **Output:** `QVGWG`

Here we use `LEMON` as key to encrypt word `FRUIT`

- **Encryption:** `C = (P + K) mod 26`
- **Decryption:** `P = (C - K + 26) mod 26`
 
`P` is the plaintext letter, `K` the key letter and `C` the ciphertext letter, each as a number.
 
| Input | Value |
|---|---|
| Plaintext | `FRUIT` |
| Key | `LEMON` |
 
#### Step 1: Number the alphabet
 
- Number each letter starting as A -> 0 till Z -> 25.
 
#### Step 2: Match the key to the message
 
Both words have 5 letters, so the key is used exactly once.
 
```
Plaintext:  F R U I T
Key:        L E M O N
```
 
#### Step 3: Encrypt
 
If `P + K` is 26 or more, subtract 26.
 
| # | Plain (P) | Key (K) | P + K | mod 26 | Cipher |
|---|---|---|---|---|---|
| 1 | F (5) | L (11) | 16 | 16 | **Q** |
| 2 | R (17) | E (4) | 21 | 21 | **V** |
| 3 | U (20) | M (12) | 32 | 6 | **G** |
| 4 | I (8) | O (14) | 22 | 22 | **W** |
| 5 | T (19) | N (13) | 32 | 6 | **G** |
 
**Output: `QVGWG`**
 
#### Step 4: Decrypt (check)
 
If `C - K` is negative, add 26.
 
| # | Cipher (C) | Key (K) | C - K | mod 26 | Plain |
|---|---|---|---|---|---|
| 1 | Q (16) | L (11) | 5 | 5 | **F** |
| 2 | V (21) | E (4) | 17 | 17 | **R** |
| 3 | G (6) | M (12) | -6 | 20 | **U** |
| 4 | W (22) | O (14) | 8 | 8 | **I** |
| 5 | G (6) | N (13) | -7 | 19 | **T** |
 
The result is `FRUIT`, which matches the original message.
 
#### Observations
 
- `G` appears twice in the ciphertext but comes from different letters: `U` (with key `M`) and `T` (with key `N`). This makes simple frequency analysis harder.
- The key is as long as the message, so it does not repeat here. It is still not a one-time pad, because `LEMON` is a dictionary word rather than a random key.

### XOR

Bitwise XOR mixes plaintext bytes with a key, and running XOR with the same key again brings the original bytes back (since $(P \oplus K) \oplus K = P$). Only a properly used one-time pad—random, as long as the message, never reused—is unbreakable.

```bash
$ python3 -c "data=b'HELLO'; key=23; encrypted=bytes(b^key for b in data); print('Encrypted:', encrypted.hex()); print('Decrypted:', bytes(b^key for b in encrypted).decode())"

Encrypted: 5f525b5b58
Decrypted: HELLO
```
- The above python script has basically a `^` operator which is XOR operator for python. 

-For ex encrypting `A` with `K` works like this.

#### Encrypt
 
```
Plain   A   01000001
Key     K   01001011
            --------
Cipher      00001010   
```

#### Decrypt
 
```
Cipher      00001010
Key     K   01001011
            --------
Result  A   01000001
```

---

## 3. Modern Encryption: AES

- In cipher there are basically 2 types - one is symmetric cipher which uses one single key ; while other asymmetric cipher uses two linked keys - a public key to lock the data and a private key to unlock it.

AES (Advanced Encryption Standard) is symmetric cipher—the same secret key locks and unlocks the data across 128-bit blocks - (A block cipher which scrambles data in fixes chunks of data) (using 128-, 192-, or 256-bit keys) and multiple rounds of substitution, shifting, mixing, and key addition.

In the commands below, the output shifts across runs because OpenSSL's `enc` wrapper (`-pbkdf2` + `-salt`) derives the key with a random salt, and CBC mode applies a random initialization vector (IV). Notice `-a` only Base64-encodes the already-encrypted ciphertext so it prints cleanly in the terminal.

```bash
$ echo -n "Hello World" > message.txt

# Encrypt
$ openssl enc -aes-256-cbc -salt -pbkdf2 -a -in message.txt -out encrypted.txt -pass pass:mysecret

$ cat encrypted.txt
U2FsdGVkX18j54tbDxiG/tGPt8faABGi9PB4qsCGN/c=         

# Decrypt
$ openssl enc -d -aes-256-cbc -pbkdf2 -a -in encrypted.txt -out decrypted.txt -pass pass:mysecret     

$ cat decrypted.txt
Hello World
```
- (a base64 output via flag `-a`
- (for decrypting `-d` i used
- Here OpenSSL is a tool that is used to encrypt text using symmetric cipher (AES) and a key in the above cli `aes` means encode symmetric.

---

## 4. Hashing (One-Way Fingerprints)

Hashing turns input of any size into a fixed-length fingerprint, called a digest. Unlike encryption, there's no key and it isn't meant to be reversed. The same input gives the same digest , is not reversible and it is impossible to find 2 inputs with same digests.

### MD5

Produces a 128-bit digest (32 hex characters) . But two diff inputs can have same MD5 hash

- **MD5 is not encryption** because it cannot be decrypted back into plaintext.

Broken for security: collisions exist (different inputs can produce the same digest), and fast hardware chews through guesses or lookup tables.

```bash
$ echo -n "hello" | md5sum
5d41402abc4b2a76b9719d911017c592  -
```

### SHA-256

Part of the SHA-2 family with a 256-bit output. Small edits change the digest completely (the avalanche effect).

```bash
$ echo -n "hello" | sha256sum
2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824  -

$ echo -n "Hello" | sha256sum
185f8db32271fe25f561a6fc938b2e264306ec304eda518007d1764826381969  -
```

### Salts

A salt is random data mixed in before hashing so identical passwords don't share identical hashes and rainbow tables lose their shortcut. Every password should have its own unique salt. So even same inputs do not generate same hashes if they have different salts mixed with them.

```bash
$ python3 -c "import hashlib; p=b'password123'; print('Salt 1:',hashlib.pbkdf2_hmac('sha256',p,b'salt1',100000).hex()); print('Salt 2:',hashlib.pbkdf2_hmac('sha256',p,b'salt2',100000).hex())"

Salt 1: e457c492840f880df9d78a50583470a8d284a1f476facb9d1f287ab594028867
Salt 2: 54c4908ea4b423b0711c57426ef491be0ebee044fed0a0f56d30e5516e41e7a4
```

- The above py cmd shows 2 diff salts mixed with same password btu gave diff hashes.

---

## 5. Comparison Table

| Method | Type | Can it be reversed? | Does it need a key? |
| --- | --- | --- | --- |
| Base64 | Encoding | Yes (decode) | No |
| Hex | Encoding | Yes (decode) | No |
| Caesar | Encryption | Yes (decrypt) | Yes |
| Vigenère | Encryption | Yes (decrypt) | Yes |
| XOR | Encryption | Yes (decrypt) | Yes |
| AES | Encryption | Yes (decrypt) | Yes |
| MD5 | Hashing | No (one-way) | No |
| SHA-256 | Hashing | No (one-way) | No |
| Salted hash (e.g. PBKDF2) | Hashing + salt | No (one-way) | Salt (not a secret key) |

Bottom line: encoding formats data, encryption hides it with a key, and hashing fingerprints it one way. They solve different problems and aren't interchangeable. But they all can be used together to create a secure data.

---

