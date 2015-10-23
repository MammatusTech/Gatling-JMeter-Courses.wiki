##Overview 

Gatling is a fairly easy to use tool that enables you to load test your HTTP servers, as long as your HTTP protocol is implemented in a non blocking way, gatling can be asynchronous, meaning you can make virtual users as messages making them very light on resources. Which enables you to easily run thousands of virtual users with no problem.

Some of Gatling's features:

- Scenario: is a script that will be used for test loading. We can use the built in recorder to create such scenarios.

- Record: you can use your browser to record scenarios for testing which will make load testing very realistic, for example you can record how a user will surf a web page including think time between clicks.

- Edit: you can easily edit the scenarios you want to use for test loading

- Analyse: You can easily generate very helpful reports and colourful graphs representing your results for the tests, which helps a lot with your analysis.

##The plan for this article 

First in order to test the water so to speak, we will use the basic features of Gatling and then test load a Computer-Database application deployed at the following URL: http://computer-database.herokuapp.com (this application is provided by the Gatling website)

Finally we will use Gatling to test load a QBit example (simple rest server). Also we Will explain key features in between the two examples.

##Getting started with Gatling

First we need to download Gatling, you can download the latest version 2.1.7 from here __http://gatling.io/#/download__. Copy its contents to a folder called `gatling-2.1.7`:

#### Copy Gatling contents into 'gatling-2.1.7
```bash
cd /opt
sudo mv ~/Downloads/gatling-charts-highcharts-bundle-2.1.7 /opt/gatling-2.1.7
```

To record a scenario we need to launch the recorder GUI:

#### Start Gatling's recorder GUI
```bash 
cd /opt
./gatling-2.1.7/bin/recorder.sh
```

This will start the GUI for recoding scenarios, it looks as follows:

![](http://2.bp.blogspot.com/-BKdXGHr0mJA/VZI4jRtLplI/AAAAAAAAAIU/LDYm5oviJzE/s1600/Screen%2BShot%2B2015-06-29%2Bat%2B11.33.24%2BPM.png)


This GUI will enable you to configure how requests and responses will be recorded, here is how to configure it:

- set localhost HTTP/HTTPS to 8000, later will have to set the browser's proxy setting to match this.

- Set HTTPs mode to `self-signed certificate`, meaning The recorder will use the same self-signed certificate for every domain. There are two other options you can use: `Provided KeyStore` One can pass a full Java keyStore (JKS or PKCS#12 format) that contains the certificate to be used, and `On-the-fly certificate generation` This mode takes a Certificate Authority and generates signed certificates for every visited domain.

- Set your filter to Blacklist First, this filter will allow you to skip recording some of the stuff, for example if we don't want to record any css we can add the following `.*\\.css`

- Check the `Infer html resources?` this will add the white and black list on the HTTP protocol definition, and retrieve embedded HTML resources.

- Once all the setting are configured we start recording. recordings will collect the following:

__Requests__: sent by the browser.
__Pauses__: time between each request.
__Tags__: To make your scenario is more clear you can add notes or tags to your script.

- Once you are done with recording your scenario you can stop and save it in the desired format.

- Start recoding, and go to __http://computer-database.herokuapp.com/computers__ then start playing with the application to do random tasks as a real user.

- Then stop and save the recording, if you go to __/opt/gatling-2.1.7/user-files/simulations__ you will notice that a file called `BasicSimulation.scala` has been created:

#### Open BasicSimulation.scala
```bash
open /opt/gatling-2.1.7/user-files/simulations/BasicSimulation.scala
```

####BasicSimulation.scala Listing

```scala
package computerdatabase

import io.gatling.core.Predef._
import io.gatling.http.Predef._
import scala.concurrent.duration._

class BasicSimulation extends Simulation {

  val httpConf = http
    .baseURL("http://computer-database.herokuapp.com") // Here is the root for all relative URLs
    .acceptHeader("text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8") // Here are the common headers
    .doNotTrackHeader("1")
    .acceptLanguageHeader("en-US,en;q=0.5")
    .acceptEncodingHeader("gzip, deflate")
    .userAgentHeader("Mozilla/5.0 (Macintosh; Intel Mac OS X 10.8; rv:16.0) Gecko/20100101 Firefox/16.0")

  val headers_10 = Map("Content-Type" -> """application/x-www-form-urlencoded""") // Note the headers specific to a given request

  val scn = scenario("Scenario Name") // A scenario is a chain of requests and pauses
    .exec(http("request_1")
      .get("/"))
    .pause(7) // Note that Gatling has recorded real time pauses
    .exec(http("request_2")
      .get("/computers?f=macbook"))
    .pause(2)
    .exec(http("request_3")
      .get("/computers/6"))
    .pause(3)
    .exec(http("request_4")
      .get("/"))
    .pause(2)
    .exec(http("request_5")
      .get("/computers?p=1"))
    .pause(670 milliseconds)
    .exec(http("request_6")
      .get("/computers?p=2"))
    .pause(629 milliseconds)
    .exec(http("request_7")
      .get("/computers?p=3"))
    .pause(734 milliseconds)
    .exec(http("request_8")
      .get("/computers?p=4"))
    .pause(5)
    .exec(http("request_9")
      .get("/computers/new"))
    .pause(1)
    .exec(http("request_10") // Here's an example of a POST request
      .post("/computers")
      .headers(headers_10)
      .formParam("""name""", """Beautiful Computer""") // Note the triple double quotes: used in Scala for protecting a whole chain of characters (no need for backslash)
      .formParam("""introduced""", """2012-05-30""")
      .formParam("""discontinued""", """""")
      .formParam("""company""", """37"""))

  setUp(scn.inject(atOnceUsers(1)).protocols(httpConf))
}
```

Note the simulation is generated in Scala as you can see, also the pauses between requests are taken into account when you are recording. This recording generated a simulation called `computerdatabase.BasicSimulation`, now we can run this simulation to test load the server, to do so we need to run `gatling.sh`:

#### Run Gatling to run a scenario
```bash
./gatling-2.1.7/bin/gatling.sh
```

We should see a menu for available simulations and `computerdatabase.BasicSimulation` should be one of them:

#### Available simulations
```bash
Choose a simulation number:
     [0] computerdatabase.BasicSimulation
     [1] computerdatabase.advanced.AdvancedSimulationStep01
     [2] computerdatabase.advanced.AdvancedSimulationStep02
     [3] computerdatabase.advanced.AdvancedSimulationStep03
     [4] computerdatabase.advanced.AdvancedSimulationStep04
     [5] computerdatabase.advanced.AdvancedSimulationStep05
```

We can choose it by its number. Hit 0 and enter three times:

#### Choosing a simulation
```bash
0
Select simulation id (default is 'basicsimulation'). Accepted characters are a-z, A-Z, 0-9, - and _
0
Select run description (optional)
0
Simulation simplerestserver.BasicSimulation started...
```
Then test loading will start by using the simulation created with the recording, here is the bash output:

#### Simulation's bash output
```bash
Simulation computerdatabase.BasicSimulation started...

================================================================================
2015-06-30 17:31:21                                           0s elapsed
---- Scenario Name -------------------------------------------------------------
[                                                                          ]  0%
          waiting: 1      / active: 0      / done:0     
---- Requests ------------------------------------------------------------------
> Global                                                   (OK=0      KO=0     )

================================================================================


================================================================================
2015-06-30 17:31:26                                           5s elapsed
---- Scenario Name -------------------------------------------------------------
[--------------------------------------------------------------------------]  0%
          waiting: 0      / active: 1      / done:0     
---- Requests ------------------------------------------------------------------
> Global                                                   (OK=2      KO=0     )
> request_1                                                (OK=1      KO=0     )
> request_1 Redirect 1                                     (OK=1      KO=0     )
================================================================================


================================================================================
2015-06-30 17:31:31                                          10s elapsed
---- Scenario Name -------------------------------------------------------------
[--------------------------------------------------------------------------]  0%
          waiting: 0      / active: 1      / done:0     
---- Requests ------------------------------------------------------------------
> Global                                                   (OK=4      KO=0     )
> request_1                                                (OK=1      KO=0     )
> request_1 Redirect 1                                     (OK=1      KO=0     )
> request_2                                                (OK=1      KO=0     )
> request_3                                                (OK=1      KO=0     )
================================================================================


================================================================================
2015-06-30 17:31:36                                          15s elapsed
---- Scenario Name -------------------------------------------------------------
[--------------------------------------------------------------------------]  0%
          waiting: 0      / active: 1      / done:0     
---- Requests ------------------------------------------------------------------
> Global                                                   (OK=6      KO=0     )
> request_1                                                (OK=1      KO=0     )
> request_1 Redirect 1                                     (OK=1      KO=0     )
> request_2                                                (OK=1      KO=0     )
> request_3                                                (OK=1      KO=0     )
> request_4                                                (OK=1      KO=0     )
> request_4 Redirect 1                                     (OK=1      KO=0     )
================================================================================


================================================================================
2015-06-30 17:31:41                                          20s elapsed
---- Scenario Name -------------------------------------------------------------
[--------------------------------------------------------------------------]  0%
          waiting: 0      / active: 1      / done:0     
---- Requests ------------------------------------------------------------------
> Global                                                   (OK=10     KO=0     )
> request_1                                                (OK=1      KO=0     )
> request_1 Redirect 1                                     (OK=1      KO=0     )
> request_2                                                (OK=1      KO=0     )
> request_3                                                (OK=1      KO=0     )
> request_4                                                (OK=1      KO=0     )
> request_4 Redirect 1                                     (OK=1      KO=0     )
> request_5                                                (OK=1      KO=0     )
> request_6                                                (OK=1      KO=0     )
> request_7                                                (OK=1      KO=0     )
> request_8                                                (OK=1      KO=0     )
================================================================================


================================================================================
2015-06-30 17:31:45                                          23s elapsed
---- Scenario Name -------------------------------------------------------------
[##########################################################################]100%
          waiting: 0      / active: 0      / done:1     
---- Requests ------------------------------------------------------------------
> Global                                                   (OK=13     KO=0     )
> request_1                                                (OK=1      KO=0     )
> request_1 Redirect 1                                     (OK=1      KO=0     )
> request_2                                                (OK=1      KO=0     )
> request_3                                                (OK=1      KO=0     )
> request_4                                                (OK=1      KO=0     )
> request_4 Redirect 1                                     (OK=1      KO=0     )
> request_5                                                (OK=1      KO=0     )
> request_6                                                (OK=1      KO=0     )
> request_7                                                (OK=1      KO=0     )
> request_8                                                (OK=1      KO=0     )
> request_9                                                (OK=1      KO=0     )
> request_10                                               (OK=1      KO=0     )
> request_10 Redirect 1                                    (OK=1      KO=0     )
================================================================================

Simulation finished
Parsing log file(s)...
Parsing log file(s) done
```

And finally it will generate a report for the results followed by a html link for a detailed and a colourful report:

#### Global report
```bash
Generating reports...

================================================================================
---- Global Information --------------------------------------------------------
> request count                                         13 (OK=13     KO=0     )
> min response time                                     98 (OK=98     KO=-     )
> max response time                                    293 (OK=293    KO=-     )
> mean response time                                   120 (OK=120    KO=-     )
> std deviation                                         49 (OK=49     KO=-     )
> response time 50th percentile                        108 (OK=108    KO=-     )
> response time 75th percentile                        111 (OK=111    KO=-     )
> mean requests/sec                                  0.549 (OK=0.549  KO=-     )
---- Response Time Distribution ------------------------------------------------
> t < 800 ms                                            13 (100%)
> 800 ms < t < 1200 ms                                   0 (  0%)
> t > 1200 ms                                            0 (  0%)
> failed                                                 0 (  0%)
================================================================================

Reports generated in 0s.
Please open the following file: /opt/gatling-2.1.6/results/0-1435710681281/index.html
```

If we go to `/opt/gatling-2.1.7/results/0-1435710681281/index.html` and open index.html we can see a nice looking report with an option for a global report or a detailed one:

![](http://4.bp.blogspot.com/-p7DHgj2aiA4/VZM8a2fzx3I/AAAAAAAAAIs/n4i8uNkStDE/s1600/Screen%2BShot%2B2015-06-30%2Bat%2B5.54.11%2BPM.png)
![](http://4.bp.blogspot.com/-1nMxNqQZuew/VZM8a43NyQI/AAAAAAAAAIo/xeG8G5QRdy0/s1600/Screen%2BShot%2B2015-06-30%2Bat%2B5.54.43%2BPM.png)
![](http://2.bp.blogspot.com/-dF1drsk6WTE/VZM8a_8EitI/AAAAAAAAAIw/pDhXQGLkF7E/s1600/Screen%2BShot%2B2015-06-30%2Bat%2B6.00.04%2BPM.png)
![](http://4.bp.blogspot.com/-6mRZwUd52xs/VZM8aiPpfXI/AAAAAAAAAIk/g6rnKK5TZN8/s1600/Screen%2BShot%2B2015-06-30%2Bat%2B5.54.54%2BPM.png)

Some of the information these charts include:

- Response times are distributed among standard ranges
- Standard statistics per request
- Details on the failed requests 
- Active users during simulation
- Response time percentile for successful requests 
- Requests per second over time 
- Response per second over time, and total successful responses over failed responses 


##Some useful info for testing 

In the simulation above we search, browse, and edit. We can make each process as an object (objects are native Scala singletons):

#### Transforming processes into Scala objects
```scala
object Search {

  val search = exec(http("Home") // let's give proper names, as they are displayed in the reports
    .get("/"))
    .pause(7)
    .exec(http("Search")
    .get("/computers")
    .queryParam("""f""", """macbook"""))
    .pause(2)
    .exec(http("Select")
    .get("/computers/6"))
    .pause(3)
}

object Browse {

  val browse = ???
}

object Edit {

  val edit = ???
}
```

We can do the scenario as follows now:

#### Scenario using objects
```scala
val scn = scenario("Scenario Name").exec(Search.search, Browse.browse, Edit.edit)
```

We can increase the number of users for load testing simply by editing the last line in the simulation `computerdatabase.BasicSimulation`:

#### Increasing the number of users at once
```bash
setUp(scn.inject(atOnceUsers(13)).protocols(httpConf))
```

This will test load your server with 13 users at once. To make the test more realistic we can use `rampUsers` this will load the users over a period of time instead of using all users at the same moment:

#### Ramp the users over a period of time
```bash
setUp(
users.inject(rampUsers(13) over (10 seconds)),
).protocols(httpConf)
```

In the case above all users are using the exact same scenario for testing, we can change that and make each user have a random scenario by using `Feeders` we can do that by making a file called `search.csv` and save it under `~/user-files/data` then we can configure the simulation to some extent to randomize the scenario for each user:

#### Using Feeders to randomize a scenario for each user
```bash
object Search {

  val feeder = csv("search.csv").random // 1, 2

  val search = exec(http("Home")
    .get("/"))
    .pause(1)
    .feed(feeder) // 3
    .exec(http("Search")
    .get("/computers")
    .queryParam("f", "${searchCriterion}") // 4
    .check(regex("""<a href="([^"]+)">${searchComputerName}</a>""").saveAs("computerURL")))
```

The above was a csv type feeder, there are many other types of feeders like:

- JSON feeders
- Sitemap feeders
- Redis
- JDBC
- Converting
- non shared data
- user dependent data

If you like to pass parameter via the terminal, like the number of users or the duration of the ramp for test loading, you can do so by adding the following to the simulation script:

#### To pass parameter via terminal
```bash
JAVA_OPTS="-Dusers=500 -Dramp=3600"

val nbUsers = Integer.getInteger("users", 1)
val myRamp  = java.lang.Long.getLong("ramp", 0L)
setUp(scn.inject(rampUsers(nbUsers) over (myRamp seconds)))
``` 


##Test loading a QBit example

For test loading a QBit example, we will use a simple rest server. When we ping the server will get a response as a `Hello World`, you can get the code from here:

#### Clone QBit's simple rest server example
```bash
git clone https://github.com/MammatusTech/Gatling-Course.git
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

First we will create a very simple simulation with Gatling to test load this simple rest server.

Under `~/gatling-2.1.7/user-files/simulations` create a sub directory called `simplerestserver` then under 'simplerestserver' create a Scala file called `BasicSimulation.scala` and open it:

#### Creating a file 'BasicSimulation.scala` under 'simplerestserver' sub directory
```bash
mkdir /opt/gatling-2.1.7/user-files/simulations/simplerestserver

cd simplerestserver
touch BasicSimulation.scala
open BasicSimulation.scala
```

Copy and Paste the following Scala code to 'BasicSimulation.scala':

#### BasicSimulation.scala Listing. With one user and one ping

```scala
package simplerestserver

import io.gatling.core.Predef._
import io.gatling.http.Predef._
import scala.concurrent.duration._

class BasicSimulation extends Simulation {

  val httpConf = http
    .baseURL("http://localhost:6060/services") // Here is the root for all relative URLs

  val scn = scenario("Scenario Name") // A scenario is a chain of requests and pauses
    .exec(http("request_1")
    .get("/myservice/ping"))
    .pause(2)
       

  setUp(scn.inject(atOnceUsers(1)).protocols(httpConf))
}
```

This code will test load QBit's simple rest server. It is very simple, here it will ping our simple rest server once, using one user in order to get a Hello World response.

Don't forget to run the simple rest server:

#### Run simple rest server
```bash
cd ~/simple-rest-server
gradle runRestServer
```

Once we save `BasicSimulation.scala`, run Gatling:

#### Run Gatling
```bash
cd ~/gatling-2.1.7
./bin/gatling.sh
```
If there is a syntax error with your scala code in `BasicSimulation.scala`, you might get something like the following when you run Gatling:

#### If you have a syntax error in your Scala code
```bash
00:26:29.550 [ERROR] i.g.c.ZincCompiler$ - /opt/gatling-2.1.6/user-files/simulations/simplerestserver/BasicSimulation.scala:24: unclosed string literal
00:26:29.553 [ERROR] i.g.c.ZincCompiler$ -       .get("/myservice/ping“))
00:26:29.553 [ERROR] i.g.c.ZincCompiler$ -            ^
00:26:29.566 [ERROR] i.g.c.ZincCompiler$ - /opt/gatling-2.1.6/user-files/simulations/simplerestserver/BasicSimulation.scala:50: ')' expected but '}' found.
00:26:29.566 [ERROR] i.g.c.ZincCompiler$ - }
00:26:29.566 [ERROR] i.g.c.ZincCompiler$ - ^
00:26:29.571 [ERROR] i.g.c.ZincCompiler$ - two errors found
```

If there was no errors, you will get something like the following options:

#### Available simulations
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

as you can see `simplerestserver.BasicSimulation` is one of the options now and we can choose it by hitting 6 and enter three times:

#### Choosing a simulation
```bash
6
Select simulation id (default is 'basicsimulation'). Accepted characters are a-z, A-Z, 0-9, - and _
6
Select run description (optional)
6
Simulation simplerestserver.BasicSimulation started...
```
this will result in the following report:

#### Report
```bash
================================================================================
2015-07-02 01:08:28                                           0s elapsed
---- Scenario Name -------------------------------------------------------------
[                                                                          ]  0%
          waiting: 1      / active: 0      / done:0     
---- Requests ------------------------------------------------------------------
> Global                                                   (OK=0      KO=0     )

================================================================================


================================================================================
2015-07-02 01:08:30                                           2s elapsed
---- Scenario Name -------------------------------------------------------------
[##########################################################################]100%
          waiting: 0      / active: 0      / done:1     
---- Requests ------------------------------------------------------------------
> Global                                                   (OK=1      KO=0     )
> request_1                                                (OK=1      KO=0     )
================================================================================

Simulation finished
Parsing log file(s)...
Parsing log file(s) done
Generating reports...

================================================================================
---- Global Information --------------------------------------------------------
> request count                                          1 (OK=1      KO=0     )
> min response time                                    525 (OK=525    KO=-     )
> max response time                                    525 (OK=525    KO=-     )
> mean response time                                   525 (OK=525    KO=-     )
> std deviation                                          0 (OK=0      KO=-     )
> response time 50th percentile                        525 (OK=525    KO=-     )
> response time 75th percentile                        525 (OK=525    KO=-     )
> mean requests/sec                                  0.388 (OK=0.388  KO=-     )
---- Response Time Distribution ------------------------------------------------
> t < 800 ms                                             1 (100%)
> 800 ms < t < 1200 ms                                   0 (  0%)
> t > 1200 ms                                            0 (  0%)
> failed                                                 0 (  0%)
================================================================================

Reports generated in 0s.
Please open the following file: results/6-1435824508306/index.html
```

Also we can access a colourful report by visiting `index.html` under `~/gatling-2.1.7/results/6-1435824508306` i won't show pictures of it now since this is a very simple test and the graphs won't have very useful information, will show them later with a more complex test.

Lets do another load test, here we will ping the server 100 times and will use 10 users at once then add another 10 users ramped over period of 3 seconds. Here is the `BasicSimulation.scala` that does that:

#### BasicSimulation.scala Listing. 100 pings with 20 users; 10 at once and 10 ramped

```scala
package simplerestserver

import io.gatling.core.Predef._
import io.gatling.http.Predef._
import scala.concurrent.duration._

class BasicSimulation extends Simulation {

  val httpConf = http
    .baseURL("http://localhost:6060/services") // Here is the root for all relative URLs

  val scn = scenario("Scenario Name") // A scenario is a chain of requests and pauses
    
 .repeat(100) 
{
     exec(http("request_1")
    	.get("/myservice/ping"))
    	
	.pause(2)
}

   setUp(scn.inject(

    	atOnceUsers(10),
	rampUsers(10) over(3 seconds)
	).protocols(httpConf))
}
```

`.repeat` is like a for loop in java, we are executing the ping 100 times, this will take a few minutes, also we are using 10 users at once plus another 10 users ramped up over 3 seconds. here is the bash report, will only show the global results:

#### Report
```bash
================================================================================
---- Global Information --------------------------------------------------------
> request count                                       2000 (OK=2000   KO=0     )
> min response time                                      2 (OK=2      KO=-     )
> max response time                                   1108 (OK=1108   KO=-     )
> mean response time                                   671 (OK=671    KO=-     )
> std deviation                                        273 (OK=273    KO=-     )
> response time 50th percentile                        549 (OK=549    KO=-     )
> response time 75th percentile                        964 (OK=964    KO=-     )
> mean requests/sec                                  7.332 (OK=7.332  KO=-     )
---- Response Time Distribution ------------------------------------------------
> t < 800 ms                                          1224 ( 61%)
> 800 ms < t < 1200 ms                                 776 ( 39%)
> t > 1200 ms                                            0 (  0%)
> failed                                                 0 (  0%)
================================================================================

Reports generated in 0s.
Please open the following file: results/6-1435881518354/index.html
```

Also will show the colourful charts here. Found under `~/gatling-2.1.6/results/6-1435881518354/index.html`:

![](http://1.bp.blogspot.com/-UEtWmgenuOA/VZXSoJbbSeI/AAAAAAAAAJM/1unUXF9wO0s/s1600/Screen%2BShot%2B2015-07-02%2Bat%2B5.07.52%2BPM.png)
![](http://2.bp.blogspot.com/-5fqDI8Abzrw/VZXSoT7FxII/AAAAAAAAAJU/olXUejhRDCo/s1600/Screen%2BShot%2B2015-07-02%2Bat%2B5.08.03%2BPM.png)
![](http://1.bp.blogspot.com/-ihG2MBlfOQU/VZXSoX082XI/AAAAAAAAAJQ/WeSU9hFrfjM/s1600/Screen%2BShot%2B2015-07-02%2Bat%2B5.08.19%2BPM.png)
![](http://4.bp.blogspot.com/-H2AbbP1Ejms/VZXTMuojyiI/AAAAAAAAAJk/4g5S85IHNJE/s1600/Screen%2BShot%2B2015-07-02%2Bat%2B5.11.05%2BPM.png)


##Reference

- http://gatling.io/#/


 


