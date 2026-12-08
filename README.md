# EX-NO-13-MESSAGE-AUTHENTICATION-CODE-MAC

## AIM:
To implement MESSAGE AUTHENTICATION CODE(MAC)

## ALGORITHM:

1. Message Authentication Code (MAC) is a cryptographic technique used to verify the integrity and authenticity of a message by using a secret key.

2. Initialization:
   - Choose a cryptographic hash function \( H \) (e.g., SHA-256) and a secret key \( K \).
   - The message \( M \) to be authenticated is input along with the secret key \( K \).

3. MAC Generation:
   - Compute the MAC by applying the hash function to the combination of the message \( M \) and the secret key \( K \): 
     \[
     \text{MAC}(M, K) = H(K || M)
     \]
     where \( || \) denotes concatenation of \( K \) and \( M \).

4. Verification:
   - The recipient, who knows the secret key \( K \), computes the MAC using the received message \( M \) and the same hash function.
   - The recipient compares the computed MAC with the received MAC. If they match, the message is authentic and unchanged.

5. Security: The security of the MAC relies on the secret key \( K \) and the strength of the hash function \( H \), ensuring that an attacker cannot forge a valid MAC without knowledge of the key.

## Program:
```
#include <stdio.h>
#include <string.h>

#define KEY "secretkey"

unsigned int calculate_mac(const char *message, const char *key)
{
    unsigned int mac = 0;
    int i;

    for (i = 0; i < strlen(message); i++)
    {
        mac ^= message[i];
    }

    for (i = 0; i < strlen(key); i++)
    {
        mac ^= key[i];
    }

    return mac;
}

int main()
{
    char message[256];
    unsigned int mac_sent, mac_received;

    printf("Enter the message: ");
    fgets(message, sizeof(message), stdin);

    message[strcspn(message, "\n")] = '\0';

    mac_sent = calculate_mac(message, KEY);
    printf("Generated MAC (sent): %u\n", mac_sent);

    mac_received = calculate_mac(message, KEY);
    printf("Calculated MAC (received): %u\n", mac_received);

    if (mac_sent == mac_received)
    {
        printf("Message is authentic.\n");
    }
    else
    {
        printf("Message integrity check failed.\n");
    }

    return 0;
}
```


## Output:
<img width="583" height="176" alt="image" src="https://github.com/user-attachments/assets/3ac22e7d-d8fb-4845-b5bb-bd5420f86189" />


## Result:
The program is executed successfully.
