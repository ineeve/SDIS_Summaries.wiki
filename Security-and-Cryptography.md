## Security and Cryptography

**Confidentiality** refers to the property of a computer system whereby its information is disclosed only to authorized parties.

**Integrity** is the characteristic that alterations to a system’s assets can be made only in an authorized way.

A **security policy** describes precisely which actions the entities in a system are allowed to take and which ones are prohibited.

Once a security policy has been laid down, it becomes possible to concentrate on the **security mechanisms** by which a policy can be enforced.

### General isues

#### Security Threats

1. Interception: an unauthorized party has gained access to a service or data.
2. Interruption: services or data become unavailable or destroyed
3. Modification: unauthorized changing of data or tampering with a service so that it no longer adheres to its original specifications
4. Fabrication: additional data or activity are generated that would normally not exist

#### Security Mechanisms

1. Encryption: provides a means to implement data confidentiality. In addition, encryption provides support for integrity checks.
2. Authentication: used to verify the claimed identity of a user, client, server, host, or other entity. Typically, users are authenticated by means of passwords, but there are many other ways to authenticate clients.
3. Authorization: after a client has been authenticated, it is necessary to check whether that client is authorized to perform the action requested
4. Auditing: Although auditing does not really provide any protection against security threats, audit logs can be extremely useful for the analysis of a security breach, and subsequently taking measures against intruders.

#### Focus of control
As part of designing a secure system, it is thus necessary to define roles that people may have, and provide mechanisms to support role-based access control.

#### Layering of security mechanisms
An important issue in designing secure systems is to decide at which level security mechanisms should be placed.
In which layer security mechanisms are placed depends on the trust a client has in how secure the services are in a particular layer.

#### Distribution of security mechanisms
Dependencies between services regarding trust lead to the notion of a **Trusted Computing Base** (**TCB**). A TCB is the set of all security mechanisms in a (distributed) computer system that are needed to enforce a security policy, and that thus need to be trusted. The smaller the TCB, the better.

### Cryptography
Fundamental to security in distributed systems is the use of cryptographic techniques.
The basic idea of applying these techniques is simple. Consider a sender S wanting to transmit message m to a receiver R. To protect the message against security threats, the sender first encrypts it into an unintelligible message m', and subsequently sends m' to R. R, in turn, must decrypt the received message into its original form m.

Encryption and decryption are accomplished by using cryptographic methods parameterized by keys. The original form of the message that is sent is called the plaintext, shown as P in the figure below. The encrypted form is referred to as the ciphertext, illustrated as C.

![Intruders and eavesdroppers in communication.](https://i.imgur.com/DvdcQpC.png)

C = E<sub>K</sub>( P ) -> ciphertext C is obtained by encrypting the plaintext P using key K.

P = D<sub>K</sub>( C ) -> decryption of the ciphertext C using key K, resulting in the plaintext P.

There are 3 different types of attacks:
1. An **intruder** may **intercept** the message without either the sender or receiver being aware that eavesdropping is happening. Of course, if the transmitted message has been encrypted in such a way that it cannot be easily decrypted without having the proper key the intruder will see only unintelligible data.
2. **Modifying** the message. Modifying plaintext is easy; modifying ciphertext that has been properly encrypted is much more difficult because the intruder will first have to decrypt the message before he can meaningfully modify it. In addition, he will also have to properly encrypt it again.
3. **Insert** encrypted messages into the system, attempting to make R believe these messages came from S.

In a **symmetric cryptosystem**, also known as **shared-key system** or **secret-key system**, the same key is used to encrypt and decrypt a message.
Let **K<sub>A,B</sub>** be the key shared by A and B.

Symmetric systems used nowadays include Advanced Encryption Standard (**AES**), Triple Data Encryption Standard (**3DES**) and International Data Encryption Algorithm (**IDEA**).

In an **assymetric cryptosystem**, also known as **public-key system**, there is a separate key **K<sub>E</sub>** for encryption and one for decryption, **K<sub>D</sub>**, that together form an unique pair.
One of the keys in an asymmetric cryptosystem is kept private; the other is made public.


Which one of the encryption or decryption keys that is actually made public depends on how the keys are used. For example, if Alice wants to send a confidential message to Bob, she should use Bob’s public key to encrypt the message. Because Bob is the only one holding the associated private decryption key, he is also the only person that can decrypt the message.

On the other hand, suppose that Bob wants to know for sure that the message he just received actually came from Alice. In that case, Alice can keep her encryption key private to encrypt the messages she sends. If Bob can successfully decrypt a message using Alice’s public key (and the plaintext in the message has enough information to make it meaningful to Bob), he knows that message must have come from Alice, because the decryption key is uniquely tied to the encryption key.

Asymmetric systems used nowadays:

| Algorithm | Description |
| -------- | -------- | 
| Rivest-Shamir-Adleman (**RSA**) | supports digital signatures and data encryption |
| Elliptic Curve Digital Signature Algorithm (**ECDSA**) | offers shorter keys that achieve comparable strengths when compared with longer RSA keys |
| Digital Signature Algorithm (**DSA**) | used for digital signatures only |

#### Cypher-Suites
Example: ***TLS_RSA_WITH_3DES_EDE_CBC_SHA***
*TLS* defines the protocol that this cipher suite is for;
*RSA* indicates the key exchange algorithm used;
*3DES_EDE_CBC* indicates the block cipher used to encrypt the message stream.
*SHA* indicates the message authentication algorithm which is used to authenticate a message.