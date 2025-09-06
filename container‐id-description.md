It could happen that during a recreate you may see a container named _"container-xxxxxxxxxxxx"_ with xxxxxxxxxxxx being a timestamp.

Having a _"container-xxxxxxxxxxxx"_ is not an issue by itself but it means the recreate has failed and this container is kept for a possible rollback.

Let's see how the recreate works. When you initiate a recreate we have the following workflow being started :

<img width="1021" height="297" alt="image" src="https://github.com/user-attachments/assets/c6ae356e-2838-41b1-8b0c-455f09c9d11c" />

As you see, having a _"container-xxxxxxxxxxxx"_ means that the recreate operation has failed. There is multiple possible reasons for this to happen : 
- The image is not working
- the port is already allocated when you the new container is being created
- volume is missing
- wrong env values
- many more...

We recommend to properly manage the container recreation by checking after the operation that the new container is in a "running" state.