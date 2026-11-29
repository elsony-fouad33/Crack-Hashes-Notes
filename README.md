# Crack Hashes – TryHackMe Notes

**Room:** Crack Hashes  
**Platform:** TryHackMe  
**Status:** Completed


---

## 1. Hash Identification & Basics

| Command | Description |
|---|---|
| `nano hash.txt` | Creates a file to store hash values |
| `hashid hash.txt` | Identifies possible hash types based on their format |
| `john --restore` | Resumes a previously interrupted John session |

**Important Concepts:**
- Hash Identification: Determining the possible hashing algorithm used.
- Hashing: A one-way function that converts input data into a fixed-length digest.
- Hash Cracking: Attempting to find an input that produces the same hash.

---

## 2. Hashcat Commands & Modes

### Dictionary Attack

```bash
hashcat -m <MODE> -a 0 hash.txt rockyou.txt
```

- `-m`: Specifies the hash type (Hash Mode).
- `-a 0`: Selects Dictionary Attack.
- `hash.txt`: File containing the target hash.
- `rockyou.txt`: Wordlist containing password candidates.

### Rules-Based Attack

```bash
hashcat -m <MODE> -a 0 hash.txt rockyou.txt -r best64.rule
```

- `-r`: Applies password transformation rules.
- `best64.rule`: A predefined ruleset that modifies password candidates.

### Display Cracked Passwords

```bash
hashcat -m <MODE> hash.txt --show
```

Displays previously recovered passwords from Hashcat's potfile for the specified hash type and input file.

### Additional Commands

| Command | Description |
|---|---|
| `ls /usr/share/wordlists` | Lists available wordlists |
| `hashcat -I` | Displays available OpenCL devices |
| `hashcat --restore` | Resumes a saved Hashcat session |

### Common Hashcat Modes

| Mode | Hash Type |
|---|---|
| `-m 1000` | NTLM |
| `-m 160` | HMAC-SHA1 |

**Note:** Always verify the correct hash mode before starting a cracking operation.

---

## 3. John the Ripper

John the Ripper is an open-source password security auditing and recovery tool used to identify and crack password hashes.

### Important Commands

| Command | Description |
|---|---|
| `john hash.txt` | Automatically detects supported hash formats and starts cracking |
| `john --wordlist=rockyou.txt hash.txt` | Performs a Dictionary Attack |
| `john --format=raw-md5 hash.txt` | Explicitly specifies the hash format |
| `john --list=formats` | Lists supported hash formats |
| `john --show hash.txt` | Displays recovered passwords |
| `john --restore` | Resumes a previous cracking session |

### Important Terminology

- **Password Candidate:** A possible password being tested against a stored hash.
- **Wordlist:** A collection of possible passwords used during dictionary attacks.
- **Hash Format:** The structure and algorithm used to represent a password hash.

---

## 4. John the Ripper vs. Hashcat Architecture

### John the Ripper – Flexible Password Auditing

Main processing components:

1. Password Hash Input
2. Hash Format Parser
3. Cracking Engine
4. CPU SIMD / GPU OpenCL Processing
5. Hash Verification

### Hashcat – Advanced Password Recovery

Main processing components:

1. Hash Input
2. Hash Mode Selection (`-m`)
3. Attack Mode Selection (`-a`)
4. Candidate Generation
5. GPU / CPU Kernel Processing
6. Hash Verification

### Key Differences

| Feature | John the Ripper | Hashcat |
|---|---|---|
| Hash Detection | Automatic detection for supported formats | Usually requires manual mode selection |
| Attack Configuration | Flexible built-in modes | Explicit attack mode selection |
| GPU Support | Supported, depending on build | Strong GPU-focused optimization |
| Main Strength | Flexible password auditing | High-performance hash cracking |

---

## 5. Password Cracking Pipeline & Concepts

### Password Cracking Pipeline

```text
Password Candidate
       |
       v
Hash Function
(MD5 / SHA-1 / bcrypt / Argon2)
       |
       v
Calculated Hash
       |
       v
Compare with Stored Hash
       |
       v
   Match / No Match
```

### Core Technical Concepts

**1. Hash Format Parser**

Responsible for reading and interpreting the structure of a hash, including its format and associated parameters.

**2. Hash Mode Selection**

Specifies the hashing algorithm and format that Hashcat should use through the `-m` option.

**3. Cracking Engine**

The processing component responsible for testing password candidates against the target hashes.

**4. Attack Engine**

Controls how password candidates are generated and tested, such as Dictionary, Combinator, and Brute-Force attacks.

**5. Hash Verification**

Compares the calculated hash against the stored hash to determine whether a password candidate is correct.

---

## 6. Key Takeaways

- Hash identification is an important first step before password auditing.
- Hashcat uses `-m` to specify the hash type and `-a` to select the attack mode.
- John the Ripper supports automatic format detection for supported hashes.
- Dictionary attacks rely on predefined wordlists.
- Rules-based attacks modify password candidates to test common password variations.
- Password cracking helps security professionals understand weak password practices and authentication risks.

**SOC Analyst Perspective:**

Understanding password-cracking techniques helps SOC analysts investigate credential-related attacks, recognize weak password practices, and understand threats such as Brute Force, Password Spraying, and Credential Stuffing.

**Practice Environment:** TryHackMe | Kali Linux | John the Ripper | Hashcat
