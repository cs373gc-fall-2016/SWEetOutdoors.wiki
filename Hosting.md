Sweet Outdoors is hosted through Amazon Web Services. EC2 and Route 53 are the two Amazon Web Services on which our website relies. These Two tools provided us with a Domain Name System and instances of an Ubuntu machine to be a server that could run and render our web application code.

# Explanation of the Services
## Amazon Elastic Cloud Compute a.k.a. EC2
EC2 is a web service with the primary goal of making cloud computing easier to manage. While this website is fairly narrow in scope and is not expected to have a taxing load of visitors, EC2 provides easy to use, and highly customization, ways to automatically scale and distribute the amount of computing resources used depending on traffic load to the website. The service is not free, but the price scales very nicely for larger application (the price per unit of requests decreases after a certain threshold). The best part about this tool is that it monitors your traffic and responds according to the rules you set. From my experience the service is very easy to use. New instances of servers can be created within 5 minutes. Your instances are controllable via the command line or a very nice and intuitive web GUI.

## Amazon Route 53
Route 53 is Amazon's solution to a Domain Name System for web applications. A Domain Name System translates URL strings into IP addresses. Route 53 was an excellent choice of DNS for our web app because R53 is well designed to be able to connect user requests to several different points of an Amazon Web Service structure. In an earlier version of our project we used another Amazon service, S3, to render HTML pages with CSS in a traditional manner - without Python and Flask. Once we decided to integrate Python and Flask into our project we needed to move to using Amazon's EC2 cloud computing service. Route 53 was designed so well that only two drop down boxes need to be changed to make the transition from S3 to EC2. There are many other abilities that support options like Geo DNS and Latency Based Routing.

#Amazon Web Service Identity and Access Manaement or IAM
IAM essentially allows an account owner to create users with a certain set of permissions. This is useful for shared access among team members, but it is great for allowing secure access to resources for EC2 using applications. Also, its free.

# How We Did it
1. Setting Up Route 53 as your DNS
  * After buying our domain name from the Namecheap registrar, we had to create a Hosted Zone through Route 53. Route 53 generated a set of Name Servers that we provided to Namecheap so that all incoming url requests for sweetoutdoors.me would go to Amazon.
  * Now no matter what Amazon Web Service you choose to use, Route 53 has a simple interface to choose what "endpoint" you want to connect two. Two different server instances via EC2 would be two different endpoints.
  * Updating the DNS across the internet can take up to 48 hours.

2. Creating An Ubuntu EC2 Instance

3. Creating and Assigning an Elastic IP