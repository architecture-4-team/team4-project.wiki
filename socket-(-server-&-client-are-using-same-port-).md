# Server Side 





# Clinet Side 
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>

#define PORT 10000 
#define BUFFER_SIZE 1024

int main() {
    int sock = 0;
    struct sockaddr_in serv_addr;
    char buffer[BUFFER_SIZE] = {0};
    char *message = "Hello from client";

    // Create socket
    if ((sock = socket(AF_INET, SOCK_STREAM, 0)) < 0) {
        perror("socket failed");
        exit(EXIT_FAILURE);
    }

    serv_addr.sin_family = AF_INET;
    serv_addr.sin_port = htons(PORT);

    // Convert IP address from string to binary format
    if (inet_pton(AF_INET, "192.168.56.103", &serv_addr.sin_addr) <= 0) {
        perror("invalid address");
        exit(EXIT_FAILURE);
    }

    // Connect to server
    if (connect(sock, (struct sockaddr *)&serv_addr, sizeof(serv_addr)) < 0) {
        perror("connection failed");
        exit(EXIT_FAILURE);
    }

    while( 1 )
    {
      // Send message to server
      if (send(sock, message, strlen(message), 0) < 0) {
          perror("send failed");
          exit(EXIT_FAILURE);
      }

      printf("Message sent to server\n");

      // Receive response from server
      if (read(sock, buffer, BUFFER_SIZE) < 0) {
          perror("read failed");
          exit(EXIT_FAILURE);
      }
      printf("Server response: %s\n", buffer);

      sleep(2);
    }
    close(sock);
    return 0;
}
```