# Lab_10 | Multi-Stage Builds

Multi-stage builds are a method of organizing a Dockerfile to minimize the size of the final container, improve run time performance, allow for better organization of Docker commands and files, and provide a standardized method of running build actions. A multi-stage build is done by creating different sections of a Dockerfile , each referencing a different base image. This allows a multi-stage build to fulfill a function previously filled by using multiple docker files, copying files between containers, or running different pipelines.


## Creating a Multistage Dockerfile

With multi-stage builds, you use multiple FROM statements in your Dockerfile. Each FROM instruction can use a different base, and each of them begins a new stage of the build. You can selectively copy artifacts from one stage to another, leaving behind everything you don’t want in the final image. To show how this works, let’s adapt the Dockerfile from the previous section to use multi-stage builds.


We can have the same tiny image without much complexity as in builder pattern.

Here i am using this https://github.com/opstree/spring3hibernate.git repository as a example.

Inside spring3hibernate you'll find the following dockerfile

![](https://github.com/00rahulguptadevops/Test-Lab/blob/master/image/multidockerfilev1.png)

You only need the single Dockerfile. You don’t need a separate build script, either. Just run docker build.


                                      `docker build -t <tage name> .`

![](https://github.com/00rahulguptadevops/Test-Lab/blob/master/image/multibuild.png)

The end result is the same tiny production image as before, with a significant reduction in complexity. You don’t need to create any intermediate images and you don’t need to extract any artifacts to your local system at all.

FROM instruction starts a new build stage with the tomcat:7-jre-alpine image as its base. The COPY --from=builder line copies just the built artifact from the previous stage into this new stage. The war file and any intermediate artifacts are left behind, and not saved in the final image.


