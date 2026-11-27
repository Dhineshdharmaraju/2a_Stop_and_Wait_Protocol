# 2a_Stop_and_Wait_Protocol

### Name: Dhinesh D
### Register Number: 212225040079
### Date: 04-11-2026
## AIM 
To write a python program to perform stop and wait protocol
## ALGORITHM
1. Start the program.
2. Get the frame size from the user
3. To create the frame based on the user request.
4. To send frames to server from the client side.
5. If your frames reach the server it will send ACK signal to client
6. Stop the Program
## PROGRAM
server.py
```py
import socket

s = socket.socket()
s.bind(('localhost', 8000))
s.listen(1)

print("Waiting for connection...")
conn, addr = s.accept()
print("Connected to", addr)

while True:
    data = conn.recv(1024).decode()
    if not data:
        break

    print("Frame received:", data)
    conn.send("ACK".encode())

conn.close()

```

client.py
```py
import socket

s = socket.socket()
s.connect(('localhost', 8000))

n = int(input("Enter number of frames: "))

for i in range(n):
    msg = input("Enter frame: ")
    s.send(msg.encode())

    ack = s.recv(1024).decode()
    print("Received:", ack)

s.close()
```
## OUTPUT

server.py
<img width="615" height="323" alt="image" src="https://github.com/user-attachments/assets/1a3e4be5-947d-4bb7-b42e-fe57d61935c7" />


client.py
<img width="625" height="362" alt="image" src="https://github.com/user-attachments/assets/ba77a817-a99e-4717-8b2b-ca2a874e04e3" />


## RESULT
Thus, python program to perform stop and wait protocol was successfully executed.
