# EX-NO-11-ELLIPTIC-CURVE-CRYPTOGRAPHY-ECC

## Aim:
To Implement ELLIPTIC CURVE CRYPTOGRAPHY(ECC)


## ALGORITHM:

1. Elliptic Curve Cryptography (ECC) is a public-key cryptography technique based on the algebraic structure of elliptic curves over finite fields.

2. Initialization:
   - Select an elliptic curve equation \( y^2 = x^3 + ax + b \) with parameters \( a \) and \( b \), along with a large prime \( p \) (defining the finite field).
   - Choose a base point \( G \) on the curve, which will be used for generating public keys.

3. Key Generation:
   - Each party selects a private key \( d \) (a random integer).
   - Calculate the public key as \( Q = d \times G \) (using elliptic curve point multiplication).

4. Encryption and Decryption:
   - Encryption: The sender uses the recipient’s public key and the base point \( G \) to encode the message.
   - Decryption: The recipient uses their private key to decode the message and retrieve the original plaintext.

5. Security: ECC’s security relies on the Elliptic Curve Discrete Logarithm Problem (ECDLP), making it highly secure with shorter key lengths compared to traditional methods like RSA.

## Program:
```

#include <stdio.h>

#define P 17
#define A 2
#define B 2

typedef struct {
    int x, y;
    int infinity;
} Point;

int mod(int n) {
    return (n % P + P) % P;
}

int inverse(int n) {
    for (int i = 1; i < P; i++) {
        if (mod(n * i) == 1)
            return i;
    }
    return -1;
}

Point add(Point p1, Point p2) {
    Point r;

    if (p1.infinity) return p2;
    if (p2.infinity) return p1;

    if (p1.x == p2.x && mod(p1.y + p2.y) == 0) {
        r.infinity = 1;
        return r;
    }

    int m;

    if (p1.x == p2.x && p1.y == p2.y) {
        m = mod((3 * p1.x * p1.x + A) *
                inverse(2 * p1.y));
    } else {
        m = mod((p2.y - p1.y) *
                inverse(p2.x - p1.x));
    }

    r.x = mod(m * m - p1.x - p2.x);
    r.y = mod(m * (p1.x - r.x) - p1.y);
    r.infinity = 0;

    return r;
}

Point multiply(int k, Point g) {
    Point r;
    r.infinity = 1;

    while (k > 0) {
        if (k % 2 == 1)
            r = add(r, g);

        g = add(g, g);
        k /= 2;
    }

    return r;
}

int main() {
    Point G = {5, 1, 0};
    Point M = {6, 3, 0};

    int privateKey = 7;
    int k = 3;

    Point publicKey = multiply(privateKey, G);

    printf("Base Point: (%d, %d)\n", G.x, G.y);
    printf("Private Key: %d\n", privateKey);
    printf("Public Key: (%d, %d)\n",
           publicKey.x, publicKey.y);

    Point C1 = multiply(k, G);
    Point shared = multiply(k, publicKey);

    Point C2 = add(M, shared);

    printf("Encrypted Message: (%d, %d), (%d, %d)\n",
           C1.x, C1.y, C2.x, C2.y);

    Point decrypt = multiply(privateKey, C1);

    decrypt.y = mod(-decrypt.y);

    Point original = add(C2, decrypt);

    printf("Decrypted Message: (%d, %d)\n",
           original.x, original.y);

    return 0;
}
```


## Output:
<img width="1388" height="727" alt="image" src="https://github.com/user-attachments/assets/ff1a24a2-d52b-499c-8c45-90889476a0d0" />


## Result:
The program is executed successfully

