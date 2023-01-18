The runtime loading of environment variables requires a linux environment, therefore it is recomended to use the provided docker-compose file to create a development environment.

## Dependencies

You need to have Docker installed on your system

## Clone the repo
`git clone https://github.com/Meal-Tiger/Meal-Tiger-Frontend.git`

## open the _react-frontend_ folder in your terminal
`cd react-frontend`

## Edit the environment variables in the provided compose file, to fit your backend

[How to configure the environment variables](https://github.com/Meal-Tiger/Meal-Tiger-Frontend/wiki/Run-the-project-via-docker-compose#configure-the-project-via-environment-variables)

## Start the development server via the provided compose file
`docker compose -f ./docker-compose-dev.yml up`