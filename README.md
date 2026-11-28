# CareerLink Backend

The Maven root contains the Spring Boot services, Eureka registry, and API gateway. The current Node API remains available for the existing jobs and applications workflows while the Java services are built out.

## Frontend connection

The Spring gateway listens on port `8080` and forwards `/api/**` to the existing Node load balancer on port `5000`. In `talent-portal-frontend`, set `VITE_API_BASE_URL=http://localhost:8080` in `.env.local` to use the Spring gateway. The frontend defaults to port `5000` so it continues to work without the Java services running.

## Local startup

Start MySQL and the Node API from this directory:

```powershell
npm start
```

With Java 17 and Maven installed, start each Spring module in a separate terminal from this directory:

```powershell
mvn -pl eureka-server spring-boot:run
mvn -pl auth-service spring-boot:run
mvn -pl api-gateway spring-boot:run
```

The profile, job, and application modules have independent ports and MySQL schemas configured in their `application.properties` files. The gateway currently proxies the compatible `/api/**` routes to the Node API, preserving the existing frontend contract.