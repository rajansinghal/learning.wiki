## Code Base
use version control to maintain code and one repository / application. Don't maintain multiple application with single repo because then getting the history for particular application will become diff.
Its okey to create related application as sub modules to share dependencies or to automate processes
## Dependencies
Explicitly declare and isolate dependencies. <br />
Never rely on implicit system wide dependencies. <br />
Don't commit jar dependencies into the git
## Config
Configuration as a service (Spring cloud config etc ) <br />
`spring.datasource.url=${JDBC_DATABASE_URL}` <br />
Don't check password into the git <br />
**Litmus test:** <br />
Can you make your application open source at any point of time with out compromising the credentials?
## Backing services
i.e **Redis, memcache**  etc should be treated as attachable resources through a single URL and that URL should be like a environment variable <br />
> spring.datasource.url=${JDBC_DATABASE_URL}
## Build, Release , Run
![build release and run](https://d3ansictanv2wj.cloudfront.net/design-build-release-run-image-a1a87cb59f5a9615d7d2801a2d4f912c.png)
## Processes
should be stateless i.e if any process crashes it should take anything important with it i.e **Sticky Session** <br />
however **EHCache** is okey
## Port Binding 
12 factored application is completely self contained . Web application export http as service by binding to a port <br />
Traditionally we are dependent on the web container to bind the port
![traditional deployment](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcT0OY1WakxT7MOTTdyLGk8dNHY4xtOeWmfiH4lw5L1U2-SlBXMqZg)
![Modern deployment](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRINScT3xhnMZSvNuqjy_Anw4FbYBjJdplxSYERQIiVVJ5Y8XO1ew)
## Concurrency
java has build in good concurrency lib which provides good support for scaling up however this concepts want you think in scale out way (micro services)
![scale out](https://12factor.net/images/process-types.png)
## Disposability
![disposibility](https://image.slidesharecdn.com/javaone-2015-151027210141-lva1-app6892/95/javaone-2015-12-factor-app-60-638.jpg?cb=1446045473)
**Gracefully start** should start with in a minute or so <br />
**Gracefully stop** after receiving the signal should stop with in 10 sec after releasing the resource, cleaning up 
 the connections <br />
**Resilience to fail** restart quickly after shutdown

![servers as cattle and pets](https://image.slidesharecdn.com/fsl2013-131228081106-phpapp02/95/openstack-the-birth-of-the-open-cloud-fsl-2013-9-638.jpg?cb=1388218499)
## Dev/Prod parity

Your DB, server etc should be same into your develop env i.e should be identical like prod and other env in between. <br />

**Parity =>** leads to reproducibility, if you can mimic production on lower env than you can quickly stand up a new developer machine, test env or scale up your application <br />
**Reproducibility=>** leads to disposibility i.e if application crashes its easy to be replaced. <br />
**Disposibility=>** <br />
## Logs 
## Admin process
i.e **DB migration** etc. Don't run DB migration on running production application
should run as an isolated processes
