# Lab_07 | Docker Stats

## What is docker stats

The docker stats command returns a live data stream for running containers. To limit data to one or more specific containers, specify a list of container names or ids separated by a space. You can specify a stopped container but stopped containers do not return any data.

The command docker stats allows to display statistics on a container.

## Docker stats run

Now, we are going to create the container mysql, which allows to store a data. So we do a docker run to create the container which we name mysql-server, which we run in the background and to which we map port 3306, so on which turns mysql in the container, to host port 3306

                   `docker run -it --name <container name> -p <host:container port> -d >image name>`


![](https://github.com/00rahulguptadevops/Test-Lab/blob/0aa9ec3c2159ac83a208344fd932ed0d24c42a51/image/run_mysql.png)


The default format is as follows:

           `"table {{.ID}}\t{{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.MemPerc}}\t{{.NetIO}}\t{{.BlockIO}}\t{{.PIDs}}"`


Now we are going to do check mysql-server stats. We display the statistics of the container mysql-server to find out a little what it 
displays.

                                      `docker stats <container name>`


![](https://github.com/00rahulguptadevops/Test-Lab/blob/2bad23bcdb7ea2ac2bd6f4b1d36a8fec77f5dcd7/image/stats.png)



So in fact docker stats display an array of lines, and on each line there is a container. So there, we specified a single container, mysql, so there is a single line.

* The first two columns actually correspond to the identifier and the name of the container.
* CPU%: it is the percentage of CPU resources used.
* MEM USAGE: it is the amount of RAM used.
* MEM LIMIT: it is the consumption limit of the RAM.
* MEM%: it is the percentage of RAM that the container is allowed to use.
* NET I/O: it is the total incoming and outgoing bandwidth of the container.
* PIDS: the number of processes or threads the container has created


These statistics are updated in real time. Since it has no activity on the web server, the values do not change.

## Running docker stats with customized format on all (Running and Stopped) containers.

          `docker stats --all --format "table {{.Container}}\t{{.CPUPerc}}\t{{.MemUsage}}" <container id 1, container id 2>`


![](https://github.com/00rahulguptadevops/Test-Lab/blob/d8709be5c2214f70cd5abc715e6f2f4b15a22032/image/multi.png)


## Formatting

The formatting option (--format) pretty prints container output using a Go template.

Valid placeholders for the Go template are listed below:


![](https://github.com/00rahulguptadevops/Test-Lab/blob/039c6d2e963ba069efb5b93981aa4b9aaa2030b1/image/dockerstats.png)

When using the --format option, the stats command either outputs the data exactly as the template declares or, when using the table directive, includes column headers as well.

The following example uses a template without headers and outputs the Container and CPUPerc entries separated by a colon (:) for all images:

                                      `docker stats --format "{{.Container}}: {{.CPUPerc}}"`


![](https://github.com/00rahulguptadevops/Test-Lab/blob/10d58972bca942644d720e54ef2b815cb9c8413c/image/format1.png)

To list all containers statistics with their name, CPU percentage and memory usage in a table format you can use:

                                 `docker stats --format "table {{.Container}}\t{{.CPUPerc}}\t{{.MemUsage}}"`



![](https://github.com/00rahulguptadevops/Test-Lab/blob/b1db4bdb9312213f2e8761396142a259e2f3288f/image/format2.png)


The default format is as follows:



                 `"table {{.ID}}\t{{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.MemPerc}}\t{{.NetIO}}\t{{.BlockIO}}\t{{.PIDs}}"`