import socket
import logging
from datetime import datetime

# logging setup
logging.basicConfig(
    filename="honeypot.log",
    level=logging.INFO,
    format="%(asctime)s - %(message)s"
)

HOST = "0.0.0.0"   # Listen on all interfaces
PORT = 2222        # Fake SSH port (real SSH is 22)

def start_honeypot():
    sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    sock.bind((HOST, PORT))
    sock.listen(5)

    print(f"[+] Honeypot listening on port {PORT}")

    while True:
        client, addr = sock.accept()
        ip, port = addr
        print(f"[!] Connection from {ip}:{port}")
        logging.info(f"Connection from {ip}:{port}")

        try:
            client.sendall(b"SSH-2.0-OpenSSH_7.4\r\n")

            while True:
                data = client.recv(1024)
                if not data:
                    break

                logging.info(f"{ip} sent: {data.decode(errors='ignore').strip()}")
                client.sendall(b"Permission denied\r\n")

        except Exception as e:
            logging.error(f"Error with {ip}: {e}")

        finally:
            client.close()

if __name__ == "__main__":
    start_honeypot()
