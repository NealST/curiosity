# How Does the Internet Actually Work?

The internet is a global network of computers communicating via standardized protocols. Here's a simplified picture of what happens when you visit a website.

## The Journey of a Request

1. **DNS Lookup**: Your browser translates `example.com` into an IP address (e.g., `93.184.216.34`) using the Domain Name System.
2. **TCP Connection**: Your device establishes a reliable connection to the server using the Transmission Control Protocol (TCP), which ensures packets arrive in order.
3. **HTTP/HTTPS Request**: Your browser sends a request for the page. HTTPS encrypts this using TLS (Transport Layer Security).
4. **Routing**: Data travels in small **packets** across many routers, each forwarding them closer to the destination using the Border Gateway Protocol (BGP).
5. **Response**: The server sends back the HTML, CSS, and JavaScript for the page.
6. **Rendering**: Your browser assembles the page and displays it.

## Key Protocols

| Protocol | Purpose |
|---|---|
| IP | Addressing and routing packets |
| TCP | Reliable, ordered delivery |
| HTTP/HTTPS | Web page transfer |
| DNS | Domain name to IP resolution |
| TLS | Encryption for HTTPS |

## Further Reading

- [How Does the Internet Work? — Mozilla](https://developer.mozilla.org/en-US/docs/Learn/Common_questions/Web_mechanics/How_does_the_Internet_work)
