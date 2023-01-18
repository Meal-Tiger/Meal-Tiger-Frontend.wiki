# Create a docker compose file

**docker-compose.yml**

```
services:
  frontend:
    image: "ghcr.io/meal-tiger/meal-tiger-frontend:main"
    environment:
      - API_URL=http://localhost:8080
      - OIDC_CONFIGURATION_ENDPOINT=http://localhost:8090/realms/master/.well-known/openid-configuration
      - OIDC_CLIENT_ID=mealtiger
    ports:
      - 80:80
```
# Configure the Project via environment variables
3 environment variables need to be specified, that the project runs correctly:

* API_URL
  * The URL, where your Backend is hosted
* OIDC_CONFIGURATION_ENDPOINT
  * The URL, where your OIDC-Provider specifies the Endpoints
* OIDC_CLIENT_ID
  * your OIDC client ID

# starting the project
Now you can start the project via docker compose:
`docker compose up -d`