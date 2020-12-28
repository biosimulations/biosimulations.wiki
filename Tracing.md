# Tracing is implemented using OpenTelemetry and Jaeger

## Jaeger 

The Kubernetes operator is used to set up a Jaeger collector and tracer. The deployment information is in the deployment repo.

We have some choices for updating the logs
###  Backend 

https://www.npmjs.com/package/@chankamlam/nest-jaeger  - need to check microservice support

https://www.npmjs.com/package/@dollarsign/nestjs-jaeger-tracing - supports microservice, weaker docs

### Frontend

https://github.com/jufab/opentelemetry-angular-interceptor 
