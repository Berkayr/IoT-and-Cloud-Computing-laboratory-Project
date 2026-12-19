# Project tasks (from Blackboard)

Task texts copied from the Blackboard "Project" folder of the IoT and Cloud Computing laboratory (14.12.2026). The text of the tasks is unchanged; only the formatting is new. Our notes are at the end, in a separate section.

Group on Blackboard: IoT-and-Cloud-Computing-laboratory-Project

| Task | Name | Type | Due date (UTC+1) |
|------|------|------|------------------|
| #1 | Business context description | Required | 15.12.2026, 20:00 |
| #2 | C4 - Architecture Diagram | Required | 15.12.2026, 20:00 |
| #3 | MQTT broker service | Required | 20.01.2027, 16:45 |
| #4 | IoT Device (or simulator) code | Required | 20.01.2027, 16:45 |
| #5 | Data storage | Required | 20.01.2027, 16:45 |
| #6 | Webserver with REST API | Required | 20.01.2027, 16:45 |
| #7 | Cost Calculator | Required | 20.01.2027, 16:45 |
| #8 | Postman/Swagger/Frontend | Required | 20.01.2027, 16:45 |
| #9 | Infrastructure as Code | Bonus | 20.01.2027, 16:45 |
| #10 | Security | Bonus | 20.01.2027, 16:45 |

---

## Project - Task #1 - Business context description

Please create a Business context description for your project (Use Cases, User Stories, etc.) and push it to your GitHub repository

## Project - Task #2 - C4 - Architecture Diagram

Please create a C4 - Architecture Diagram for your project and push it to your GitHub repository.

It should follow the C4 Model (https://c4model.com/). I require 2 diagrams:

- The System Context diagram: https://c4model.com/diagrams/system-context
- The Container diagram: https://c4model.com/diagrams/container

Please push both diagrams as images to your repository

## Project - Task #3 - MQTT broker service

Please create your MQTT broker infrastructure. It can be:

- VM based
- Docker based
- Azure IoT Hub

Please check the following exercise as a reference: `6-paas-iot-hub` in the course repository

## Project - Task #4 - IoT Device(or simulator) code

Please implement your IoT device (or a device simulator) based on your Business Description that will send/receive data via MQTT to and from your Cloud Platform.

It can be a simulator that runs on a laptop/PC. An example of a simulator you have in the main repository: `6-paas-iot-hub/simple_mqtt_device_simulator.py` in the course repository

It can be a simulator that is closer to a real device. For example, you can use the following simulator: https://wokwi.com/

The option that will earn the most points is using a real device that can be ESP32-based (https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32/esp32-devkitc/user_guide.html) or Raspberry Pi-based, or any other microcontroller (like Arduino)

## Project - Task #5 - Data storage

Please create your Data Storage infrastructure. It can be:

- VM-based (PostgreSQL-based, for example)
- Docker-based (PostgresQL-based, for example)
- Azure Blob Storage
- Azure CosmosDB

Please check the following exercises as a reference:

- `8-storage-blob` in the course repository
- `9-storage-cosmosdb` in the course repository

## Project - Task #6 - Webserver with REST API

Please create your web server that will implement a REST API based on your business description. It can be:

- VM-based
- Docker-based
- Azure App Service
- Azure Functions

Please check the following exercises as a reference:

- `5-paas-app-service` in the course repository
- `10-faas-functions` in the course repository

## Project - Task #7 - Cost Calculator

Please create a cost calculation for your cloud infrastructure if you had 1000 devices and 300 customers.

You can use: https://azure.microsoft.com/en-us/pricing/calculator/

## Project - Task #8 - Postman/Swagger/Frontend

Please create a Postman collection to test your REST API, or create your own Frontend to display your data and send some configuration, or create a Swagger documentation (https://petstore.swagger.io/)

## Project - Bonus Task #9 - Infrastructure as Code

Please define your infrastructure in code using Terraform or Bicep. Check the following exercises as reference:

- `12-faas-functions-bicep` in the course repository
- `13-iot-hub-bicep` in the course repository
- `14-iaas-terraform` in the course repository
- `15-iot-terraform` in the course repository

## Project - Bonus Task #10 - Security

Please make your solution secure using industry-standard technologies:

- TLS with HTTPS or MQTTS
- mTLS with MQTTS
- JWT tokens for authentication in the REST API - https://www.jwt.io/

---

## Our notes (not part of the task text)

### Links that moved
Some folders in the course repository were renamed, so some folder names above are out of date (checked 14.12.2026). The current folders:

| Folder in the task | Current folder |
|------------------|----------------|
| `6-paas-iot-hub` (Task #3, #4) | `6-paas-iot-mqtt` (the simulator `simple_mqtt_device_simulator.py` is there) |
| `8-storage-blob` (Task #5) | `8-storage-static-website` |
| `9-storage-cosmosdb` (Task #5) | `9-storage-nosql` |
| `5-paas-app-service` (Task #6) | `5-paas-web-app` |
| `12-faas-functions-bicep` (Task #9) | `12-iac-serverless-functions` |
| `13-iot-hub-bicep` (Task #9) | `13-iac-iot-routing` |
| `10-faas-functions`, `14-iaas-terraform`, `15-iot-terraform` | unchanged |

There is also an exercise for each bonus point of Task #10: `16-iot-certificates` (device certificates, for mTLS) and `17-jwt-rest-api` (JWT).

### Not written in the task texts
- The due dates are in the Blackboard folder (table above), not in the task texts. No points per task are given.
- From the lecturer's emails (1 and 2 December 2026): one group member presents the architecture in the lab on 15.12 (5-10 minutes, no PowerPoint, refer to lecture Part 3). The final project review is in the last lab class (laboratory slides). The lecturer asks us not to leave the work to the last day.
- Task #7: it is not said if "1000 devices" means hubs or single sensors. Our business context counts one hub per home with several sensors behind it. We should write our reading of it in the cost calculation (see below).

### What this means for our project
- **Task #2:** both diagrams must be pushed as images (PNG), not only as a draw.io file.
- **Task #4:** a real ESP32 earns the most points. Our hub (motion sensor, door sensor, "I'm OK" button, LED and buzzer) is simple enough for one ESP32. Plan: start with the Python simulator, then move to Wokwi or a real ESP32 if there is time.
- **Task #7:** our business context (section 11) counted 100 homes. It must use the lecturer's numbers: 1000 devices and 300 customers.
- **Task #8:** only one of the three is required (Postman, frontend or Swagger). Our plan has Postman and a simple dashboard.
- **Task #10:** our plan already has TLS and a login token. JWT (exercise 17) and device certificates for mTLS (exercise 16) match the bonus exactly.
