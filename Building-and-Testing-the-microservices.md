## Building the Microservices

The middle layer of our project, containing the business logic, is subdivided into two microservices:

- user-management, and
- gym-reservations

Bash scripts for building, running the integration tests, and starting the microservices are provided. These scripts, inside the `services` directory, are as follows:

1. BuilServices.sh: Builds the jar files that can be used to start the services using `java -jar`.
2. RunTest.sh: Builds and runs the battery of integration tests associated with the microservices.
3. StartServices.sh: Starts the microservices, `user-management` as a background process, and `gym-reservations` in the foreground.

## Building Requisites

In order for the microservices to build and run you need to have in your system:

1. Java: At least Java 11
2. JAVA_HOME environment variable should be set

You need to build the services before you can run the `StartServices.sh` script.

To build the services run:

    bash BuildServices.sh

To start the services run:

    bash StartServices.sh

You can terminate the services by pressing `Ctrl+c`. This will kill both processes started from the `StartServices.sh` bash script.

## Pre-requisite for running the test

At the moment the database that provides data persistency runs on one of the University Of Washinton servers; you need to be connected to the VPN (Husky On Net) in order for the tests to run successfully.

Once you are connected to Husky On Net, all you need to do to run the tests is run the following command from inside the `services` directory:

    bash RunTest.sh