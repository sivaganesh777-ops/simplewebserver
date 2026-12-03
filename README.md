# EX01 Developing a Simple Webserver
## Date: 

## AIM:
To develop a simple webserver to serve html pages and display the Windows Specifications of your Laptop.

## DESIGN STEPS:
### Step 1: 
HTML content creation.

### Step 2:
Design of webserver workflow.

### Step 3:
Implementation using Python code.

### Step 4:
Import the necessary modules.

### Step 5:
Define a custom request handler.

### Step 6:
Start an HTTP server on a specific port.

### Step 7:
Run the Python script to serve web pages.

### Step 8:
Serve the HTML pages.

### Step 9:
Start the server script and check for errors.

### Step 10:
Open a browser and navigate to http://127.0.0.1:8000 (or the assigned port).

## PROGRAM:
from http.server import HTTPServer, BaseHTTPRequestHandler
import platform


class MyServer(BaseHTTPRequestHandler):

    def do_GET(self):
        self.send_response(200)
        self.send_header("Content-type", "text/html")
        self.end_headers()

        html = "<html><body>"
        html += "<h1>My Laptop Specifications</h1>"
        html += "<p>System: " + platform.system() + "</p>"
        html += "<p>Processor: " + platform.processor() + "</p>"
        html += "<p>Machine: " + platform.machine() + "</p>"
        html += "<p>Version: " + platform.version() + "</p>"
        html += "</body></html>"

        self.wfile.write(html.encode())


server = HTTPServer(("localhost", 8000), MyServer)
print("Server started successfully!")
print("Open http://localhost:8000")
server.serve_forever()

## OUTPUT:

<img width="921" height="682" alt="Screenshot 2026-11-25 162454" src="https://github.com/user-attachments/assets/7762232b-7466-4aa7-bd8c-70903755da44" />


## RESULT:
The program for implementing simple webserver is executed successfully.
