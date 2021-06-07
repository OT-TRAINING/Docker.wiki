# Lab_09.1 | Dockerfile | CMD vs ENTRYPOINT

When creating a Dockerfile with CMD instruction specifies the default program that will execute once the container runs. A quick point to CMD commands will only be utilized when command-line arguments are missing.

We’ll look at a Dockerfile named Opstree with CMD instructions and analyze its behavior:


![](https://github.com/00rahulguptadevops/Test-Lab/blob/master/image/cmdfile.png)


The CMD instruction in the file above echo the message Hello, Opstree when the container is started without a CLI argument.

Now building above dockerfile and run 

                                               `docker build -t <tag:version .>`

![](https://github.com/00rahulguptadevops/Test-Lab/blob/master/image/cmdbuild.png)

Run custom build image 

                                                `docker run --rm <imagename>`

![](https://github.com/00rahulguptadevops/Test-Lab/blob/master/image/cmdrun.png)


Since this excludes a Command Line argument, the container runs the default CMD instruction and displays Hello, Opstree as output.


If we add an argument with the run command, it overrides the default instruction, example: 

                                              `docker run --rm <imagename> date`


As a CMD default command gets overridden, the above command will run the container and display the date, thereby ignoring the echo instruction in the Dockerfile with the following output

![](https://github.com/00rahulguptadevops/Test-Lab/blob/master/image/cmdruncmd.png)


which is the date of the container.

# Docker Entrypoint

An ENTRYPOINT command, unlike CMD, does not ignore additional parameters that you specify in your Docker run command.

## Creating a Dockerfile with entrypoint command 

![](https://github.com/00rahulguptadevops/Test-Lab/blob/master/image/entryfile.png)

The next step is to build a Docker image. Use the command:

                                      `docker build -t <name:tag> .`

![](https://github.com/00rahulguptadevops/Test-Lab/blob/master/image/entrybuild.png)


When building this image, the daemon looks for the ENTRYPOINT instruction and specifies it as a default program that will run with or without a command-line input.

When running a Docker container using the custom image without command line arguments, the default ENTRYPOINT instructions are executed, echoing Hello, Opstree.


![](https://github.com/00rahulguptadevops/Test-Lab/blob/master/image/enrtyrun.png)


In case additional command-line arguments are introduced through the CLI, the ENTRYPOINT is not ignored. Instead, the command line parameters are appended as arguments for the ENTRYPOINT command, example:



                                     `docker run --rm <imagename> date`


will execute the ENTRYPOINT, echoing Hello, Opstree then displaying the date to return the following output:


![](https://github.com/00rahulguptadevops/Test-Lab/blob/master/image/entryruncmd.png)


## Using CMD & ENTRYPOINT instructions together

While there are fundamental differences in their operations, CMD and ENTRYPOINT instructions are not mutually exclusive. Several scenarios may call for the use of their combined instructions in a Dockerfile.

A very popular use case for blending them is to automate container startup tasks. In such a case, the ENTRYPOINT instruction can be used to define the executable while using CMD to define parameters.

Let’s walk through this with the custom Dockerfile with its specifications as:


![](https://github.com/00rahulguptadevops/Test-Lab/blob/master/image/bothfile.png)

The image is then built with the  command:


                                    `docker build -t <name:tag> .`


![](https://github.com/00rahulguptadevops/Test-Lab/blob/master/image/entrybuild.png)


If we run the container without CLI parameters, it will echo the message Hello, Opstree.

![](https://github.com/00rahulguptadevops/Test-Lab/blob/master/image/enrtyrun.png)

Appending the command with a parameter, such as your name, will override the CMD instruction, and execute only the ENTRYPOINT instruction using the CLI parameters as arguments. For example, the command:


                                        `docker run --rm <image name> name`

![](https://github.com/00rahulguptadevops/Test-Lab/blob/master/image/bothruncmd.png)


This is because the ENTRYPOINT instructions cannot be ignored, while with CMD, the command line arguments override the instruction



