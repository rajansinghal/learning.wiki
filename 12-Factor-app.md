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
![build release and run](https://www.oreilly.com/ideas/design-build-release-run)
## Processes
## Port Binding 
## Concurrency
## Disposability
## Dev/Prod parity
## Logs 
## Admin process

