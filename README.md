.

🚖 Taxi Booking System
A robust, full-stack web application designed to streamline the process of booking and managing taxi rides. This project demonstrates a modern micro-architecture approach using Spring Boot, AWS, and CI/CD best practices.

🚀 Features
User Authentication: Secure login and registration for customers and drivers.

Ride Management: Real-time booking, ride status tracking (Requested, Ongoing, Completed).

Dynamic Pricing: Basic implementation of fare calculation based on distance.

Responsive UI: Built with Thymeleaf for a seamless experience across devices.

Admin Dashboard: Comprehensive view of all users, active rides, and earnings.

🛠 Tech Stack
Category	Technology
Language	Core Java (JDK 8)
Framework	Spring Boot 2.x/3.x
Frontend	Thymeleaf, HTML5, CSS3, Bootstrap
ORM	Hibernate / Spring Data JPA
Database	MySQL
Cloud	AWS (EC2, RDS)
CI/CD	Jenkins

🏗 Architecture
The application follows the MVC (Model-View-Controller) pattern:

Model: Managed by Hibernate for database persistence.

View: Server-side rendering using Thymeleaf templates.

Controller: RESTful endpoints and navigation logic handled by Spring MVC.

📋 Prerequisites
Before running the project locally, ensure you have:

Java 8 installed

Maven 3.6+

MySQL Server

AWS Account (for deployment)

🔧 Installation & Setup
Clone the Repository

Bash
git clone https://github.com/your-username/taxi-booking-system.git
cd taxi-booking-system
Database Configuration
Update src/main/resources/application.properties with your MySQL credentials:

Properties
spring.datasource.url=jdbc:mysql://localhost:3306/taxi_db
spring.datasource.username=root
spring.datasource.password=root
spring.jpa.hibernate.ddl-auto=update
Build the Project

Bash
mvn clean install
Run the Application

Bash
mvn spring-boot:run
Access the app at http://localhost:8080

☁️ Deployment & CI/CD
This project is configured for automated deployment:

Jenkins: Monitors the GitHub repository. On every push, Jenkins triggers a build, runs tests, and generates a JAR file.

AWS: The application is hosted on an AWS EC2 instance, while the database resides on AWS RDS (MySQL) for high availability.

🤝 Contributing
Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are greatly appreciated.

Fork the Project

Create your Feature Branch (git checkout -b feature/AmazingFeature)

Commit your Changes (git commit -m 'Add some AmazingFeature')

Push to the Branch (git push origin feature/AmazingFeature)

Open a Pull Request

✉️ Contact
Your Name - Vishal Padghan

Project Link: https://github.com/VishalPadghan2/Taxi-Booking-Spring-Boot
