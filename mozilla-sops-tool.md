> Playing with sops

__generate pgp key__ : `gpg --full-generate-key`

__encrypt a file__ : `sops --encrypt --in-place --encrypted-regex 'name' namespace.yml`, where `--encrypted-regex` specify which field has to be encrypted.

__decrypt a file__: `sops --decrypt --in-place --encrypted-regex 'name' namespace.yml` where `--encrypted-regex` specify which field has to be decrypted.
