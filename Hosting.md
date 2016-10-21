Sweet Outdoors is hosted through Amazon Web Services. EC2 and Route 53 are the two Amazon Web Services on which our website relies. These Two tools provided us with a Domain Name System and instances of an Ubuntu machine to be a server that could run and render our web application code.

# Explanation of the Services
## Amazon Elastic Cloud Compute a.k.a. EC2
EC2 is a web service with the primary goal of making cloud computing easier to manage. While this website is fairly narrow in scope and is not expected to have a taxing load of visitors, EC2 provides easy to use, and highly customization, ways to automatically scale and distribute the amount of computing resources used depending on traffic load to the website. The service is not free, but the price scales very nicely for larger application (the price per unit of requests decreases after a certain threshold). The best part about this tool is that it monitors your traffic and responds according to the rules you set. From my experience the service is very easy to use. New instances of servers can be created within 5 minutes. Your instances are controllable via the command line or a very nice and intuitive web GUI.

## Route 53

# How We Did it
1. Setting Up Route 53 as your DNS
2. Creating An Ubuntu EC2 Instance
3. Creating and Assigning an Elastic IP