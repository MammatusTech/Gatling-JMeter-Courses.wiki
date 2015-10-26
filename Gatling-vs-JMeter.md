##Plan for this article

In this article will compare the features of JMeter and Gatling. will also compare the results of a simple load test using both with the same scenario.

##Gatling

- Gatling’s architecture is asynchronous as long as the underlying protocol is implemented in a non blocking way.

- The architecture above enables Gatling to implement virtual users as messages instead of threads, each one may have a unique scenario for testing. 

- Implementing these virtual users as messages is very cheap on resources, resulting in very good scaling capabilities, Gatling can easily deal with 1000s of concurrent virtual users.

- Gatling supports the HTTP protocol, and it is possible to implement support for other protocols for example Gatling currently has support for JMS.

- Gatling has an easy to use GUI, you can use it to record scenarios for testing.

- Gatling is Scala based

- You can make and customize tests using an expressive self-explanatory DSL (domain-specific language).

- Gatling supports colourful and informative graphical reports containing valuable information for analysis 


##Simple test using Gatling

As we have seen in [Introduction to Gatling ] (https://github.com/MammatusTech/Gatling-JMeter-Courses/wiki/Introduction-to-Gatling). We will test load a simple rest server using Gatling with 20 virtual users and 200 requests from each user, for more details on how to run the test visit [Introduction to Gatling ] (https://github.com/MammatusTech/Gatling-JMeter-Courses/wiki/Introduction-to-Gatling). 

Run the simple rest server:

####Run the simple rest server
```bash
cd ~/simple-rest-server
gradle runRestServer
```

Add the following simulation `BasicSimulation.scala` to `~/gatling-2.1.7/user-files/simulations/simplerestserver` note `simplerestserver` has to be created.

####BasicSimulation.scala Listing 

```scala
package simplerestserver

import io.gatling.core.Predef._
import io.gatling.http.Predef._
import scala.concurrent.duration._

class BasicSimulation extends Simulation {

  val httpConf = http
    .baseURL("http://localhost:6060/services") // Here is the root for all relative URLs

  val scn = scenario("Scenario Name") // A scenario is a chain of requests and pauses
    
 .repeat(200) 
{
     exec(http("request_1")
    	.get("/myservice/ping"))
    	
	.pause(2)
}

   setUp(scn.inject(

    	atOnceUsers(20)
	
	).protocols(httpConf))
}
```

Run Gatling:

####Run Gatling
```bash
cd ~/gatling-2.1.6/bin
sh gatling.sh
```

The following should show up:

####Available simulations
```bash
Choose a simulation number:
     [0] computerdatabase.BasicSimulation
     [1] computerdatabase.advanced.AdvancedSimulationStep01
     [2] computerdatabase.advanced.AdvancedSimulationStep02
     [3] computerdatabase.advanced.AdvancedSimulationStep03
     [4] computerdatabase.advanced.AdvancedSimulationStep04
     [5] computerdatabase.advanced.AdvancedSimulationStep05
     [6] simplerestserver.BasicSimulation
```

Hit 6 and enter three times, then the test will begin, it will take a few minutes, here is the bash summary report:

####Global report
```bash
================================================================================
---- Global Information --------------------------------------------------------
> request count                                       4000 (OK=4000   KO=0     )
> min response time                                      5 (OK=5      KO=-     )
> max response time                                   1129 (OK=1129   KO=-     )
> mean response time                                   677 (OK=677    KO=-     )
> std deviation                                        289 (OK=289    KO=-     )
> response time 50th percentile                        548 (OK=548    KO=-     )
> response time 75th percentile                        978 (OK=978    KO=-     )
> mean requests/sec                                  7.414 (OK=7.414  KO=-     )
---- Response Time Distribution ------------------------------------------------
> t < 800 ms                                          2379 ( 59%)
> 800 ms < t < 1200 ms                                1621 ( 41%)
> t > 1200 ms                                            0 (  0%)
> failed                                                 0 (  0%)
================================================================================

Reports generated in 0s.
Please open the following file: /opt/gatling-2.1.6/results/6-1436416169083/index.html
```

Graphical report:

![](http://3.bp.blogspot.com/-v7Y8ukXAWng/VZ3_ECe80yI/AAAAAAAAAM0/JlI7AQZehJ8/s1600/Screen%2BShot%2B2015-07-08%2Bat%2B9.54.50%2BPM.png)

![](http://4.bp.blogspot.com/-oEgkuEa97qw/VZ3_EBpk91I/AAAAAAAAANE/y2vQOQmSYGw/s1600/Screen%2BShot%2B2015-07-08%2Bat%2B9.55.05%2BPM.png)

![](http://1.bp.blogspot.com/-KnY6UW3JziA/VZ3_ECJfucI/AAAAAAAAAM4/nL92KqpxfXc/s1600/Screen%2BShot%2B2015-07-08%2Bat%2B9.55.14%2BPM.png)


Average response time is 677 ms

##JMeter

- JMeter is an open source Java application for performance testing. 

- JMeter has a modular structure. Meaning that all the implemented protocols and features are plug-ins developed by contributors and Apache. 

- JMeter has an easy to use GUI

- It supports so many protocols out of the box, to name a few HTTP, HTTPS, SOAP, REST, JDBC database connection, LDAP, JMS, webservices. FTP, TCP and OS native processes. 

- It also supports variable parametrization (meaning that we can execute one test plan for more than one user at the same time), assertions (conditions to consider if the test is a pass or not).

- Highly scalable. If you need to create a load that needs more than one machine you can use one master JMeter machine  that will control a number of remote hosts.

- Supports many type of reports graphical, tables, and much more... ( Listeners)


##Simple test using JMeter

As we have seen in [Introduction to JMeter ] (https://github.com/MammatusTech/Gatling-JMeter-Courses/wiki/Introduction-to-JMeter). We will test load a simple rest server using JMeter with 20 users/threads and 200 requests from each user, for more details on how to run the test visit [Introduction to JMeter ] (https://github.com/MammatusTech/Gatling-JMeter-Courses/wiki/Introduction-to-JMeter). 

Run the simple rest server:

####Run simple rest server
```bash
cd ~/simple-rest-server
gradle runRestServer
```

Run JMeter:

####Run JMeter
```bash
cd ~/apache-jmeter-2.13/bin/
sh ./jmeter.sh  
```

This will open up the JMeter GUI:

![](http://2.bp.blogspot.com/-HQOpqDVGsxo/VZrQrl1z69I/AAAAAAAAAJ0/pzvY1e19j2k/s1600/Screen%2BShot%2B2015-07-06%2Bat%2B12.01.13%2BPM.png)

Lets create a testing script that will have the following characteristics:

- Add a thread group and call it testing a simple rest server (Right click Test Plan --->Add ---> Threads ---> Thread Group, then name the thread group `Testing simple rest server`)
- Add 20 users or threads that will be loaded at the same time 
- Executes 200 requests.
- Add a HTTP sampler and add the following server name __localhost__ and for port number __6060__ and the following path __/services/myservice/ping__ (right click Testing simple rest server ---> Add ---> Sampler ---> HTTP Request)
- Add a constant timer and make thread delay 600 ms (right click Testing simple rest server ---> Add ---> Timer ---> Constant Timer)
- Add a listener `View data as table` and another one `Graph Results` (right click Testing simple rest server ---> Add ---> Listener ---> View Results in Table, right click Testing simple rest server --->Add ---> Listener ---> Graph Results)


Save it then run it, this will take a few minutes, here is a snapshot of the table results:

![](http://2.bp.blogspot.com/-21uEfbusUJc/VZ4FS4ACfBI/AAAAAAAAANU/CSWuSstl6m8/s1600/Screen%2BShot%2B2015-07-08%2Bat%2B10.22.51%2BPM.png)

The graphical results:

![](http://3.bp.blogspot.com/-sIGzPhwhj7w/VZ4FjpChpVI/AAAAAAAAANc/n8s59a0Bwug/s1600/Screen%2BShot%2B2015-07-08%2Bat%2B10.24.04%2BPM.png)

On average, the response time is 546 ms

##Conclusion 

As you can see from the features above both JMeter and Gatling have positives and negatives, also for some reason from the tests above, the average response time using JMeter is faster than Gatling 546 ms vs 677 ms not sure why, but noticed that for Gatling response time got slower after executing about 60% of the results. Which one would i prefer to use for testing? for now leaning more toward JMeter, on the other hand i still like Gatling, it is hard to decide.