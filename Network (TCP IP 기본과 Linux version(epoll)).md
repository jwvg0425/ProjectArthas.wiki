#Network

## 네트워크 기본
 네트워크로 연결되어 있는 서로 다른 두 컴퓨터가 데이터를 주고받을 수 있도록 하는 것이 네트워크 프로그래밍이다. 인터넷 망이 잘 구축된 대한민국에서 물리적 연결을 당연하게 가정한다면 프로그래머는 소프트웨어적인 데이터 송수신 방법을 고민하면 된다.  
 일반적으로 데이터를 제공하기 위해 대기하며 연결요청을 수락하는 쪽을 서버(Server)라고 한다. 반면 연결요청을 진행하는 측을 클라이언트(Client)라고 한다. 이 서버와 클라이언트 사이에 지켜야할 통신 규약을 프로토콜(Protocol)이라고 하는데 이 스터디에서는 여러 통신규약 중 TCP/IP라는 통신 규약을 중점적으로 다루려고 한다. 그리고 네트워크가 처음 유닉스 환경에서 만들어졌기 때문에 리눅스에 맞는 네트워크 프로그래밍으로 내용을 전개할 것이다. 그 중에서도 중요한 epoll까지의 내용을 다룰 것이며, Windows 환경에 대해서는 Overlapped IO와 함께 다른 페이지에서 따로 (현욱이가!) 정리를 할 예정이다.  
 네트워크를 이해하기 위해서는 소켓에 대해 알아야 한다. 소켓은 물리적으로 연결된 네트워크상에서의 데이터 송수신에 사용할 수 있는 소프트웨어적인 장치를 의미한다. 두 컴퓨터를 연결하기 위해서는 소켓이 필요한 것이다. 그리고 클라이언트인지, 서버인지에 따라 소켓을 다루는 방법이 다른데 아래 그림은 전형적으로 쓰이는 네트워크의 흐름을 보여준다. 아래 그림을 잘 숙지한다면 앞으로 공부하는 데에 큰 어려움이 없을 것이다.
###  
![](https://raw.githubusercontent.com/WooJaeWoo/Smith_Network/master/tcp_prog_000.gif)

위의 흐름이 익숙해졌다면 함수를 하나씩 살펴보자.
###  


## socket()
앞서 언급한대로 소켓은 데이터 송수신에 사용할 수 있는 소프트웨어적인 장치이다. 이 소켓에 네트워크에 필요한 주소정보를 담기도 하고, 주고 받는 데이터를 쓰기(정확히는 입출렵 버퍼를 사용하지만)도 한다. 리눅스에서 사용되는 모든 개념이 파일이라는 논리적 구조를 가진 것처럼 소켓 역시 파일과 같이 읽고 쓸 수 있다. 그래서 네트워크 프로그래밍에서는 파일 입출력에서 사용한 것과 같이 read, write, close 시스템 콜을 사용해서 소켓을 다룬다. 하지만 함수가 같다고 작동이 꼭 파일IO와 같지는 않다. 실제로는 OS가 소켓에 맞는 오버로딩 함수를 제공한다. 아무튼 socket() 함수를 이용하면 file descriptor가 3번부터 배정(0은 standard input, 1은 standard output, 2는 standard error)되어 파일 입출력처럼 읽고 쓰고 닫을 수 있게 된다. 아래는 socket()함수 사용법이다. 

```C++
#include <sys/socket.h>

int socket(int domain, int type, int protocol);
```
domain : 소켓이 사용할 프로토콜 체계(Protocol Family) 정보

> PF_INET - IPv4 인터넷 프로토콜 사용  
> PF_INET6 - IPv6 인터넷 프로토콜 사용  
> PF_LOCAL - 같은 시스템 내에서 프로세스끼리 통신  
> PF_PACKET - Low level socket 인터페이스 이용  
> PF_IPX - IPX 노벨 프로토콜 사용  

type : 소켓의 데이터 전송방식에 대한 정보 전달

> SOCK_STREAM - TCP/IP  
> SOCK_DGRAM - UDP/IP

protocol : 특정 프로토콜 사용을 지정하기 위한 변수, 보통 0 값을 사용

Return Value : 소켓 식별자(file descriptor 번호) 반환, -1이면 소켓 생성 실패

## bind()
네트워크에서 두 소켓을 연결하기 위해서는 IP주소와 PORT번호를 지정해주어야 하는데 이때 사용하는 함수가 bind() 함수이다. 

```C++
#include <sys/socket.h>

int bind(int sockfd, struct sockaddr* sock_addr, socklen_t addr_len);
```

sockfd : 주소를 지정하고자 하는 소켓 디스크립터

sock_addr : 통신 방식과 주소 정보를 담은 구조체

> //sockaddr 구조체는 다음과 같다.   
>  
> struct sockaddr  
> {  
>    sa_family_t  sin_family;   // 주소체계(Address Family)  
>    char         sa_data[14];  // 주소정보  
> };  
 
> //AF_INET(TCP, UDP)를 사용할 경우 sockaddr_in 구조체에 정보를 담아 sockaddr 구조체로 캐스팅한다.  
>  
> struct sockaddr_in  
> {  
>    sa_family_t     sin_family;  // 주소체계(Address Family)  
>    unint16_t       sin_port;    // 16비트 PORT 번호  
>    struct in_addr  sin_addr;    // 32비트 IP주소  
>    char            sin_zero[8]; // 사용되지 않음  
> };  

addr_len : sock_addr 구조체의 크기

Return Value : 0이면 bind 성공, -1이면 실패

## listen()
서버가 주소와 포트를 지정하고 클라이언트를 맞아들일 준비가 되었다면 클라이언트가 오기를 기다려야 한다. 그리고 클라이언트에서 연결 요청이 들어왔을 때 요청을 받아주는 함수가 listen() 함수이다. listen() 함수를 호출하면 OS 내부적으로 연결 요청을 차례대로 저장할 대기 큐(Queue)를 만드는데 listen() 함수는 요청을 받아 대기 큐에 넣기만 할 뿐, 실제적인 데이터 통신에는 관여하지 않는다.

```C++
#include <sys/socket.h>

int listen(int socket, int type, int backlog);
```

socket : listen하며 대기할 소켓 디스크립터

backlog : 대기 메시지 큐의 개수

Return Value : 0이면 성공, -1이면 실패

## accept()
클라이언트의 연결 요청을 서버 쪽에서 받아들이고 클라이언트 소켓과 서버 소켓을 연결해 데이터를 주고 받을 수 있는 상황을 만든다. accept 이후에 소켓에 읽고 쓰기를 하면 TCP/IP 알고리즘에 의해 데이터를 주고 받게 된다.

```C++
#include <sys/socket.h>

int accept(int socket, struct sockaddr* sock_addr, socklen_t* addr_len);
```

socket : 서버 소켓 디스크립터

sock_addr : 클라이언트 주소 정보를 가지고 있는 구조체의 포인터

addr_len : sock_addr이 가리키는 구조체의 크기

Return Value : -1 이외의 값은 새로운 소켓(클라이언트 소켓) 디스크립터, -1은 accept() 실패

## connect()
connect() 함수는 클라이언트 측에서 서버 측으로 연결 요청을 할 때 사용된다. connect 함수가 호출되면 서버로 연결 요청 데이터가 전송되고, 서버에 의해 accept() 함수가 호출되면 서버 소켓과 클라이언트 소켓이 연결되어 데이터 통신이 가능해진다.

```C++
#include <sys/socket.h>

int connect(int sockfd, struct sockaddr* serv_addr, socklen_t addr_len);
```
sockfd : 소켓(클라이언트) 디스크립터

serv_addr : 서버 주소 정보 구조체에 대한 포인터

addr_len : serv_addr 구조체의 크기

Return Value : 0이면 성공, -1이면 실패


## 간단한 에코 서버

클라이언트에서 전달한 메시지를 그대로 서버가 돌려주는 간단한 에코서버 예시를 살펴보겠다. 총 5번의 클라이언트 접속을 허용하는 형태로 작성되었다. 주고 받는 데이터 처리보다 위 함수들의 흐름과 실제 사용에 집중해서 코드를 읽기 바란다.

```C++
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sys/socket.h>

#define BUF_SIZE 1024

void error_handling(char *message);

int main(int argc, char *argv[])
{
	int serverSocket;
	int clientSocket;

	struct sockaddr_in serv_addr;
	struct sockaddr_in clnt_addr;
	socklen_t clnt_addr_size;

	char message[BUF_SIZE];
	int str_len, i;

	if (argc != 2)
	{
		printf("Usage : %s <port>\n", argv[0]);
		exit(1);
	}

	serverSocket = socket(PF_INET, SOCK_STREAM, 0);
	if (serverSocket == -1)
	{
		error_handling("socket() error");
	}

	memset(&serv_addr, 0, sizeof(serv_addr));
	serv_addr.sin_family = AF_INET;
	serv_addr.sin_addr.s_addr = htonl(INADDR_ANY);
	serv_addr.sin_port = htons(atoi(argv[1]));

	if (bind(serverSocket, (struct sockaddr*) &serv_addr, sizeof(serv_addr)) == -1)
	{
		error_handling("bind() error");
	}

	if (listen(serverSocket, 5) == -1)
	{
		error_handling("listen() error");
	}

	clnt_addr_size = sizeof(clnt_addr);

	for (i = 0; i < 5; i++)
	{
		clientSocket = accept(serverSocket, (struct sockaddr*)&clnt_addr, &clnt_addr_size);
		if (clientSocket == -1)
		{
			error_handling("accept() error");
		}
		else
		{
			printf("Conneted Client %d \n", i + 1);
		}
	
		while ((str_len = read(clientSocket, message, BUF_SIZE)) != 0)
		{
			write(clientSocket, message, str_len);
		}
	
		close(clientSocket);
	}
	close(serverSocket);
	return 0;
}

void error_handling(char* message)
{
	fputs(message, stderr);
	fputc('\n', stderr);
	exit(1);
}
```

## 간단한 에코 클라이언트

```C++
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sys/socket.h>

#define BUF_SIZE 1024

void error_handling(char *message);

int main(int argc, char* argv[])
{
	int sock;
	struct sockaddr_in serv_addr;
	char message[BUF_SIZE];
	int str_len;
	int recv_len, recv_cnt;

	if (argc != 3)
	{
		printf("Usage : %s <IP> <port>\n", argv[0]);
		exit(1);
	}

	sock = socket(PF_INET, SOCK_STREAM, 0);
	if (sock == -1)
	{
		error_handling("socket() error");
	}

	memset(&serv_addr, 0, sizeof(serv_addr));
	serv_addr.sin_family = AF_INET;
	serv_addr.sin_addr.s_addr = inet_addr(argv[1]);
	serv_addr.sin_port= htons(atoi(argv[2]));

	if (connect(sock, (struct sockaddr*)&serv_addr, sizeof(serv_addr)) == -1)
	{
		error_handling("connect() error!");
	}
	else
	{
		puts("Connected Success!!!");
	}
	
	while (1)
	{
		fputs("Input message(Q to quit): ", stdout);
		fgets(message, BUF_SIZE, stdin);

		if (!strcmp(message, "q\n") || !strcmp(message, "Q\n"))
			break;

		str_len = write(sock, message, strlen(message));
		
		recv_len = 0;
		while(recv_len < str_len)
		{
			recv_cnt = read(sock, &message[recv_len], BUF_SIZE - 1);
			if (recv_cnt == -1)
			{
				error_handling("read() error!");
			}
			recv_len += recv_cnt;
		}
		message[recv_len] = 0;
		printf("Message from server : %s \n", message);
	}
	close(sock);
	return 0;
}

void error_handling(char *message)
{
	fputs(message, stderr);
	fputc('\n', stderr);
	exit(1);
}
```