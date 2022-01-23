# Welcome to the UDP_chat_server wiki!

## Under this Repository we have worked to 
* Create our own Chat Servers, and establish a network to transfer data using Socket Programing by creating both Server and Client machine as Sender and Receiver both. 
*  this program uses UDP data transfer protocol.
*  Use multi-threading concept to get and receive data parallelly from both the Server Sides. 


## Socket Programming:-

Sockets can be thought of as endpoints in a communication channel that is bi-directional, and establishes communication between a server and one or more clients.

The socket on the server side associates itself with some hardware port on the server side. Any client that has a socket associated with the same port can communicate with the server socket.

## What is a Server?
A server is either a program, a computer, or a device that is devoted to managing network resources. Servers can either be on the same device or computer or locally connected to other devices and computers or even remote. There are various types of servers such as database servers, network servers, print servers, etc.

## What is a Client?
A client is either a computer or software that receives information or services from the server. In a client-server module, clients requests services from servers. The best example is a web browser such as Google Chrome, Firefox, etc.

![](https://media-exp1.licdn.com/dms/image/C4E12AQHwWz9M6za-cw/article-inline_image-shrink_1000_1488/0/1618824643351?e=1648684800&v=beta&t=oglWapRD_G1BMr1jSd8QLoRfsRdON6I0jx7J3v9YrE0)

let’s take a closer look at the interaction between two communicating processes that use UDP sockets:-

Before the sending process can push a packet of data out of the socket, when using UDP, it must first attach a destination address to a packet. After the packet passes through the sender’s socket, the internet will use this destination address to route the packet through the internet to the socket in the receiving process. When the packet arrives at the receiving socket, the receiving process will retrieve the packet through the socket, and then inspect the packet’s contents and take appropriate action.

UDP sockets:-

UDP is a connection-less and non-stream oriented protocol. It means a UDP server just catches incoming packets from any and many hosts without establishing a reliable pipe kind of connection.

![](https://media-exp1.licdn.com/dms/image/C4E12AQF9ChGsdevTGw/article-inline_image-shrink_1000_1488/0/1618824370726?e=1648684800&v=beta&t=4ABgjMJGJmvfI7N_2U8e7jiud7TNxbTFQr8bKbV5AgE)

### This is how the output looks like: 

![](https://github.com/simranquirky/UDP_chat_server/blob/main/Screenshot%20(578).png)