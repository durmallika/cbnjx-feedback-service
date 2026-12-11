# coding-project-template

## Customer Feedback Service with AI

An AI-powered customer feedback service built using Java 21 and Spring Boot. This project is developed as part of the Generative AI for Java and Spring Development course.

The project focuses on processing customer feedback and leveraging AI capabilities to support feedback analysis and sentiment understanding.

🚀 Project Overview

The Customer Feedback Service provides a foundation for working with customer feedback using Java and Spring Boot.

The project includes:

Spring Boot-based application structure.
Customer feedback processing.
AI integration capabilities.
Sentiment analysis-related output.
JSON data processing.
Web application support using Spring MVC and Thymeleaf.
🛠️ Technology Stack
Technology	Purpose
Java 21	Programming language
Spring Boot 3.2.3	Application framework
Spring Web	Web application and HTTP support
Thymeleaf	Server-side HTML templating
Jackson	JSON serialization and deserialization
OkHttp 4.12.0	HTTP client communication
Maven	Dependency management and build automation
JUnit / Spring Boot Test	Application testing
📋 Prerequisites

Before running the application, ensure you have:

Java Development Kit (JDK) 21 or later.
Maven (or use the included Maven Wrapper).
Git.
An IDE such as IntelliJ IDEA, Eclipse, or VS Code (optional).
⚙️ Getting Started
1. Clone the repository
bash
git clone https://github.com/durmallika/cbnjx-feedback-service.git

2. Navigate to the project directory
bash
cd cbnjx-feedback-service

3. Build the application

On macOS/Linux:

bash
./mvnw clean install


On Windows:

bash
mvnw.cmd clean install


Alternatively, if Maven is installed:

bash
mvn clean install

4. Run the application

On macOS/Linux:

bash
./mvnw spring-boot:run


On Windows:

bash
mvnw.cmd spring-boot:run


The application will start using the Spring Boot configuration.

Check the application startup logs for the configured server port.

📂 Project Structure
text
cbnjx-feedback-service/
│
├── .mvn/
│   └── wrapper/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── Application source code
│   │   └── resources/
│   │       └── Application resources
│   │
│   └── test/
│       └── Test source code
│
├── sentiment_feedback_output.txt
├── sentiment_feedback_output_encoded.txt
│
├── pom.xml
├── mvnw
├── mvnw.cmd
├── HELP.md
└── README.md

🧪 Running Tests

Execute the following command to run the project tests:

bash
./mvnw test


On Windows:

bash
mvnw.cmd test

📊 Sentiment Analysis Outputs

The repository includes sample output files related to feedback sentiment processing:

sentiment_feedback_output.txt
sentiment_feedback_output_encoded.txt

These files provide sample artifacts associated with the project's sentiment analysis workflow.

🔧 Configuration

Application configuration can be maintained in Spring Boot's configuration files under:

text
src/main/resources/


Refer to the application configuration and source code for any required environment variables or external AI service credentials.

📚 Learning Objectives

This project demonstrates practical application of:

Java and Spring Boot development.
Building web-based services.
JSON processing and HTTP communication.
Integrating AI capabilities into Java applications.
Working with customer feedback and sentiment analysis.
Maven-based application development.
📄 License

This project is licensed under the Apache License 2.0. See the LICENSE file for details.

👩‍💻 Author

Durmallika

GitHub: @durmallika

🔗 Repository

cbnjx-feedback-service
