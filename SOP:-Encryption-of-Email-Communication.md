Best Practices for Email Encryption

This document highlights the standard operating procedures as well as the best practices for encryption of email based communication.

Software:

Windows (https://www.gpg4win.de/index.html)

Mac (https://gpgtools.org/)

Linux (https://wiki.gnome.org/Apps/Seahorse)

**Generating a key pair:** 

1. Choose a strong passphrase (use https://howsecureismypassword.net/ for reference)
1. Choose an appropriate expiration date for the key (this date can be modified later)
1. Choose a key length of 4096 bits
1. Export the private key for safe storage
1. Maintain multiple copies of the private key
1. Upload the public key to available key servers
1. Send an email to core with your public key attached

**Generating a key revocation certificate**

* Why and When
1. In case the subject suspects compromise of the private key and accompanying passphrase
1. In case the subject plans to migrate to a new key pair
1. In case the subject has forgotten the passphrase for the private key

* Generating the revocation certificate
1. Highlight the key for which you wish to generate the revocation certificate
1. Choose the ‘export key revocation certificate’ option
1. Store this certificate safely and maintain multiple copies

* Using the revocation certificate
1. Import the revocation certificate
1. Verify that the revoked status of the affected key
1. Distribute revoked key to relevant key servers
1. Send an email to core alerting of key revocation attached with both a) revoked public key and b) new public key

* Footnotes:
1. Revocation of a key does not hinder your ability to decrypt messages received in the past
1. A revoked public key cannot be used to encrypt future messages to the recipient
1. A revoked public key can still be used to verify previous digital signatures

**Encryption and decryption of email communication**

1. Encryption and decryption can be performed manually through use of the previously mentioned software suites
1. If a browser or email client add-on must be used: ensure that the add-on in question has no known security vulnerabilities or pitfalls
1. Make sure that your public key is attached to all email messages where you have encrypted a message for the recipient (this will ensure that the recipient is able to encrypt messages sent to you in response)

Encryption of email communication should be practiced in situations where the body of message being transmitted warrants any sort of secrecy or confidentiality.

Information that warrants confidentiality may include items such as account credentials, personal health records and any data that is otherwise sensitive.

**Intra-organisational communication:** if an employee of CIS chooses to encrypt outbound email to a colleague, the receiving employee should ensure that confidentiality is maintained by encrypting any subsequent responses to the email thread