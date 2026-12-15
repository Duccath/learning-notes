# Web standards

## Sources

https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Web_standards

## How the web works

### Clients and servers

Computers connected to the Internet are called **clients** and **servers** :
- **clients** are web user's internet-connected devices, e.g. a computer connected to a Wi-Fi. They use a web-accessing software, usually a web browser like Firefox or Chrome. They send requests to some servers.
- **servers** are computers that store webpages, sites or apps. They send responses to the clients' requests.

### The other parts of the toolbox

For data to get back and forth between clients and servers, we need :
- **An internet connection** that allows a client to send and receive data on the Internet.
- **TCP/IP : Transmission Control Protocol** and **Internet Protocol** are communication protocols that define how data should travel across the Internet.
- **DNS : The Domain Name System** which translates a web address into an IP address.
- **HTTP : Hypertext Transfer Protocol** is an application protocol that defines a language for client and server to speak to each other.
- **Files** :
  - **Code** : Websites are built primarily from HTML, CSS and JavaScript which the browser interprets and assembles into a web page to display to a user
  - **Assets** : All the other items that appear on a website such as images, music, videos, documents... They are not code that the browser interprets.

### What happens when you type a web address into your browser address bar ?

1. The browser goes to the DNS server and gets the real IP address of the web server.
2. The browser sends an HTTP request message to the server, asking it to send a copy of the website to the client. The message is sent using TCP/IP.
3. **If** the server approves the client's request, it send the client a "200 OK" message and starts sending the website's files to the browsers as packets.
4. The browser assembles the packets into a complete web page and displays it to you.

### DNS and how it works at a high level

IP addresses represent a unique location on the web but are not easy to remember.
The DNS uses special servers that match up a web address you type into your browser to the website's real IP address.
Large websites ate made available on multiple servers. As a result, the IP address may vary for the same webiste.

### TCP/IP and HTTP

When data is sent across the web, it is sent in multiple small chunks called **packets**. Each packet contains :
- A **header** which includes details such as the server and client IP address, the details of the protocols used in the transmission, etc.
- A **payload** which contains the actual data sent in the packet.

The reasons why data is sent in small packets :
- **packet loss** : a packet may be dropped or corrupted and it's quicker for the client to request the missing packet rather that the entire file.
- **efficiency** : packets may be routed along different paths. They can arrive out of sequence but the client can use the information in the headers to assemble them in the correct order.

### HTTP syntax at a basic level

#### HTTP request with the GET method

```
GET /contact HTTP/1.1
Host : example.com
```

#### HTTP response

```
HTTP/1.1 200 OK
Content-type : text/html; charset=UTF-8
Date : Fri, 21 June 2024 14:15:33 GMT
Last-Modified: Thu, 17 Oct 2019 07:18:26 GMT
Content-Length: 1234

<!doctype html>
<!-- HTML content follows -->
```
*NB : The full response is more complex than this.*

### Common HTTP response codes 

- **200 OK** indicates that the HTTP request was successfull.
- **301 Moved Permanently** indicates that the request resource has been permanenly moved to a new location, which is provided in the response.
- **400 Bad Request** indicates that the server can't process the request (format error).
- **403 Forbidden** indicates that the server will not give the client access to the requested resource.
- **404 Not Found** indicates that the server cannot find the requested resource : the URL is wrong or the content is deleted without putting a redirect in place.
- **503 Service Unavailable** indicates that the request cannot be handled due to a problem with the server.

### Components of a URL (protocol, domain, and subdomain)

**Uniform Resource Locators (URLs)** define the locations of unique resources on the Internet. A URL is a web address plus a protocol.

```
https://developer.mozilla.org/en-US/
```
- **https** : The **protocol** being used to send the request. HTTPS is a secure version of HTTP that stops people from reading your data while it is being transported.
- **developer.mozilla.org** : The **domain name** of the URL, which represents the top-level location of the server you are connecting to.
- **/en-US/** : The **path** to the resource on the server you are accessing

There are a lot more components that can appear in the URLs : port number, parameters provided by the Web server, anchor.

## The web standards model

> [!NOTE]
> The Internet is the **infrastructure** that enables information to be transported around the world between different servers and clients.
> The web defines **types of information** (content and code) that are transported via the Internet and communications protocols to manage the transport.

### Web standards

**Web standards** are the technologies we use to build websites. These standards exist as **specifications** which detail exactly how the technology should work.  They are intended to be used by software engineers to implement these technologies (usually in web browsers).

The **World Wide Web Consortium (W3C)** is the best known web standard body, an institution that invites groups of people from different technology companies to come together and agree on how the technologies should work. But there are others :
- WHATWG maintains the HTML Living Standard, which describes exactly how HTML should be implemented.
- TC39 and ECMA specify and publish the standard for ECMAScript, which modern JavaScript is based on.
- Khronos publish technologies for 3D graphics, such as WebGL.

### Web standards key principles

#### "Open" standards

The web and web technologies should be open : they are free to both contribute to and use, and not encumbered by patents or licensing.

Because web technologies are created openly, it means that no one company gets to control them. They enable the web to remain a freely-available public resource, where anyone can write the code to build a website for free.

#### Accessible and interoperable

The web and web browsers are fundamentally designed so that web content is accessible to people with disabilities.

In addition, web technologies are intended to be interoperable : browsers should provide the same rendered output for a given input (HTML, CSS or JS code).

#### Don't break the web

Any new web technology should be backwards compatible with what went before it, so existing websites will continue to work in the same way as they did before.

### Overview of modern web technologies

#### HTML, CSS, and JavaScript

HTML, CSS, and JavaScript are the main three technologies you'll use to build a website. They are **front-end (or client-side) languages**. They are run by the browser to produce a website front-end that your users can use. :
- HyperText Markup Language, or **HTML** is a markup language consisting of different elements you can wrap (mark up) content in to give it meaning (semantics) and structure
- Cascading Style Sheets or **CSS** is a rule-based language used to apply styles to your HTML : setting text and background colors, adding borders, animating things, or laying out a page in a certain way.
- **JavaScript** is the programming language we use to add interactivity to websites : dynamic style switching, fetching updates from the server, complex 3D graphics. 
- A **JavaScript API** (Application Programming Interface) is built on top of JavaScript and allows you to control other more complex bits of code or other functionality on your computer (such as hardware devices like your webcam or microphone) in a manageable way.

#### Other web technologies

- **HTTP** for communicating between clients and servers, as mentioned earlier.
- **SVG** for creating and manipulating vector graphics.
- **MathML** for describing mathematical formulae.

### Tools

- **Developer tools** inside modern browsers that can be used to debug your code.
- **Testing tools** that can be used to run tests to show whether your code is behaving as you intended it to.
- **Frameworks and libraries** built on top of JavaScript that allow you to build certain types of websites much more quickly and effectively.
- **Linters and formatters**, which take a set of rules for coding style, look at your code, and update your code to follow those rules. Prettier is an example of a formatter.

### Server-side languages and frameworks

**Back-end (or server-side) languages** are run on the server before the result is sent to the browser to be displayed. A typical use for a server-side language is to get some data out of a database, generate some HTML to contain the data, then send the HTML over to the browser to display it to the user. These technologies are not considered to be "web standards". Example server-side frameworks and languages : ASP.NET (C#), Django (Python), Laravel (PHP), and Next.js (JavaScript).

### Web best practices

#### Progressive enhancement

Creating a minimal experience that provides the essential functionality to all users, and layering on a better experience and other enhancements in browsers that can support them. 

#### Cross-browser compatibility

Trying to make sure your webpage works across as many devices as possible :
- using technologies that all the browsers support
- delivering better experiences to browsers that can handle them (progressive enhancement)
- writing code so that it falls back to a simpler but still usable experience in older browsers 

#### Separating the layers

Putting your content (HTML), styling (CSS), and behavior (JavaScript) in different code files, rather than lumping them all together in the same place.

#### Responsive web design

Making your functionality and layouts flexible so they can automatically adapt to different browsers.

#### Performance

Getting websites to load as quickly as possible, but also making them intuitive and easy to use.

#### Internationalization

Making websites usable by people from different cultures, who speak different languages to your own.

#### Privacy & Security

- **Privacy** refers to allowing people to go about their business privately and not spying on them or collecting more of their data than you absolutely need to.
- **Security** refers to constructing your website in a secure way so that malicious users cannot steal information contained on it from you or your users.

## How browsers load websites

### What files are returned in HTTP responses?

- HTML files, which specify the web page content and its structure.
- CSS files, which specify styling and layout information.
- JavaScript files, which specify the behavior of interactive parts of the web page.
- Media assets such as images, videos, audio files, PDFs, and SVGs.
- Other kinds of file that the browser can't handle natively and therefore hands off to a relevant app on the device to render (for example Word or PowerPoint).

### Web page rendering

The files received in server's responses are processed by the browser and put together into a web page that the user can interact with. This process of assembling the pieces into a web page is called **rendering**.

### Handling HTML

First,  the HTML file that contains the web page content and defines its structure is received by the browser, and parsed. The browser converts it into a tree-like structure called a DOM tree (Document Object Model). The DOM represents the HTML document structure in the computer's memory. 

Certain HTML elements, when parsed, will trigger more HTTP requests:
- link elements referencing external CSS stylesheets.
- script elements referencing external JavaScript files.
- Elements such as <img>, <video>, and <audio>, which reference media files you want to embed in the web page.

### Parsing CSS and rendering the page

Next, the CSS is handled :
- The browser parses the CSS found on the page and sorts the different CSS styling rules into different "buckets" based on which HTML elements they will be applied to. The browser then attaches styles to different elements as required (this intermediate step is called a render tree).
- The render tree is laid out in the structure it should appear in after the rules have been applied.
- The visual display of the page is shown on the screen (this stage is called painting).

### Handling JavaScript

After the CSS has been handled, any JavaScript found on the page is parsed, interpreted, compiled, and executed.

### The browser: a hostile and an awesome programming environment

unlike other programming environments, it is much harder to make guarantees about the environment your front-end code will run on : You cannot know ahead of time all the different combinations of operating system, browser, language, location, network connection, CPU, etc. that your users will have.

As a web developer, you will need to embrace that uncertainty, programming defensively and being conservative with the features you use. 

On the upside, the web is also an awesome programming environment, for many reasons :
- It is designed with universal access in mind.
- App delivery across the web is simple and powerful : no complicated installation process.
- App updates are usually straightforward
- The web community is helpful.