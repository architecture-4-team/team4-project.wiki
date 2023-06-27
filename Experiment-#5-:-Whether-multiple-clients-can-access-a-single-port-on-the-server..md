# Experiment #5: Whether multiple clients can access a single port on the server.

## Results and recommendations
Possible 

The server forks to another process when the client connects and continues to communicate with the client after forking. 
We only used a port of 10,000 and were able to verify that communication was maintained even with multiple clients running. 


## Status 
Concluded 


## Expected outcomes 

### Server Side ( C code )
```c
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>

#define PORT 10000 
#define SERVER_IP "192.168.56.103"
#define BUFFER_SIZE 1024

int main() {
  int server_fd, new_socket, child_socket;
  struct sockaddr_in address;
  int addrlen = sizeof(address);
  char buffer[BUFFER_SIZE] = {0};
  char *message = "Hello from server";

  // Create socket
  if ((server_fd = socket(AF_INET, SOCK_STREAM, 0)) == 0) {
    perror("socket failed");
    exit(EXIT_FAILURE);
  }

  address.sin_family = AF_INET;
  address.sin_addr.s_addr = inet_addr(SERVER_IP);
  address.sin_port = htons(PORT);

  // Bind socket to address
  if (bind(server_fd, (struct sockaddr *)&address, sizeof(address)) < 0) {
    perror("bind failed");
    exit(EXIT_FAILURE);
  }

  // Listen for incoming connections
  if (listen(server_fd, 3) < 0) {
    perror("listen failed");
    exit(EXIT_FAILURE);
  }

  printf("Server listening on port %d\n", PORT);

  while (1) {
    // Accept incoming connection
    if ((new_socket = accept(server_fd, (struct sockaddr *)&address, (socklen_t *)&addrlen)) < 0) {
      perror("accept failed");
      exit(EXIT_FAILURE);
    }

    // Fork to create child process
    if ((child_socket = fork()) == 0) {
      // Child process handles client connection
      // Close the listening socket in the child process
      close(server_fd);

      // Get client IP address
      char client_ip[INET_ADDRSTRLEN];
      inet_ntop(AF_INET, &(address.sin_addr), client_ip, INET_ADDRSTRLEN);
      printf("Connected to client with IP: %s\n", client_ip);

      // Handle client communication
      while (1) {
        // Receive message from client
        if (read(new_socket, buffer, BUFFER_SIZE) < 0) {
          perror("read failed");
          exit(EXIT_FAILURE);
        }
        printf("Client message: %s\n", buffer);

        // Send response to client
        if (send(new_socket, message, strlen(message), 0) < 0) {
          perror("send failed");
          exit(EXIT_FAILURE);
        }

        printf("Response sent to client\n");
      }
      exit(EXIT_SUCCESS);
    } else if (child_socket < 0) {
      perror("fork failed");
      exit(EXIT_FAILURE);
    }

    // Parent process continues to accept new connections
    close(new_socket);
  }

  close(server_fd);

  return 0;
}
```

### Clinet Side ( C code )  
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

## Resources required
- Linux machine ( Ubuntu 18.04 or higer ) 
- gcc compiler 

## Experiment description
N/A

## Duration 
N/A

