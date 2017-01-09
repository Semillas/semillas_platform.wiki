## 1. Docker Running!!
![Start docker-compose](https://s3-eu-west-1.amazonaws.com/semilladocs/Selection_008.png)

## 2. Retrieve all containers running in your computer
In another terminal use command: 
`$ docker ps`

And get the id of the Django container
![Containers list](https://s3-eu-west-1.amazonaws.com/semilladocs/Selection_010.png)

## Attach to the container
`$ docker attach 9339824e2154`

Now that terminal is attached to the docker container running django. If you perfor a request you will see the request log in that terminal. 

## Set the debug breakpoint
Using this line: 

`import ipdb;ipdb.set_trace()`

![set breakpoint](https://s3-eu-west-1.amazonaws.com/semilladocs/Selection_012.png)

## Make the request running through that code

And it will stop in the breakpoint: 

![Stopping in breakpoint](https://s3-eu-west-1.amazonaws.com/semilladocs/Selection_014.png)

Navigate through the code is pretty easy.
 
### Main commands: 

h: help

n: next

s: step-in

u: step-up

c: continue

l: list context

### Example:

![ipdb help](https://s3-eu-west-1.amazonaws.com/semilladocs/Selection_015.png)

