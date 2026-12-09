# TrainTicket Benchmark Test Suites

Official test suites and replication package for the IEEE SOSE 2025 paper **"Benchmarking Component and Integration Testing in Microservices: Test Suites and Fault Analysis on TrainTicket"** by Lena Gregor, Marcel Skalski, and Alexander Pretschner (TUM I4).

> [!NOTE]
> * **Published Paper:** [IEEE Xplore (DOI: 10.1109/SOSE67019.2025.00009)](https://ieeexplore.ieee.org/abstract/document/11126132)
> * **Open-Access Preprint:** [Read the full paper on mediaTUM](https://mediatum.ub.tum.de/doc/1796223)
> * **Archival Snapshot:** [Zenodo (DOI: 10.5281/zenodo.15646869)](https://zenodo.org/records/15646869)
> * **Base System:** Forked from [FudanSELab/train-ticket](https://github.com/FudanSELab/train-ticket) (v0.0.4)

## Overview

This repository provides a comprehensive benchmark suite consisting of **1,365 component tests** (across 37 services) and **210 integration tests** (across 19 services) for the open-source microservice system **TrainTicket**. Implemented in Java using **JUnit 5**, **Testcontainers**, **WireMock**, and **Mockito**, the suites evaluate microservice testing strategies and uncover **51 real-world faults** across 27 fault types.

Supplementary materials, including a complete list of documented system issues and fault classifications, are available in the [Repo Wiki](https://github.com/tum-i4/train-ticket-with-test-suites/wiki).

## General

The project is a train ticket booking system based on a microservice architecture which contains 41 microservices. The
programming languages and frameworks it uses are as follows:

- Java - Spring Boot, Spring Cloud
- Node.js - Express
- Python - Django
- Go - Webgo
- DB - Mongo, MySQL

You can find more information on the system and its functionality in the original [TrainTicket repository](https://github.com/FudanSELab/train-ticket)

Within the test directory of each microservice, tests are divided into separate directories for ***component*** and ***integration*** tests to reflect the type of testing being performed. 
We include an integration directory only if the service makes requests to other services and, therefore, an integration scenario is given.
Within both the component and integration directories, tests are further subdivided into subdirectories based on HTTP methods. 
Consequently, tests are categorized under ***get***, ***post***, ***put*** or ***delete*** directories.
Some services additionally contain ***AuthTest*** classes for testing their security-related behavior.

## Setup for executing Integration Tests

Make sure to run `maven clean` or `mvn clean` and `maven package` or `mvn package` before executing the test cases.

Before running the integration tests, it's necessary to build the Docker images for each service that is called within
this project. A shell script is provided to build the images for all services automatically. You can run the script by 
executing the following command in the root directory that contains all the service directories (Make 
sure to give the script execution permission by running `chmod +x build_images.sh` before executing the script):

```shell
./build_images.sh
```

## Setup for running the Application locally
### Using Docker Compose

The easiest way to get start with the Train Ticket application is by using [Docker](https://www.docker.com/)
and [Docker Compose](https://docs.docker.com/compose/).

> If you don't have Docker and Docker Compose installed, you can refer to [the Docker website](https://www.docker.com/)
> to install them.

### Build Project Files

* Run `maven clean` or `mvn clean` to delete the target directory with all the build data before starting the build process
* Run `maven package` or `mvn package` to package all the modules into JAR files within the project/repository.

### Create / Run Docker Image

After, use command `docker-compose up --build` or `docker compose up` to build images for microservices and run the
system.

### Usage of Application

Once the application starts, you can visit the Train Ticket web page at [http://localhost:8080](http://localhost:8080).


In order to know how to use the application, you can refer
to [the User Guide](https://github.com/FudanSELab/train-ticket/wiki/User-Guide).

## Citation

If you use these test suites or our fault analysis in your research, please cite our paper:

```bibtex
@inproceedings{gregor2025benchmarking,
  author    = {Gregor, Lena and Skalski, Marcel and Pretschner, Alexander},
  title     = {Benchmarking Component and Integration Testing in Microservices: Test Suites and Fault Analysis on TrainTicket},
  booktitle = {2025 IEEE International Conference on Service-Oriented System Engineering (SOSE)},
  year      = {2025},
  doi       = {10.1109/SOSE67019.2025.00009}
}
```

