# 대칭키 알고리즘 예시

아래는 AES를 C++로 구현한 간단한 코드 예시입니다. 이 코드는 AES의 ECB 모드(전자 코드북 모드)를 사용하여 128비트 키를 기반으로 데이터를 암호화하고 복호화합니다. 이 코드는 단순히 예시를 제공하기 위한 것이며, 실제 보안용으로 사용하기 위해서는 추가적인 보안 검토와 개선이 필요합니다.
```C++
#include <iostream>
#include <cstring>
#include <openssl/aes.h>

// AES 암호화 함수
void encryptAES(const unsigned char *plaintext, const unsigned char *key, unsigned char *ciphertext) {
    AES_KEY aesKey;
    AES_set_encrypt_key(key, 128, &aesKey);
    AES_encrypt(plaintext, ciphertext, &aesKey);
}

// AES 복호화 함수
void decryptAES(const unsigned char *ciphertext, const unsigned char *key, unsigned char *plaintext) {
    AES_KEY aesKey;
    AES_set_decrypt_key(key, 128, &aesKey);
    AES_decrypt(ciphertext, plaintext, &aesKey);
}

int main() {
    unsigned char key[AES_BLOCK_SIZE] = "0123456789abcdef"; // 128비트 키
    unsigned char plaintext[AES_BLOCK_SIZE] = "Hello World!"; // 평문
    unsigned char ciphertext[AES_BLOCK_SIZE]; // 암호문
    unsigned char decryptedText[AES_BLOCK_SIZE]; // 복호화된 평문

    // 암호화
    encryptAES(plaintext, key, ciphertext);

    // 암호문 출력
    std::cout << "Ciphertext: ";
    for (int i = 0; i < AES_BLOCK_SIZE; ++i) {
        std::cout << std::hex << (int)ciphertext[i];
    }
    std::cout << std::endl;

    // 복호화
    decryptAES(ciphertext, key, decryptedText);

    // 복호화된 평문 출력
    std::cout << "Decrypted Text: " << decryptedText << std::endl;

    return 0;
}
```



캄릭스(Camellia)는 일본과 유럽 연합에서 개발된 대칭 암호화 알고리즘입니다. 아래는 C++에서 캄릭스를 사용하여 암호화와 복호화를 수행하는 간단한 예시 코드입니다. 이 코드는 캄릭스를 직접 구현하는 것이 아니라, OpenSSL 라이브러리에서 제공하는 함수를 사용합니다. 따라서 OpenSSL이 설치되어 있어야 합니다.

```C++
#include <iostream>
#include <cstring>
#include <openssl/camellia.h>

// 캄릭스 암호화 함수
void encryptCamellia(const unsigned char *plaintext, const unsigned char *key, unsigned char *ciphertext) {
    CAMELLIA_KEY camelliaKey;
    Camellia_set_key(key, 128, &camelliaKey);
    Camellia_encrypt(plaintext, ciphertext, &camelliaKey);
}

// 캄릭스 복호화 함수
void decryptCamellia(const unsigned char *ciphertext, const unsigned char *key, unsigned char *plaintext) {
    CAMELLIA_KEY camelliaKey;
    Camellia_set_key(key, 128, &camelliaKey);
    Camellia_decrypt(ciphertext, plaintext, &camelliaKey);
}

int main() {
    unsigned char key[CAMELLIA_BLOCK_SIZE] = "0123456789abcdef"; // 128비트 키
    unsigned char plaintext[CAMELLIA_BLOCK_SIZE] = "Hello World!"; // 평문
    unsigned char ciphertext[CAMELLIA_BLOCK_SIZE]; // 암호문
    unsigned char decryptedText[CAMELLIA_BLOCK_SIZE]; // 복호화된 평문

    // 암호화
    encryptCamellia(plaintext, key, ciphertext);

    // 암호문 출력
    std::cout << "Ciphertext: ";
    for (int i = 0; i < CAMELLIA_BLOCK_SIZE; ++i) {
        std::cout << std::hex << (int)ciphertext[i];
    }
    std::cout << std::endl;

    // 복호화
    decryptCamellia(ciphertext, key, decryptedText);

    // 복호화된 평문 출력
    std::cout << "Decrypted Text: " << decryptedText << std::endl;

    return 0;
}
```