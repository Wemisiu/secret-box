# Secret Box - Wemisiu

Two-level cryptographic challenge container built with Docker. Only pre-encrypted files are shipped in the image.

## Build and Run from GitHub

    docker build -t wemisiu-box https://github.com/Wemisiu/secret-box.git#main
    docker run --rm wemisiu-box

## Locks

- Level 1 (locks/secret1.txt): Caesar cipher.
- Level 2 (locks/secret2.txt): AES-256-CBC (-salt -pbkdf2 -a) with a password from wordlist.txt.

## Proving a Break

Open a GitHub Issue on this repository with the SHA-256 hash of the flag (echo -n 'FLAG{...}' | sha256sum). Never post the plaintext flag or password.
