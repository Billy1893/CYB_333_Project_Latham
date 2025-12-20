import socket
import logging
from datetime import datetime
import os

# Ensure log directory exists
LOG_DIR = os.path.expanduser("~/honeypot_logs")
os.makedirs(LOG_DIR, exist_ok=True)

LOG_FILE = os.path.join(LOG_DIR, "honeypot.log")

# Logging setup
logging.basicConfig(
    filename=LOG_FILE,
    level=logging.INFO,
    format="%(asctime)s - %(message)s"
)

HOST = "0.0.0.0"   # Listen on all interfaces (VM only)
PORT = 2222        # Fake SSH port

def start_honeypot():
    sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    sock.bind((HOST, PORT))
    sock.listen(5)

    print(f"[+] Honeypot listening on port {PORT}")
    logging.info("Honeypot started and listening on port 2222")

    while True:
        client, addr = sock.accept()
        ip, port = addr

        print(f"[!] Connection from {ip}:{port}")
        logging.info(f"Connection established from {ip}:{port}")

        try:
            banner = "SSH-2.0-OpenSSH_7.4"
            client.sendall((banner + "\r\n").encode())
            logging.info(f"Banner sent to {ip}: {banner}")

            while True:
                data = client.recv(1024)
                if not data:
                    break

                message = data.decode(errors="ignore").strip()
                logging.info(f"Input received from {ip}: {message}")

                # Simulated response only
                client.sendall(b"Permission denied\r\n")

        except Exception as e:
            logging.error(f"Error handling connection from {ip}: {e}")

        finally:
            client.close()
            logging.info(f"Connection closed for {ip}")
            logging.info("-" * 50)

if __name__ == "__main__":
    start_honeypot()
