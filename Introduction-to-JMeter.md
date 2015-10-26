##Overview 

JMeter is an open source Java application for performance testing. It supports many protocols, to name a few HTTP, HTTPS, SOAP, REST, JDBC database connection, LDAP, JMS, webservices. FTP, TCP and OS native processes. It also supports variable parametrization (meaning that we can execute one test plan for more than one user at the same time), assertions (conditions to consider if the test is a pass or not).


##Plan for this article 

In this article we will download JMeter, introduce it, make it work with a couple of examples, explain some of its features, and finally get it to load test a QBit example (simple rest server)

##Getting started with JMeter 

Assuming you have Java installed on your computer, first download the latest version of JMeter from here __http://jmeter.apache.org/download_jmeter.cgi__ currently it is version 2.13.

unzip it, move it to `opt`, then run it:

####Unzip JMeter, move it to 'opt', then run it
```bash
unzip ~/Downloads/apache-jmeter-2.13.zip 
sudo mv ~/Downloads/apache-jmeter  /opt/
cd /opt/apache-jmeter-2.13/bin/
sh ./jmeter.sh 
```
You should see JMeter launched:

![](http://2.bp.blogspot.com/-HQOpqDVGsxo/VZrQrl1z69I/AAAAAAAAAJ0/pzvY1e19j2k/s1600/Screen%2BShot%2B2015-07-06%2Bat%2B12.01.13%2BPM.png)


The best way to explain how it works is to go over a simple example. Lets use JMeter to test load the following blog website __rick-hightower.blogspot.com__:

- On the left pane right click test plan, choose Add then Threads (users), here you can choose how many users or threads you would like to use for test loading lets keep it as one for now.

![](http://1.bp.blogspot.com/-8sEfQC7Bgg4/VZsRaQSHiKI/AAAAAAAAAKQ/2V0TkuRVmt8/s1600/Screen%2BShot%2B2015-07-06%2Bat%2B4.36.25%2BPM.png)

- Add a request: __right click Thread group ---> Add ---> Sampler ---> HTTP Request__, add the web site name `rick-hightower.blogspot.com` to `Server Name or IP` and add `/` as the `Path`

![](http://2.bp.blogspot.com/-vsaLjOOZGbc/VZsS-wX0N9I/AAAAAAAAAKg/ELWFmhmmYZA/s1600/Screen%2BShot%2B2015-07-06%2Bat%2B4.44.18%2BPM.png)

There are many other samplers as mentioned before, above we are using HTTP, here is a snapshot of the other samplers offered by JMeter:

![](http://1.bp.blogspot.com/-drmuMhFmNYU/VZt5Hpjc_MI/AAAAAAAAAL8/67fOme0BSGk/s1600/Screen%2BShot%2B2015-07-07%2Bat%2B12.00.17%2BAM.png)

- Now we need to add a report or a listener with JMeter; __right click Thread Group ---> Add ---> Listener ---> View Results in Table__ 

![](http://3.bp.blogspot.com/-ZfBLw7SA-UA/VZsT88iNkNI/AAAAAAAAAKo/RnWKMkAP4Ig/s1600/Screen%2BShot%2B2015-07-06%2Bat%2B4.48.43%2BPM.png)

Now we have a simple load test that will test with one user or thread __rick-hightower.blogspot.com__ server with the following path `/`, and will print a report showing the results in a table. lets save it as `simple-test` and run it, we can do so with the prompts on top of the JMeter GUI. When we run it we get:

![](http://3.bp.blogspot.com/-n_YqpBRzWcw/VZsWGIW1-zI/AAAAAAAAAK0/s4MDUOzbxVA/s1600/Screen%2BShot%2B2015-07-06%2Bat%2B4.57.38%2BPM.png)

Here are the main keywords to read the report:

__Sample #__: in this case it was 1 meaning there was only one response

__Thread Name__: In this case `Thread Group 1-1` because we only have one script and one user in this example.

__Sample Time__: response time from the server was .726 seconds 

__Status__: was OK meaning no errors, and we got a response back from the server

__Bytes__: around .2MB of data.

__Latency__: is the time from the moment the request was sent to the moment the first byte was sent from the server, in this case it was 0.6s.

For this same example lets change `Loop Count` to 10 meaning make 10 requests then run JMeter:

![](http://3.bp.blogspot.com/-nySfzRakh5M/VZtXSvDk4AI/AAAAAAAAALA/nkuP8Tb7UZw/s1600/Screen%2BShot%2B2015-07-06%2Bat%2B9.36.03%2BPM.png)


Lets change the number of threads/users to 4, so now we have 4 users and the number of loops are 10, then run JMeter:

![](http://2.bp.blogspot.com/-oZvjuxz180Q/VZtYjqXKnSI/AAAAAAAAALI/LoVAVUbASqk/s1600/Screen%2BShot%2B2015-07-06%2Bat%2B9.41.18%2BPM.png)

So each user will do 10 requests, and you can see that by checking `thread name` column where the number following the names alternate between 1-1, 1-2, 1-3, and 1-4, where 1 represents the scripts which is the HTTP request from __http://rick-hightower.blogspot.com/__ and the second number represents the user number. So in this test we are making 40 requests, 10 requests with each user.

In the previous example we have loaded all 4 users at the same time, we can instead ramp-up the users over a period of time and we can use `Ramp-Up period (in seconds)` to set the time for loading users. 

JMeter also has graphical reports. for this example we will use graphical report, lets also use 5 users and ramp them up over a 30 seconds intervals and run the loop forever, meaning it will stop executing requests only when we shut down JMeter. here are the settings to do so:

![](http://2.bp.blogspot.com/-W1ukbFRs3Cs/VZtc6xOydzI/AAAAAAAAALU/SPKmgA4sxro/s1600/Screen%2BShot%2B2015-07-06%2Bat%2B9.59.56%2BPM.png)

To add the graphical report, __right click Thread Group --->Add ---> Listener ---> Graph Results__

Save and run JMeter. Notice it will start graphing some valuable data, let it run for a minute then shut down  JMeter:

![](http://1.bp.blogspot.com/-D5uNZZBA2wQ/VZtejJwkUqI/AAAAAAAAALg/_vNC2FaAZCs/s1600/Screen%2BShot%2B2015-07-06%2Bat%2B10.06.24%2BPM.png)

The above graphs are not a good example because it failed for alot of the requests i think because too many requests are executed very fast we need a timer to spread the requests, we will do it later when we test the QBit example because i don't want to play alot with the blog spot web site they might think i am doing some kind of an attack...

There are many other types of report types here is snapshot of JMeter's Listeners:

![](http://1.bp.blogspot.com/-YwFaygrMkpc/VZthao7hUSI/AAAAAAAAALs/4mvw-Yksx1k/s1600/Screen%2BShot%2B2015-07-06%2Bat%2B10.17.56%2BPM.png)


##Helpful information about JMeter 

In this section we will cover some important information about JMeter that hasn't been covered in the examples above.

If you are testing from behind a firewall/proxy server, you have to run `jmeter.bat` file from a command line with the following parameters:

-H [proxy server hostname or ip address]
-P [proxy server port]
-N [nonproxy hosts] (.apache.org|localhost)
-u [username for proxy authentication - if required]
-a [password for proxy authentication - if required]


For distributed testing, run JMeter in server mode on the remote node, and then control the server from the GUI. To start the server, run `jmeter-server.bat` on each server host.

you can also specify the optional firewall/proxy server information:

-H [proxy server hostname or ip address]
-P [proxy server port]

If you like to change some of the properties that JMeter uses or add new ones, you can make changes to the `user.properties` located in `~/apache-jmeter-2.13/bin` directory or create your own copy of the `jmeter.properties` and specify it in the command line.


Here is the __Execution order for JMeter__:


__Configuration elements__: They work with samplers in order to add or modify requests

__Pre-Processors__:  It is most often used to modify the settings of a Sample Request just before it runs, or to update variables that aren't extracted from response text. 

__Timers__: JMeter sends requests very fast one after the other, this could result in crashing the server you are testing. To solve this problem you can use timers to add a delay between requests.

__Sampler__: enables JMeter to send requests and wait for responses, some of the samplers JMeter offers:

- HTTP
- HTTPS
- SOAP
- REST
- JDBC 
-database connection
- LDAP
- JMS
- webservices
- FTP
- TCP
- OS native processes

__Post-Processors__: executes some action after a Sampler Request has been made. A Post-Processor is most often used to process the response data, often to extract values from it. See the scoping rules for more details on when Post-Processors are executed. 

__Assertions__: With assertions you can make sure that responses received from the server are being tested. For instance, if you add an assertion to a HTTP Request that checks for a text `</HTML>`. When JMeter checks for that text in the response, if the text is present then the test was successful, if not the test will be marked as a failed test.
 
__Listeners__: They provide information about the data gathered from all the tests JMeter performers, as we have seen before listeners can be in many forms such as graphical, tables, etc...


##Using JMeter to test load QBit's simple rest server

For test loading a QBit example, we will use a simple rest server, where when we ping it and get a `Hello World` response, you can get the code from here:

####Clone QBit's simple rest server
```bash
git clone https://github.com/fadihub/simple-rest-server.git
```

Here is the code listing:

####SimpleRestServer Listing

```java
package com.example;

import io.advantageous.boon.core.Sys;
import io.advantageous.qbit.annotation.RequestMapping;
import io.advantageous.qbit.server.EndpointServerBuilder;
import io.advantageous.qbit.server.ServiceEndpointServer;

import java.util.Collections;
import java.util.List;

/**
 * Created by fadi on 10/20/15.
 */

@SuppressWarnings("ALL")
public class SimpleRestServer {


    public static void main(String... args) throws Exception {


        final ServiceEndpointServer serviceEndpointServer = new EndpointServerBuilder().setPort(6060)
                .build().initServices(new MyService()).startServer();

        Sys.sleep(1_000_000_000);
    }

    public static class MyService {

        /*
        curl http://localhost:6060/services/myservice/ping -H "X_USER_ID: RICK"
         */
        @RequestMapping
        public List ping() {
            return Collections.singletonList("Hello World!");
        }

        @RequestMapping
        public List puke() {

            throw new IllegalStateException("Garbage");
        }


    }
}
```

####build.gradle Listing

```gradle
apply plugin: 'idea'
apply plugin: 'java'
apply plugin: 'jetty'
apply plugin: 'application'


sourceCompatibility = 1.8
version = '1.0'

repositories {
    mavenLocal()
    mavenCentral()
}



task runRestServer(type: JavaExec, dependsOn: 'classes') {
    main = "com.example.SimpleRestServer"
    classpath = sourceSets.main.runtimeClasspath
}


dependencies {



    compile group: 'io.advantageous.qbit', name: 'qbit-core', version: '0.9.0.RELEASE'
    compile group: 'io.advantageous.qbit', name: 'qbit-boon', version: '0.9.0.RELEASE'
    compile group: 'io.advantageous.qbit', name: 'qbit-vertx', version: '0.9.0.RELEASE'
    compile group: 'io.advantageous.qbit', name: 'qbit-web', version: '0.9.0.RELEASE'

    //logback dependencies
    compile 'ch.qos.logback:logback-core:1.1.3'
    compile 'ch.qos.logback:logback-classic:1.1.3'
    compile 'org.slf4j:slf4j-api:1.7.12'
}
```

First run the simple rest server:

####Run simple rest server
```bash
cd simple-rest-server
gradle runRestServer
```

run JMeter:

####Run JMeter
```bash
cd ~/apache-jmeter-2.13/bin/
sh ./jmeter.sh  
```

This will open up the JMeter GUI as we have showed before:

![](http://2.bp.blogspot.com/-HQOpqDVGsxo/VZrQrl1z69I/AAAAAAAAAJ0/pzvY1e19j2k/s1600/Screen%2BShot%2B2015-07-06%2Bat%2B12.01.13%2BPM.png)

Lets create a testing script that will have the following characteristics:

- Add a thread group and call it testing a simple rest server (Right click Test Plan --->Add ---> Threads ---> Thread Group, then name the thread group `Testing simple rest server`).
- Add 8 users or threads that will be loaded at the same time.
- executes unlimited requests, until we shut JMeter down.
- Add a HTTP sampler and add the following server name __localhost__ and for port number __6060__ and the following path __/services/myservice/ping__ (right click Testing simple rest server ---> Add ---> Sampler ---> HTTP Request).
- Add a constant timer and make thread delay 600 ms (right click Testing simple rest server ---> Add ---> Timer ---> Constant Timer)
- Add a listener `View data as table` and another one `Graph Results` (right click Testing simple rest server ---> Add ---> Listener ---> View Results in Table, right click Testing simple rest server --->Add ---> Listener ---> Graph Results)

Save it then run it, and let run for a few minutes, we will get the following results table format:

![](http://2.bp.blogspot.com/-Q-2U-WGWSNA/VZzPtcYq3HI/AAAAAAAAAMQ/vYvAH7VlsBs/s1600/Screen%2BShot%2B2015-07-08%2Bat%2B12.17.34%2BAM.png)

The graphical format:

![](http://2.bp.blogspot.com/-QQRYZCzM0EU/VZzPtTizoeI/AAAAAAAAAMM/Qx1QTcmJK3o/s1600/Screen%2BShot%2B2015-07-08%2Bat%2B12.17.52%2BAM.png)
 
Average response time for about 2000 request using 8 users is 556 ms. 

Lets do one test matching the Gatling one, 100 requests with 20 users, ramp them up over a period of 1 second, this would be a total of 2000 requests:

![](http://3.bp.blogspot.com/-3PcAitnKoZY/VZzVBReX-PI/AAAAAAAAAMk/po6eVa_pjvs/s1600/Screen%2BShot%2B2015-07-08%2Bat%2B12.44.39%2BAM.png)

The average response time for this test using JMeter is 532 ms, as the average response time for the same test using Gatling was 671 ms.


