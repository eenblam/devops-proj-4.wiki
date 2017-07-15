## Requirements

Objective: Gain experience with provisioning and setup of Linux server and interact with the command line. Understand one way of setting up infrastructure for development, staging, or production. 

### System Requirements

- Install Virtual Box virtual machine (VM) on your personal machine / lab machine
- Install Ubuntu Server (command line only - no GUI) as a guest on the VM - https://www.ubuntu.com/download/server 
- Install and setup a web server - Apache or Nginx in Ubuntu Server VM - Google Search 
- Install and setup a database - Redis - https://redis.io in Ubuntu Server VM

### Configuration Requirements

- Create a web page on your Ubuntu VM Server that contains the following: Your Name, Email address, and a personal statement about some hobby or something you like to do - 1-3 sentences - include an image of the activity 
- Create Redis DB entries (key, value pairs - at least 3) of items related to the activity you describe (e.g., basketball `{key: value}` - `{"goat": "Michael Jordan", "Favorite_Team": "LA Lakers", "Best_Team": "Golden State Warriors"}`

### Application Requirements

- Connect from your host machine (i.e., your laptop) web browser to the IP address of your server to display the web page
- Create a simple application in your favorite programming language to get and display current key/value pairs in Redis DB (connection via IP and Redis port in your app). Your application should also add a new key value pair and modify an existing key value pair. 

### Demo Requirements:

- Create an up to 5 minute screencast from your laptop to confirm implementation of the requirements above
    - Optional tools
        - [LiceCap](https://www.cockos.com/licecap/)
        - [SnagIT](http://www.its.msstate.edu/software/downloads/)
        - [Camtasia](http://www.its.msstate.edu/software/downloads/)
- Record:
    - Login to Ubuntu VM (enter username and password)
    - Run command to show IP address
    - Open web browser on your host machine to page pointing to the IP Address of the web server (i.e., show your site running on the guest OS)
    - Show the source code for your Redis application
    - Run the source code via the command and show the output (Output key/value pairs, update, create new, output key/value pairs)
- Submit:
    - mp4 video file - or link to video on YouTube / other video hosting service
    - Source file of your application
    - 1-2 Paragraph statement of lessons learned - if any - If not explain previous experience with the above tools / techniques 

## Notes

You can use any sources you want (Google search, Stack Overflow, classmates). Cite any external sources. 
