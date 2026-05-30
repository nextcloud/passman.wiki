# Prerequisits:
To share a passman item with another system user, this user must have created at least 1 vault and have sharing keys in all of their vaults (this keys are created by default, but the key size can be changed on the vault settings).

## Sharing is performed with 3 simple steps
1. Find the user and select on the dropdown menu
2. Click the "+" button near the search field
![add example](https://i.imgur.com/MFN6c0J.png)
3. Assign permissions and click share
![create share example](https://i.imgur.com/hp6MQcj.png)

## You can also share a password vía link with users external to the system
This is quite self explanatory, maybe this article can be expanded in the future

# A slightly more technical insight
On vault creation, sharing keys (RSA private/public key pair) are automatically created.

More precisely, on credential sharing, a random (symmetric) “shared_key” is created for the shared credential, which is then used as encryption/decryption key instead of the vault's general access/encryption password. This credential “shared_key” is encrypted with the private shared key of the credential owner's vault.
In the credential model itself: `credential.acl.shared_key` is the shared key of the user with whom the share was made and this is encrypted with the vault key of the vault with which the share was accepted.
This ensures that client-side encryption/decryption with the respective vault key is ultimately always necessary.