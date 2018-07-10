## Code Base
use version control to maintain code and one repository / application. Don't maintain multiple application with single repo because then getting the history for particular application will become diff.
Its okey to create related application as sub modules to share dependencies or to automate processes
## Dependencies
Explicitly declare and isolate dependencies. <br />
Never rely on implicit system wide dependencies. <br />
Don't commit jar dependencies into the git
## Config
Configuration as a service (Spring cloud config) <br />
Don't check password into the git <br />
**Litmus test:** <br />
Can you make your application open source at any point of time with out compromising the credentials?
## Backing services
i.e Redis, memcache  etc should be treated as attachable resources through a single URL and that URL should be like a environment variable <br />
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
## Disposability
## Dev/Prod parity
## Logs 
## Admin process

