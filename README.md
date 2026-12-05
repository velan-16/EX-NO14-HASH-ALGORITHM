# EX-NO14 – HASH ALGORITHM

## AIM:
To implement the SHA-256 hash algorithm in C and generate a fixed-size hash value for the given input message.

## ALGORITHM:

1. Start the program and include the required header files.
2. Read the input message from the user.
3. Initialize the SHA-256 hash function using the OpenSSL library.
4. Pass the input message to the SHA-256 function for processing.
5. The algorithm processes the message in blocks and performs bitwise operations, logical functions, and modular additions.
6. Generate the final 256-bit hash digest.
7. Display the hash value in hexadecimal format.
8. Stop the program.

## PROGRAM:

```c
#include <stdio.h>
#include <string.h>
#include <openssl/evp.h>

int main()
{
    char message[100];
    unsigned char hash[EVP_MAX_MD_SIZE];
    unsigned int hash_len;

    printf("Enter message: ");
    fgets(message, sizeof(message), stdin);

    message[strcspn(message, "\n")] = '\0';

    EVP_MD_CTX *context = EVP_MD_CTX_new();

    EVP_DigestInit_ex(context, EVP_sha256(), NULL);
    EVP_DigestUpdate(context, message, strlen(message));
    EVP_DigestFinal_ex(context, hash, &hash_len);

    printf("\nSHA-256 Hash Value: ");

    for (int i = 0; i < hash_len; i++)
    {
        printf("%02x", hash[i]);
    }

    printf("\n");

    EVP_MD_CTX_free(context);

    return 0;
}
```

## OUTPUT:

```text
Enter message: Hello Sugavelan

SHA-256 Hash Value:
d8371ce827d30549457bd89478633b72266ac9f6b38c2fdb47759586a9cf81fc
```

## RESULT:

Thus, the SHA-256 hash algorithm was successfully implemented in C, and a 256-bit hash value was generated for the given input message.
