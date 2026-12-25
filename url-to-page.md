# From URL to Webpage: How a Request Travels

1. **DNS Resolution (Finding the IP):**
   When I type a URL, my computer asks a DNS server to translate the human-readable domain into an IP address. Using `nslookup google.com`, I saw it resolve to ` 142.251.222.78`.

2. **TCP 3-Way Handshake (Opening the Connection):**
   Before sending any data, my computer and the server establish a reliable connection using three packets: `SYN` (my device asks to connect), `SYN-ACK` (server agrees), and `ACK` (my device confirms). I captured this live in Wireshark.

3. **TLS Handshake (Securing the Connection):**
   For HTTPS sites, my browser and the server exchange encryption keys and verify the site's SSL/TLS certificate so the traffic is encrypted.

4. **HTTP Request & Response (Loading the Page):**
   My browser sends an HTTP `GET` request for the webpage, and the server sends back the HTML, CSS, and JavaScript files needed to render it on screen.
