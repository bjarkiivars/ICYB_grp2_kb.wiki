```
* Math is not covered for this subject
```

# Random Number 4

* Random numbers need to be "random" and unpredictable
* is 4 a good random number? Range 1-6, sure
* in principle sure, but in a large range, maybe not

### eMudhra
* with distributed numbers (private key example)
* having numbers that are small is a bad thing
* Why are small numbers bad?
* * because a bruteforce atttackers would start guessing lower numbers and could easily guess

* CA (Certificate authority): Is an entity that certifies that you are who say you are

* as such if an attacker is able to get hold of your private keys, the CA would certify the attacker as YOU.

### Why that reaches your laptop
* http**s**: (s): Secure
* * The important part of the (s) is that it verifies that the traffic is being directed to the correct domain
* * uses certificates, that are signed by someone with their private key
* * there is a certificate for the certificate authority

* Root certificates: they sign the certificates of the CAs, because at some point you need to find the root of who is to be trusted
* Intermediate certificates: the certificates that are in between the domain and the root
* freshly minted leaf certificate: bank.example

### What is a private key
* Random is really important for private keys, nobody should be able to guess a private key
* How does a key end up being 4?

## Five tools, five jobs
### hash
* One way function, fixed size, deterministic
* computes hashes from file content, to verify whether the file contents were changed
* There are only so many different hash values, so only so many bits that exist
* * There will always be two values that can lead to the same hash value
* * you can make it unlikely
* * using a hash value as an identifier for data is **wrong**, can never guarantee that it's unique

* Hash does not provide secrecy and authenticity
* a man-in-the-middle could take the sent message by intercepting the message and hash value being sent and modify the message and re-hash and send that to the original destination
* * In this case the message is sent in plain text, no secrecy
* * and the authenticity was changed, so no authenticity

**Bottom line** hash only provides integrity.

### Cryptographic hash
* small changes in the input lead to large and unpredictable changes in the hash output
* properties: 
* * preimage restitant: it's hard to guess the input for the hash value
* * second-preimage resistant: it's hard to find another input that produces the same output
* * Collision resistant: it's hard to find two resistants with the same value
* * avalanche: **TODO**

### Symmetric encryption
* Both sender and receiver need to send the same key
* How do they exchange the secret key? Internet? IN person? How do they agree on a shared secret?
* Does not guarantee: 
* * a man-in-the-middle can not read the message without the key, they can try to guess
* * integrity: the receiver will never know that the message he received is actually the original message
* * a man-in-the-middle could corrupt the communication and the receiver would never really know
* guarantees: confidentiality


### Asymmetric encryption
* Everyone has a pair of keys: public key and a private key
* private key: only the owner can know this
* public key: can be shared and used to encrypt something where only the private key can be used to decrypt the message
* this gives **confidentiality**: only the receiver can read the message (nobody shares a secret)
* * however: this does not guarantee **authenticity**

* cons:
* * should only be done for small inputs (few hundred KBs), because the computation is too expensive

### MAC (Message Authentication Code)
* A hash with a key. HMAC (hash-based MAC)
* Similar to the hash, we send a message and a hash, but this time, we also rely on a shared secret key
* the hash can only be encrypted and decrypted with the secret
* an attacker could not modify the message and the hash value, because they would not have the key required

* does provide:
* integrity
* authenticity

* does not provide: 
- replay protection
* * replay attack: re-sending something that was sent previously, attacker would re-send the message that was sent last week pretending to be the original attacker
- Non-Repudiation:
* * You cannot claim that you didn't do it (I didn't send the message it was you!)


### Signature
* hash the message with the private key
* sender signs the hash value with their own signature | signs with a private key
* send the message together with the signature
* receiver gets the message, to verify the signature, he needs the public key from the sender to verify the message

* provides:
* * integrity
* * authenticity
* * non-repudiation

* cons
* * How do you know that the public key is actually from the sender, how do you tie it to the person?

### Which of these do we use for what?
* detect accidental corruption: hash
* stored a password: password hashing function
* keep data secret in transit: symmetric encryption AEAD mode
* * AEAD: authenticated ecnryption
* prove a message is genuine to someone who shares your key: MAC (HMAC)
* prove a message is genuine to anyone, no shared secret: Signature
* agree a key with a strange: Key agreement (e.g. Diffie-Hellmann key exchange)

* Wrong tool -> math still works, but you are **not** secure with the wrong tool

## When is a hash "broken"
* Broken: it is easier for a hash function to be guessed than not

### Three properties, three failures
* preimage: given a hash, find _an_ input
* Second preimage: given an input, find another with the same hash
* collision: find any two inputs that agree.

* Finding a second preimage is finding the password that produced a hash

## Storing a password

### The server must not know your password
* Server does not store your password in plain text, but instead stores a hash of your password
* attackers would need to decrypt the hash in order to use the password
* Not any hash function will do! Because two passwords CAN lead to the same hash

### Fast is the attacker's advantage
* The hash computation **needs** to be expensive, computing the same hash/decrypting it needs to take a long time
* this slows down attackers by a lot

| Nonce | Salt | Papper |
| --- | --- | --- |
| Number used once | Salt unique with each user | prevents solving offline for finding passwords |
| prevents re-play attacks | prevents attackers guessing common passwords | needs to be stored in secret |

### Standard account creation flow
* password is sent over TLS
* salt generated (random, unique per user)
* a pepper is requested from the vault
* a hash is computed : Argon2id(password + salt + pepper)
* then in the database we store (user | salt | hash) (NOT THE PEPPER)

### Cracking is guessing, intelligently
* Attackers often get a list of possible passwords, leaked passwords and start guessing with a salt in a database leak
* if the hash is sha256 (fast) the attacker can do these trials very quickly and may succeed
* if it's expensive, this can only be a few attempts per minute
* fast: attackers will try, high return
* slow: attacks will bail

### The same mechanism: your Wi-Fi
* WPA2 (Wi-Fi Protected Access 2)
* * derives its key with PBKDF2
* * and uses the network name (SSID) as the salt

* Changing a network name is important
* pre-defined network names have common tables of hashes that attackers could use

### Where do the numbers come from?
* computers are made to be deterministic, as such numbers are not random, but pseudo-random
* what is a source of randomness: user input!
* * this can be used to produce random numbers

### Nonce (Number used once) is not a key
* used for signing, add a random number to whatever you sign
* send another message? Add another number number to it
* if an attacker has seen two messages (two unknowns), two keys used for signing, it's just equations (math) as such an attacker could calculate the private key

### So how does a CA key becomes 4?
* 4 is a perfectly good key in terms of mathematics and nobody really notices until you look and see that 4 is really small
* the key was never generated properly, when this occurs, there is something wrong with how you generated the key
* IT CAN HAPPEN, but verrry unlikely

### Why not just pick one?
* Symmetric: fast! needs a shared key first -> used to share a secret
* Asymmetric: Slow! no shared secret needed -> use most of the time, but no shared key

* Use symmetric to share a key, then switch to asymmetric because it's faster

### Agreeing on a secret in public
* Mixing is commutative, by using a mixed paint from someone else with your secret you get the same output as someone using your mixed paint with their secret
<img width="518" height="256" alt="image" src="https://github.com/user-attachments/assets/cb774f7d-223e-4542-956b-5933943b7c95" />

### The same shape, in four places
* When you connect to a webserver a TLS handshake is created 
* applications use this handshake like WhatsApp, Signal, to create end-to-end messaging

### A shared secret with whom?
* Man-in-the-middle attack (MitM)
* key agreement alone gives you and encrypted channel to **somebody**
* The trick, how do you actually know who you are talking to?
* this is where you would need a third person to verify the integrity

### What a certificate actually says
```
The whole claim
- This public key belongs to this name
- - _according to this issuer._
```

* Need to make sure that you use one public private key pair to sign documents and one public private key pair to encrypt/decrypt
* The certification is a chain of trust (you need to trust everyone in the chain), your browser for example if the root and is the source you trust (the trust chain ends there)
* * same goes for the OS
* You trust the creator of your browser and the creator of your operating system the certificate authority to do the right thing

### Who watches the authorities?
* Certificate Transparency: every issued certificate is publish to a public, append-only log
* browsers refuse certificates that are not in one: basically the browser is warning the user that you might be redirected to an unsecure path and could be compromised if the certificate isn't verified

### A private key is leaked, what now?
* Create a new private key!
* Is that enough?
* * No, you need to delete the public key on the server (every place where it is shared)
* * Everyone needs to be informed that this public key belonging to someone is no longer true
* Updates ensure that certificates are updated 

## Summary
<img width="522" height="363" alt="image" src="https://github.com/user-attachments/assets/30dd4343-dc48-4769-80d0-b728d344d73a" />


