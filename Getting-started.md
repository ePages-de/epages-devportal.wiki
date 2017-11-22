Before you can write your blogpost and get started, you need to follow these steps: 

**Only once:**

1. Fork the epages-devblog repository.
2. Clone the repository.
```
$ git clone git@github.com:ePages-de/epages-devblog.git
```
3. Install Docker for [Mac](https://www.docker.com/docker-mac) or for [Windows](https://www.docker.com/docker-windows).

**Everytime you write a blog post:**  

1. Enter the folder
```
$ cd epages-devblog
```
2. Run the folder with `$ docker-compose up`.  
--> Using this virtual machine, you do not have to install Ruby, Jekyll or anything else yourself.

3. Go to `http://localhost:4000/` to preview your blogpost. To speed everything up, only the blog post of the previous and the current month as well as the index page were built. 