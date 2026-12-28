## **Central processing unit (CPU)**

The _CPU_ is commonly referred to as the brain of the computer. The CPU executes instructions and performs calculations for the computer to complete tasks. There are multiple types of CPUs that have different specifications—including clock speed, number of cores, and cache size—which all affect performance. The performance of the CPU has a major impact on how quickly programs load and how smoothly they run. Clock speed measures the number of cycles your CPU executes per second. Clock speed is measured in gigahertz, or GHz.Modern computers also have multicore CPUs. Multicore processors are a type of CPU that contain multiple independent processing units (also known as _cores_) on a single physical chip. Each core can execute instructions independently, which means that a multicore CPU can process multiple tasks in parallel (also known as _parallel processing_).

## **Random access memory (RAM)**

_RAM_ is temporary memory where data and instructions are stored for quick access by the CPU. The amount of RAM in a computer directly affects the computer's multitasking capabilities and overall performance.The capacity of RAM is measured in gigabytes (GB). When you power off your computer, anything that was written to RAM will disappear. RAM is also known as _volatile storage_ or _ephemeral storage_ because of its temporary nature.

## **Hard disk drive (HDD) and Solid-state drive (SSD)**

_HDDs_ are traditional storage devices that use spinning disks and mechanical read/write heads that move around the disk. These drives are usually less performant and more prone to failure than SSD drives._SSDs_ are newer, faster storage devices that use a technique called flash memory. SSDs have no moving parts, which makes them more durable and faster than HDDs. SSDs are preferred for most use cases. However, HDDs are preferred for mass storage because of their larger storage capacities and lower cost per gigabyte.

## **Motherboard**

The _motherboard_ is the main circuit board of the computer, and it connects all the hardware components. It houses the CPU, RAM slots, expansion slots, and other essential connectors.When choosing components, it's important to ensure compatibility with the motherboard, such as socket type for the CPU, or the type and speed of the RAM.

## **Networking hardware**

Networking hardware includes devices such as routers, modems, and network interface cards (which are commonly called _network cards_). Network cards are inside a computer, and they make it possible for a computer to connect to a network. Network cards provide the physical interface between the computer and the network so that data can be transmitted over network connections.Routers are like the central hub or manager of a network, and they connect different devices to each other and to the internet. A router acts as a type of traffic controller, directing small pieces of information (also known as _data packets_) between these devices.A modem is a device that connects your computer or local network to the internet. It translates digital signals from your computer into a format that can be transmitted over a specific communication network, such as cable or telephone lines. The modem acts as a bridge between your local network and the wider internet.

## **Graphics processing unit (GPU)**

If you’ve worked around IT in general, you might have heard the term _GPU_ when talking about computationally expensive tasks. GPUs are specialized processors. They are primarily used for rendering graphics, and accelerating tasks related to image and video processing.GPUs are crucial for gaming, graphics-intensive applications, and tasks such as video editing. Some CPUs have integrated graphics capabilities, but others require a dedicated GPU.

## **Peripherals**

_Peripherals_ is the term used to refer for input/output devices, such as keyboards, mice, monitors, printers, and scanners.

---
## **Client-to-site VPN**

The client-to-site VPN is also known as the remote access VPN.A client-to-site VPN allows individual users (clients) to securely connect to a company's private network (site) from anywhere on the internet. The user's device acts as the client, and it connects to the company's site through a VPN service or VPN server. With this type of VPN, remote workers or employees who need secure access to company resources can work from outside the office. The client-to-site VPN provides individual users with secure and encrypted access to the company's internal network.AWS offers a solution called AWS Client VPN. It is a fully managed remote access VPN solution that a remote workforce can use to securely access resources within both AWS and the company’s on-premises network. The AWS Client VPN is designed to be fully elastic. It can automatically scale up or down, based on demand. When a company migrates applications to AWS, their users can access these applications in the same way before, during, and after the move. AWS Client VPN, including the software client, supports the OpenVPN protocol..

## **Site-to-site VPN**

This modality is also known as the router-to-router VPN. A site-to-site VPN establishes a secure connection between two or more physical locations (sites) over the internet. The VPN connection is typically established between the routers or firewalls at each site, instead of between individual devices.A site-to-site VPN is designed to connect entire networks of different offices, data centers, or branches to create a unified and secure network. This type of VPN makes it possible to share resources and data between connected sites, like they were on the same local network.AWS offers a solution called AWS Site-to-Site VPN. It is is a fully managed service that’s designed to create a secure connection between a company’s data center (or branch office) and their AWS resources by using IP Security (IPSec) tunnels. When a company uses AWS Site-to-Site VPN, they can connect to both their virtual private clouds (VPCs) and AWS Transit Gateway. In addition, they can use two tunnels per connection for increased redundancy..

## **Summary**

VPNs are an entire world in themselves!In summary, a client-to-site VPN connects individual users to a company's network. In contrast, a site-to-site VPN connects entire networks of different physical locations, and it allows the sites to communicate securely like they were part of the same network.In the corporate world, a VPN helps with _environment isolation_ regardless of the type of VPN you choose. Companies use VPNs to create isolated virtual tunnels that link remote employees or third-party offices to the central network. This isolation is designed to confine data and communications within the designated network, and to minimize the risk of unauthorized access or data leaks.

---
## **What are the different types of virtualization?**

Virtualization is creating a virtual version of something real. In the context of computers, it's about creating virtual machines (VMs), which are like mini computers that run inside your main computer. Each VM acts as if it's a completely independent computer with its own operating system, applications, and resources.

Virtualization software, often called a _hypervisor_, manages these virtual machines. It sits between the physical hardware (your actual computer) and the virtual machines. The hypervisor makes sure each VM gets the resources it needs without interfering with the others. This way, you can run different operating systems and applications on the same physical hardware without conflicts.

Computer virtualization is about making the most out of your computer's resources by creating virtual machines that act like separate computers, even though they're all sharing the same underlying hardware.

You can use virtualization technology to get the functions of many different types of physical infrastructure with all the benefits of a virtualized environment. You can go beyond virtual machines to create a collection of virtual resources in your virtual environment.

### **Server virtualization**

Server virtualization is a process that partitions a physical server into multiple virtual servers. It’s an efficient and cost-effective way to use server resources and deploy IT services in an organization. Without server virtualization, physical servers use only a small amount of their processing capacities, which leaves devices idle.

### **How is server virtualization different from containerization?**

Containerization is a way to deploy application code to run on any physical or virtual environment without changes. Developers bundle application code with related libraries, configuration files, and other dependencies that the code needs to run. This single package of the software, called a container, can run independently on any platform. Containerization is a type of application virtualization.You can think of server virtualization like building a road to connect two places. You need to re-create an entire virtual environment and then run your application on it. By comparison, containerization is like building a helicopter that can fly to either of those places. Your application is inside a container and can run on all types of physical or virtual environments.

### **Storage virtualization**

Storage virtualization combines the functions of physical storage devices, such as network-attached storage (NAS) and storage area network (SAN). A company can pool the storage hardware in their data center, even if it comes from different vendors or they are of different types. Storage virtualization uses all the physical data storage and creates a large unit of virtual storage that can be assigned and controledl by using management software. IT administrators can streamline storage activities (such as archiving, backup, and recovery) because they can combine multiple network storage devices virtually into a single storage device.

### **Network virtualization**

Any computer network has hardware elements, such as switches, routers, and firewalls. An organization with offices in multiple geographic locations can have several different network technologies working together to create its enterprise network. Network virtualization is a process that combines all of these network resources to centralize administrative tasks. Administrators can adjust and control these elements virtually, without touching the physical components, which simplifies network management.Network virtualization includes the following two approaches:

- **Software-defined networking:** Software-defined networking (SDN) controls traffic routing by taking over routing management from data routing in the physical environment. As an example, consider a company that wants to provide consistent call quality in all online meetings. The company can program their system to prioritize video-call traffic over application traffic.
    
- **Network function virtualization:** Network function virtualization technology is designed to improve network performance by combining the functions of network appliances—such as firewalls, load balancers, and traffic analyzers—that work together.
    

### **Data virtualization**

Modern organizations collect data from several sources and store it in different formats. They might also store data in different places, such as in a cloud infrastructure and an on-premises data center. Data virtualization creates a software layer between this data and the applications that need it. Data virtualization tools process an application’s data request and return results in a suitable format. Thus, organizations use data virtualization solutions to increase flexibility for data integration and support cross-functional data analysis.

### **Application virtualization**

Application virtualization pulls out the functions of applications to run on operating systems other than the operating systems that they were designed for. For example, users can run a Windows application on a Linux machine without changing the machine configuration.

### **Desktop virtualization**

Most organizations have nontechnical staff that use desktop operating systems to run common business applications. For instance, consider the following scenarios:

- A customer service team requires a desktop computer with Windows 10 and customer-relationship management (CRM) software.
    
- A marketing team requires Windows 11 for sales applications.
    

A company can use desktop virtualization to run these different desktop operating systems on virtual machines, which their teams can then access remotely. This type of virtualization is designed to make desktop management efficient and secure, and to save money on desktop hardware.

---
## **Web Servers**

Every website needs a web server. A web server is specialized software that’s designed to respond to incoming Hypertext Transfer Protocol (HTTP) requests from clients. Clients are typically web browsers, but they can also be other types of frontends. The primary function of a web server is to store, process, and deliver webpages and other resources to users on request. When you enter a website's URL into your browser, it sends a request to the web server that hosts that website.

The web server processes this request, retrieves the requested resources (such as HTML documents, images, CSS files, and JavaScript files), and sends them back to the client's browser to be rendered and displayed as a complete webpage.

## **Web Applications**

Unlike web servers, web applications are dynamic and interactive programs that live on the server side and are accessed through a web browser. Web applications are responsible for processing user inputs, performing various operations, performing business logic, and generating dynamic content that is sent back to the user's browser for display.

One example of dynamic content is this: say that you’re visiting a social media website. When you load the homepage, it pulls up content posted by other users who you follow. If somebody else logs in, they will get different data because you are both follow different people. This is an example of dynamic content, and the dynamic nature of a website is handled by a backend web application.

Web applications use server-side programming languages like Python, Java, .NET, Ruby, PHP, or JavaScript (Node.js) to handle user requests and interact with databases or other data sources. These applications can be as simple as a contact form or as complex as a social media platform or online shopping portal.

## **Backend Programming Languages**

Web applications rely on server-side programming languages to handle requests, process data, perform business logic, and interact with databases. Popular backend languages include Python, Ruby, PHP, and JavaScript (Node.js), among others. Web applications are written by using backend programming languages.

## **Databases**

Databases store and manage the website's data, such as user information, product catalogs, and content. Common databases used in web development include MySQL, PostgreSQL, MongoDB, and Microsoft SQL Server. AWS offers many different database services to host database in the cloud, such as Amazon Relational Database Service (Amazon RDS).

For more information about databases on AWS, see [AWS Cloud Databases.](https://aws.amazon.com/products/databases/)

## **Web Frameworks**

Web frameworks provide a structured and organized way to build web applications. They offer prebuilt components, libraries, and tools that simplify development tasks when building web applications. Examples of web frameworks include Django (Python), Ruby on Rails, and Express.js (Node.js).

---
# Web application architectures

Technology and architectural design come together to shape the digital experiences that you encounter every day. In this reading, you learn about two crucial concepts for web applications: _layered architectures_ and _microservices_. These approaches have significantly impacted how web applications are developed, deployed, and scaled because they offer efficient solutions to complex challenges.

Layered architectures help organize web applications into distinct and manageable layers, which facilitates better maintenance and separation of concerns. In contrast, microservices revolutionized the way applications are built. Microservices break applications down into small, independent services that can be developed, deployed, and scaled individually.

As usual, there is no better option between the two except for the option that best suits your needs. In this reading, you explore the typical layers in a layered architecture, in addition to microservices. You also learn how you can use various AWS services at each layer or in microservices.

## **Layered architectures**

Layered architectures are also known as _N-tier architectures_. They are usually found in monolithic applications. (Monolithic applications are described later in this reading.) The monolithic approach to designing software systems is commonly used for web applications. The concept involves dividing the application into distinct layers. Each layer is responsible for specific functionalities, and each layer promotes a clear separation of tasks. This architectural style is simpler to begin with, and can suit a variety of workloads, from blogs to ecommerce.

### **1. Frontend layer**

The frontend layer is also known as the _presentation layer_. It’s responsible for user interfaces and interactions. The frontend handles user inputs, displays data, and communicates with the underlying layers. AWS offers several services that facilitate the presentation layer, including the following:

- **Amazon Elastic Compute Cloud (Amazon EC2)**: Can run many different kinds of resources, including your application frontend
    
- **Amazon Simple Storage Service (Amazon S3)**: Is primarily a storage service, but offers a feature to host highly scalable static HTML websites
    
- **Elastic Load Balancing**: Automatically distributes incoming application traffic across multiple targets and virtual appliances in one or more Availability Zones
    
- **Amazon CloudFront**: Is a content delivery network (CDN) service that’s designed to deliver web content (including static and dynamic components) with low latency and high transfer speeds
    
- **Amazon API Gateway**: Helps build and manage APIs to expose backend services to frontend applications
    

### **2. Application layer**

The application layer is also known as the _middle tier_. It contains the core business logic of the web application. This layer processes user requests from the frontend layer, orchestrates data flow, and manages application-specific rules. AWS services that you can use for the application layer include the following:

- **Amazon EC2:** Can run many different kinds of resources, including your application logic
    
- **AWS Lambda:** Is a serverless computing service you can use to run code without managing servers; works well for executing discrete application logic
    
- **AWS Step Functions**: Enables the coordination and sequencing of Lambda functions to build scalable and robust workflows
    

### **3. Database layer**

The database layer manages data storage and retrieval. It stores and retrieves information from data that belongs to users, applications, caches, or other data sources. AWS provides various services for the data layer, including the following:

- **Amazon EC2:** Can run many different kinds of resources, including your application database
    
- **Amazon Relational Database Service (Amazon RDS):** Offers managed database services for popular relational databases such as MySQL, PostgreSQL, and Oracle.
    
- **Amazon DynamoDB:** Is a fully managed NoSQL database service that’s designed to provide scalability and low-latency access for large-scale applications
    

## **Amazon EC2 and its role**

Did you notice that Amazon EC2 is included in every layer? Depending on how you architect your application, you might need to run an operating system that you can control. Though managing the operating system gives you more control, it provides less convenience. (Again, no one solution is better than another because what matters is meeting your needs.) However, more control over the operating systems means more responsibility. When you manage the operating system, you also need to configure the operating system (including security patches) for every step.

You can think of Amazon EC2 as a cloud wildcard because it has many uses, and you can use it as a component in different layers. Understanding how to use Amazon EC2 for the basic stack of compute, network, and storage is a powerful tool for cloud consultants and technologists in the industry.

## **Microservices**

Microservices are an architectural and organizational approach to software development where software is composed of small independent services that communicate over well-defined APIs. These services are owned by small, self-contained teams.

Microservices architectures can make applications easier to scale and faster to develop, which in turn can foster innovation and accelerate time-to-market for new features.

## **Monolithic architectures compared to microservices architectures**

With monolithic architectures, all processes are tightly coupled and run as a single service. If one process of the application experiences a spike in demand, the entire architecture must be scaled. Adding or improving a monolithic application’s features becomes more complex as the code base grows. This complexity can limit experimentation and make it difficult to implement new ideas. Monolithic architectures add risk for application availability because many dependent and tightly coupled processes increase the impact of a single process failure.

With a microservices architecture, an application is built as independent components that run each application process as a service. These services communicate through a well-defined interface by using lightweight APIs. Services are built for business capabilities, and each service performs a single function. Because they run independently, each service can be updated, deployed, and scaled to meet demand for specific functions of an application.

## **Characteristics of microservices**

Microservices often have the following characteristics.

#### **Autonomous**

Each component service in a microservices architecture can be developed, deployed, operated, and scaled without affecting the functioning of other services. Services don’t need to share any of their code or implementation with other services. Any communication between individual components happens through well-defined APIs.

#### **Specialized**

Each service is designed for a set of capabilities and focuses on solving a specific problem. If developers contribute more code to a service over time, and the service becomes complex, it can be broken out into smaller services.

#### **Agile**

Microservices foster an organization of small, independent teams that take ownership of their services. Teams act within a small and well-understood context, and they are empowered to work more independently and more quickly. This model shortens development cycle times. You can benefit significantly from the aggregate throughput of the organization.

#### **Flexible scaling**

With microservices, each service can be independently scaled to meet demand for the application feature that it supports. Teams can thus right-size infrastructure needs, accurately measure the cost of a feature, and maintain availability if a service experiences a spike in demand.

#### **Easy deployment**

Microservices enable continuous integration and continuous delivery (CI/CD), which can make it easier to try out new ideas or roll back if something doesn’t work. The low cost of failure facilitates experimentation, makes it easier to update code, and accelerates time-to-market for new features.

#### **Technological freedom**

Microservices architectures don’t follow a one-size-fits-all approach. Teams have the freedom to choose the best tool to solve their specific problems. As a consequence, teams that build microservices can choose the best tool for each job.

#### **Reusable code**

By dividing software into small, well-defined modules, teams can use functions for multiple purposes. A service that’s written for a certain function can also be used as a building block for another feature. This structure means that an application can bootstrap off itself because developers can create new capabilities without writing code from scratch.

#### **Resilient**

Service independence increases an application’s resistance to failure. In a monolithic architecture, the entire application can fail if a single component fails. With microservices, applications handle total service failure by degrading functionality but not crashing the entire application.

## **AWS services and microservices**

You can use the following AWS services in microservices architectures.

### **Compute**

- **Amazon Elastic Compute Cloud (Amazon EC2):** Can run many different kinds of resources, including your application computing
    
- **Amazon Elastic Container Service (Amazon ECS):** Is a highly scalable, high-performance container management service that supports Docker containers; runs applications on a managed cluster of EC2 instances
    
- **AWS Lambda:** Is a serverless computing service that you can use to run code without managing servers; works well for microservices components
    

### Storage and Databases

- **Amazon EC2:** Can run many different kinds of resources, including your application database
    
- **Amazon Relational Database Service (Amazon RDS):** Offers managed database services for popular relational databases, such as MySQL, PostgreSQL, and Oracle
    
- **Amazon DynamoDB**: Is a fully managed NoSQL database service that provides scalability and low-latency access for large-scale applications
    

### **Networking**

- **Application Load Balancer**: Load-balances HTTP and HTTPS traffic at the application layer (level 7); provides advanced request routing that’s targeted at the delivery of modern application architectures (including microservices and containers)
    
- **Amazon API Gateway**: Can process hundreds of thousands of concurrent API calls; handles traffic management, authorization and access control, monitoring, and API version management
    
- **Amazon Route 53**: Provides internal Domain Name System (DNS) names for APIs
    

### **Messaging**

- **Amazon SNS**: Is a fully managed publish/subscribe (pub/sub) messaging service that you can use to decouple and scale microservices, distributed systems, and serverless applications
    
- **Amazon SQS**: Is a fully managed message-queuing service that you can use to decouple and scale microservices, distributed systems, and serverless applications
    

### **Logging and monitoring**

- **Amazon CloudWatch**: Collects and tracks metrics, collects and monitors log files, sets alarms, and can automatically react to changes across your running services and AWS resources
    
- **AWS X-Ray**: Provides an end-to-end view of requests as they travel through your application through a map of your application’s underlying components; can also provide a centralized view of logs so you can monitor and troubleshoot complex interactions as microservices work together to handle a request.

---
# Internet and DNS concepts

All computers on the internet—from your smart phone or laptop to the servers that serve content for massive retail websites—find and communicate with one another by using numbers. These numbers are known as IP addresses. When you open a web browser and go to a website, you don't need to remember and enter a long number. Instead, you can enter a domain name, such as [example.com](http://example.com), and still end up in the right place.

The Domain Name System (DNS) translates human-readable domain names (for example, [www.amazon.com](http://www.amazon.com)) into the machine-readable, numeric IP addresses (for example, 192.0.2.44) that computers use to connect to each other.

The internet’s DNS system works much like a phone book by managing the mapping between names and numbers. DNS servers translate requests for domain names into IP addresses. They control which server an end user will reach when the user enters a domain name into their web browser. These requests are called _queries_.

A DNS service, such as Amazon Route 53, is a globally distributed service for translating domain names (such as [www.example.com](http://www.example.com)) into IP addresses (such as 192.0.2.1). For more information, see [Amazon Route 53](https://aws.amazon.com/route53/).

The following diagram gives an overview of how recursive and authoritative DNS services work together to route an end user to a website or application. This process is usually done in milliseconds!

![](https://d3c33hcgiwev3.cloudfront.net/imageAssetProxy.v1/l0JlCBdPRDeeUX7GgwZ09g_4ea681a2405443f5adceb711ecf9b3f1_DNS1.png?expiry=1773771421955&hmac=VwibSXyqIZ-Rdm7Z2wFqd1s1HOoPbBRMyKmbhdpn1pM)

1. A user opens a web browser, enters [www.example.com](http://www.example.com) in the address bar, and presses Enter.
    
2. The request for [www.example.com](http://www.example.com) is routed to a DNS resolver, which is typically managed by the user's internet service provider (ISP). Examples of ISPs include cable internet providers, DSL broadband providers, or corporate networks.
    
3. The DNS resolver for the ISP forwards the request for [www.example.com](http://www.example.com) to a DNS root name server.
    
4. The DNS resolver for the ISP forwards the request for [www.example.com](http://www.example.com) again, this time to one of the top-level domain (TLD) name servers for .com domains. The name server for .com domains responds to the request with the names of the four Amazon Route 53 name servers that are associated with the [example.com](http://example.com) domain.
    
5. The DNS resolver for the ISP chooses an Amazon Route 53 name server and forwards the request for [www.example.com](http://www.example.com) to that name server.
    
6. The Amazon Route 53 name server looks in the [example.com](http://example.com) hosted zone for the [www.example.com](http://www.example.com) record and gets the associated value (for example, the IP address for a web server, such as 192.0.2.44). The Amazon Route 53 name server then returns the IP address to the DNS resolver.
    
7. The DNS resolver for the ISP finally has the IP address that the user’s web browser needs. The resolver returns that value to the web browser. The DNS resolver also caches (stores) the IP address for [example.com](http://example.com) for an amount of time that you specify so that it can respond more quickly the next time someone browses to example.com.
    
8. The web browser sends a request for [www.example.com](http://www.example.com) to the IP address that it got from the DNS resolver. The requested webpage content can be reached through this IP address. For example, the content could be on a web server that runs on an Amazon Elastic Compute Cloud (Amazon EC2) instance or an Amazon Simple Storage Service (Amazon S3) bucket that's configured as a website endpoint.
    
9. The web server (or other resource at 192.0.2.44) returns the webpage content for www.example.com to the web browser, and the web browser displays the page.

---
## DNS caching

Consider what happens when your computer makes a call to the Domain Name System (DNS). The first request for a domain goes to DNS, and DNS returns the IP address or data that’s associated with the record. However, if you make a second request on the same domain, it will check something called the _DNS cache_.

A _cache_ is a temporary storage location that stores frequently accessed data or information closer to the point of use. If you need to find information from a database or service somewhere, you can first check to see if the data you need is in the cache instead of traveling the entire way back to the source.

The cache speeds things up because you can access that data quickly without going all the way back to the original source each time you need something.

However, data in caches can become _stale_, which means that the source has changed, but the copy in the cache still has the old value. This situation is where a concept called _time to live_ (TTL) comes in. When you use a cache, you typically give each piece of data a time to live, or a configurable amount of time that the data’s valid in the cache before it’s deleted.Caches are used in many places in IT, and DNS is one of those places.

Think about this scenario: say that you go to [amazon.com](http://amazon.com) in your browser, and you accidentally close the window. You open another window and enter [amazon.com](http://amazon.com) in the browser again. When you attempt to access the website again, does the browser need to send a new request to the DNS server?

Most of the time, operating systems store things like IP addresses and other DNS records in a local cache, which results in the faster retrieval of future requests. This cache, known as the DNS cache, reduces the need for browsers to make new requests for redundant data. The DNS cache essentially eliminates a network call that would otherwise be made to DNS, which helps the page load faster.

In general, caching is used to reduce latency when data is retrieved. You will see caches used with databases and other data storage systems as you begin your work in IT.

A cache is one example of how the components that you are learning become more complex up as you take a closer look at them and see their details. For now, don’t worry too much about completely grasping these details. This course is focused on getting you to a place where you can begin to work hands-on and expand your knowledge of the details for each component you learn about. As an entry-level IT employee, it’s more important for you to understand the concepts and use cases; you will build your knowledge of the details as you work with these systems.

## TCP/IP

_Transmission Control Protocol/Internet Protocol (TCP/IP)_ is a set of communication protocols that internet-connected devices use to communicate with each other.

As covered earlier in the course, data that’s sent between two networked devices is broken down into small units called _packets_. Packets contain data and information about where they came from and where they need to go. These packets travel separately, and can take different paths to reach their destination. TCP/IP requires that packets contain information so that the message can be put back together in order. After all the packets arrive at the destination, they are put back together to form the complete message.

When requests are made between computers, this process happens extremely fast under the hood. If you explore this topic further, you’ll see that TCP/IP has a whole process and a world of concepts. It’s another example of how you can define something from a high level, but if you take a closer look, it can have complex details that make it work. Again, you should focus on gaining concept-level understanding at this point.

## HTTP and HTTPS

Both _Hypertext Transfer Protocol (HTTP)_ and _Hypertext Transfer Protocol Secure (HTTPS)_ are topics that include a lot of information that this course hasn’t covered. The difference between the two involves security. When you see _HTTPS_ in the web address, it means that the connection between your browser and the website is encrypted, which means that it’s more difficult for someone to gain unauthorized access to your data. In contrast, HTTP doesn't have that additional layer of security.

Under the hood, many things happen that make it possible to have a secure HTTPS connection.

HTTPS works by using an extra layer of security called _Secure Sockets Layer/Transport Layer Security_ (_SSL/TLS)_. This layer encrypts the data that’s exchanged between your browser and the website's server, which makes it more difficult for anyone to intercept and understand that data. It's similar to putting your message in a secret code that only the intended recipient can decipher.

The following list describes a simplified breakdown of how HTTPS works:

1. When you connect to a website with HTTPS, your browser requests a secure connection.
    
2. The website's server responds by sending its SSL/TLS certificate, which contains a public key.
    
3. Your browser checks if the certificate is valid and trustworthy, and that the website is what it claims to be.
    
4. If the certificate is valid, your browser generates a random encryption key and encrypts it by using the server's public key. Only the server can decrypt this by using its private key.
    
5. At this point, your browser and the server share a secret encryption key, which is known as a _session key_. All the data that’s exchanged between your browser and the server is encrypted by using this session key.
    
6. Encrypted data is sent back and forth securely, which protects your information from being intercepted or tampered with. Encrypted data is not human readable, and only someone with the session key can decrypt the data to read it.
    
7. The browser receives the encrypted data and uses the session key to decrypt it, so that the website's content can be rendered and be made human readable.
    

Now, you take a closer look at HTTP in general. For the following section, remember that these concepts apply to both HTTP and HTTPS.Before you learn more detailed information about HTTP, it’s helpful to know some common terms that people use when they discuss HTTP.

For example, _HTTP methods_ is one term that you’ll hear_._ HTTP methods are the defined ways that your browser can talk to a web server. That is, you have a set of actions that you can take, and these actions are defined through these HTTP methods._Methods_ refer to the actions that can be performed on a resource. They indicate what the browser or client wants to do with a particular web page or resource.

A _resource_ refers to information that can be accessed through a _Uniform Resource Locator (URL)_. A resource in this context can be a webpage, an image, a document, or any other digital content that can be requested or manipulated through HTTP.

The most common HTTP methods are GET and POST. When you choose a link or enter a web address, your browser uses the GET method to ask the website for a specific page or resource. It's similar to saying, "Hi, I want to see this resource!" The POST method is used when you submit a form on a website, such as when you fill out a registration form. POST sends the information that you entered in the form to the website's server. Thus, GET is for retrieving resources, and POST is for sending resources.

The following table lists HTTP methods and their use cases:

|HTTP Method|Use Case|
|---|---|
|GET|Retrieve information or resources|
|POST|Send data to the server for processing|
|PUT|Update or replace an existing resource|
|DELETE|Remove or delete a resource|
|PATCH|Partially modify or update a resource|
|HEAD|Retrieve only the headers of a resource|
|OPTIONS|Check the available methods for a resource|

_Headers_ is another HTTP-related vocabulary word that you should know.Headers are additional pieces of information that accompany an HTTP request or response. They provide details about the request or response, such as the type of content that’s being sent, the length of the content, the encoding, caching instructions, authentication credentials, and more. Headers make it possible for browsers and servers to understand and process requests and responses properly.

You will hear about headers more as you use HTTP and work with web solutions. However, for now, you only need to understand that headers define certain aspects of your request, and that systems use them to interpret how to handle requests or pass data.

## Ports

When a connection is established between two hosts, the connection uses a _port_ on both network devices. Ports are usually identified with a number that’s been assigned to it. The port number uniquely identifies a connection endpoint with a specific service. For example, in the Internet Protocol (IP), each IP address can handle 65,535 ports, but not all of them are used.

Web connections have a list of commonly used ports. By default, HTTP uses port 80, and HTTPS uses port 443. Most (not to say all) browsers can use the default ports by observing the protocol that’s being used.

Port numbers are defined with a colon (:). For example, if you enter https://amazon.com:443 in your browser, you’re indicating that you want to access that endpoint by using HTTPS. If you test this process and access the previous URL in your browser, you will notice that the browser removes the :443 from the request because HTTPS is the default port for that protocol. However, if you configure your own web servers, you can use a custom port number to differentiate one website from another.

Say that you point your browser to https://amazon.com:444. If you test whether you can access this URL, you will see an error called ERR_CONNECTION_REFUSED. This message means that the server is not listening to the HTTPS protocol in the port 444 (which is what you should expect!).Because of this, it’s good to become familiar with the following phrase: “server listening on a port.”

Both 8080 or 8000 are common port numbers for development environments.

## High and low port numbers

Most operating system kernels protect the usage of low ports and restrict them to power users. This practice provides an extra layer of protection on the server side because only authorized OS users should be allowed to use ports that are default ports for services. Well-known ports (also called _system ports_) are ports in the range of 0-1023. The following list of ports includes several well-known examples of port numbers and their protocols:

- 21: File Transfer Protocol (FTP)
    
- 22: Secure Shell (SSH); used for remote connections through the Linux command line
    
- 53: Domain Name System (DNS)
    
- 80: Hypertext Transfer Protocol (HTTP)
    
- 443: Hypertext Transfer Protocol (HTTPS)
    

Most experienced cloud consultants and technologists know some low ports that map to services, and they have memorized this information by working with networks in practice. You will develop this knowledge after you start working with networks, and the information will become automatic to you as you gain more experience.

## Firewalls

A _firewall_ is a network security component that can filter incoming and outgoing requests. It can be a hardware appliance, software, or a cloud service.

It’s important to understand the concept of ports because firewalls use ports when they make a decision to allow or block a request. As a network administrator, you should be able to determine which ports you want to open or close, given a service or an endpoint. For example, when you configure a web server in the AWS Cloud, you should perform additional configuration to open port 80.

---
## **What is cloud computing?**

Cloud computing is the on-demand delivery of compute power, database, storage, applications, and other IT resources from a cloud services provider, through the internet, with pay-as-you-go pricing. Whether you are running applications that share photos to millions of mobile users or you’re supporting the critical operations of your business, a cloud services provider can offer rapid access to flexible and low-cost IT resources.

With cloud computing, you don’t need to make large, upfront investments in hardware and spend a lot of time managing that hardware. Instead, you can provision the right type and size of computing resources you need to power your newest idea or operate your IT department. You can access as many resources as you need, almost instantly, and only pay for what you use.

Cloud computing provides a way to access servers, storage, databases and a broad set of application services over the internet. A cloud services platform, such as Amazon Web Services (AWS), owns and maintains the network-connected hardware required for these application services. You provision and use what you need through a web application.

For more general information about AWS, see [Overview of Amazon Web Services.](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/introduction.html)

## **History of AWS**

In 2006, AWS began offering IT infrastructure services to businesses as web services—these services are now commonly known as _cloud computing_. One of the key benefits of cloud computing is the opportunity to replace upfront capital infrastructure expenses with low variable costs that scale with your business. With the cloud, businesses don’t need to plan for and procure servers and other IT infrastructure weeks or months in advance. Instead, they can instantly spin up hundreds or thousands of servers in minutes, and deliver results faster.

Today, AWS provides a highly reliable, scalable, low-cost infrastructure platform in the cloud that powers hundreds of thousands of businesses in 190 countries around the world.

## **Six advantages of cloud computing**

Cloud computing offers the following advantages:

- **Trade fixed expense for variable expense:** With cloud computing, you don’t need to invest heavily in data centers and servers before you know how you’ll use them. Instead, you can pay only when you consume computing resources, and pay only for how much you consume.
    
- **Benefit from massive economies of scale:** By using cloud computing, you can achieve a lower variable cost than you can get on your own. Because usage from hundreds of thousands of customers is aggregated in the cloud, providers such as AWS can achieve higher economies of scale, which translates into lower pay as-you-go prices.
    
- **Stop guessing capacity:** You can eliminate guessing on your infrastructure capacity needs. When you make a capacity decision before you deploy an application, you can end up with either expensive idle resources or dealing with limited capacity. With cloud computing, you can access as much or as little capacity as you need, and scale up and down as required with only a few minutes’ notice.
    
- **Increase speed and agility:** In a cloud computing environment, new IT resources are a click away, which means that you reduce the time you can make those resources available to developers from weeks to minutes. This can result in a dramatic increase in agility for the organization, because the cost and time it takes to experiment and develop is significantly lower.
    
- **Stop spending money running and maintaining data centers:** With the cloud, you can focus on projects that differentiate your business—not on infrastructure. By using cloud computing, you can focus on your own customers, instead of focusing on the heavy lifting of racking, stacking, and powering servers.
    
- **Go global in minutes:** With cloud computing, you can deploy your application in multiple regions around the world with a few clicks. This means you can provide lower latency and a better experience for your customers at minimal cost.
    

## **Types of cloud computing**

Cloud computing provides developers and IT departments with the ability to focus on what matters most and avoid undifferentiated work, such as procurement, maintenance, and capacity planning. As cloud computing has grown in popularity, several different models and deployment strategies have emerged to help meet the specific needs of different users. Each type of cloud service and deployment method provides you with different levels of control, flexibility, and management. Understanding the differences between infrastructure as a service (IaaS), platform as a service (PaaS), and software as a service (SaaS)—in addition to the deployment strategies you can use—can help you decide what set of services is right for your needs.

## Cloud computing models

### Infrastructure as a service (IaaS)

IaaS contains the basic building blocks for cloud IT, and typically provides access to networking features, computers (either virtual or on dedicated hardware), and data storage space. IaaS provides you with the highest level of flexibility and management control over your IT resources. It’s also the most similar model to existing IT resources that many IT departments and developers are familiar with today.

### **Platform as a service (PaaS)**

PaaS reduces the need for your organization to manage the underlying infrastructure (usually hardware and operating systems). With PaaS, you can focus on the deployment and management of your applications. PaaS can help you be more efficient because you don’t need to worry about resource procurement, capacity planning, software maintenance, patching, or any of the other undifferentiated heavy lifting involved in running your application.

### **Software as a service (SaaS)**

SaaS provides you with a completed product that is run and managed by the service provider. In most cases, people who refer to SaaS are referring to end-user applications. With a SaaS offering, you don’t need to think about how the service is maintained or how the underlying infrastructure is managed. Instead, you need to think about only how you will use that particular piece of software. A common example of a SaaS application is a web-based email client. You can use a web-based email client to send and receive email without managing feature additions to the email product, or maintaining the servers and operating systems that the email program runs on.

## **Cloud computing deployment models**

### **Cloud**

A cloud-based application is fully deployed in the cloud and all parts of the application run in the cloud. Applications in the cloud have either been created in the cloud or have been migrated from an existing infrastructure to take advantage of the benefits of cloud computing. Cloud-based applications can be built on low-level infrastructure pieces, or they can use higher-level services that provide abstraction from the management, architecting, and scaling requirements of core infrastructure.

### **Hybrid**

A hybrid deployment is a way to connect infrastructure and applications between cloud-based resources and existing resources that are not located in the cloud. The most common method of hybrid deployment is between the cloud and existing on-premises infrastructure. This type of hybrid deployment means that the organization can extend and grow their infrastructure into the cloud while also connecting cloud resources to their internal system.

### **On-premises**

The deployment of resources on premises—using virtualization and resource management tools—is sometimes called the _private cloud_. On-premises deployment doesn’t provide many of the benefits of cloud computing, but it’s sometimes used for its ability to provide dedicated resources. In most cases, this deployment model is the same as using legacy IT infrastructure while also using application management and virtualization technologies to try and increase resource utilization.

## **Global infrastructure**

The AWS Cloud infrastructure is built around AWS Regions and Availability Zones. An _AWS Region_ is a physical location in the world that includes multiple Availability Zones. _Availability Zones_ consist of one or more discrete data centers. Each data center is housed in separate facilities with redundant power, networking, and connectivity. You can use different Availability Zones to operate production applications and databases that are more highly available, fault tolerant, and scalable than would be possible from a single data center.

---
