![Mishaal Munshi, Computer Science student at Umm Al-Qura University](header.svg)

**[LinkedIn](https://www.linkedin.com/in/mishaal-munshi-31377b385)** | **[CircuitVerse](https://circuitverse.org/users/363219)** | **[AI certificate](https://coursera.org/verify/specialization/G1JSPZUDNDI5)** | **[All my repositories](https://github.com/mishaalm2?tab=repositories)**

I'm a Computer Science student from Saudi Arabia. Most of my code is Java. I like building data structures by hand, so I know what happens inside them. I also work with databases, AWS, networks, computer graphics and assembly.

## Tech at a glance

![Languages: Java, C++, Python, SQL, Swift, JavaScript, MIPS; Back end: Spring Boot, JPA, MySQL, Maven, JUnit; Cloud: AWS, Lambda, DynamoDB, Kubernetes; Apps: JavaFX, SwiftUI, HTML, CSS; Networks: Packet Tracer, VLANs, OSPF, DHCP; Hardware: CircuitVerse, Karnaugh maps, MARS; Tools: Git, GitHub Actions, IntelliJ, CLion](tech.svg)

## Experience and training

- **WorldSkills Shanghai 2026, Cloud Computing:** reserve (backup) competitor. I trained on AWS for over a year and prepared for the whole competition. [What I built](https://github.com/mishaalm2/aws-cloud-training)
- **KAUST Academy, Artificial Intelligence program:** finished the first part and moved on to Stage 2. It covered linear algebra, calculus, probability and statistics for machine learning, with Python. [Certificate](https://coursera.org/verify/specialization/G1JSPZUDNDI5)

## Start here

| Project | What it is | Made with |
|---|---|---|
| [Linked lists](https://github.com/mishaalm2/java-linked-lists) | Singly, doubly and circular lists written from scratch | Java |
| [Ghasla Go](https://github.com/mishaalm2/ghasla-go) | Laundry pickup web app with customer, driver, laundry and dispatch pages, in Arabic and English | Spring Boot |
| [Cloud training](https://github.com/mishaalm2/aws-cloud-training) | Serverless apps, private networks, Kubernetes and pipelines, with diagrams and weekly reports | AWS |
| [Network labs](https://github.com/mishaalm2/cisco-packet-tracer-labs) | VLANs, DHCP and routing, plus a three-building bank network | Cisco Packet Tracer |
| [Graphics algorithms](https://github.com/mishaalm2/cpp-graphics-algorithms) | Lines, circles, fills and transforms, mostly without a graphics library | C++ |
| [SQL databases](https://github.com/mishaalm2/sql-practice-databases) | 13 MySQL scripts, including a 10-table restaurant system | MySQL |
| [JavaFX apps](https://github.com/mishaalm2/javafx-mini-apps) | Desktop apps: smart lamp, traffic light, animation, login and student forms | JavaFX |
| [Bank account](https://github.com/mishaalm2/java-bank-account) | One program improved step by step, from setters to custom exceptions | Java |
| [Gold Mine](https://github.com/mishaalm2/gold-mine) | App that tracks gold by karat, weight and currency | SwiftUI |
| **Dahaby** (private for now) | Web app with live gold prices, a gold wallet and a Zakat calculator | React, Node.js |
| [Digital logic circuits](https://github.com/mishaalm2/digital-logic-circuits) | Lab door access control, with the equations and a live circuit | CircuitVerse |
| [MIPS labs](https://github.com/mishaalm2/mips-assembly-basics) | 12 small programs: arithmetic, branches, loops, memory and arrays | MIPS assembly |

## A piece of my code

Removing the first item of a doubly linked list. No loop, so it takes the same time for any size.

```java
public E removeFirst() {
    if (isEmpty()) return null;
    DoublyNode<E> removedNode = header.getNext();

    removedNode.getNext().setPrev(header);
    header.setNext(removedNode.getNext());

    size--;
    return removedNode.getElement();
}
```

From [DoublyLinkedList.java](https://github.com/mishaalm2/java-linked-lists/blob/main/all-list-types/DoublyLinkedList.java)

## Languages

| Language | What I use it for |
|---|---|
| Java | Data structures, sorting, object-oriented programs, files, JavaFX apps, Spring Boot web apps |
| SQL | Designing databases, joins, constraints and queries in MySQL |
| C++ | Computer graphics algorithms |
| Python | AWS Lambda functions, maths for machine learning |
| MIPS assembly | Registers, memory, loops and system calls |
| Swift | Gold tracking app with SwiftUI |
| JavaScript | Web app pages that talk to a REST API |
| HTML and CSS | Web forms and pages |

## Tools

- **Cloud:** EC2, Lambda, API Gateway, DynamoDB, Aurora, S3, CloudFormation, VPC, IAM, WAF, CloudWatch, Nginx, Cloudflare
- **Containers and pipelines:** Kubernetes on EKS, ECS Fargate, ECR, CodePipeline, SQS, Step Functions
- **Back end:** Spring Boot, Spring Security, JPA, REST APIs, Maven, JUnit, GitHub Actions
- **Networks:** Cisco Packet Tracer, VLANs, inter-VLAN routing, OSPF, DHCP, access lists
- **Digital logic:** CircuitVerse, truth tables, Boolean algebra, Karnaugh maps
- **Algorithm design:** Flowgorithm flowcharts
- **Desktop apps:** JavaFX layouts, events and animation
- **Everyday tools:** IntelliJ IDEA, Eclipse, CLion, MySQL Workbench, MARS, Git, GitHub

## Everything by topic

- **Data structures and algorithms:** [linked lists](https://github.com/mishaalm2/java-linked-lists), [sorting](https://github.com/mishaalm2/java-sorting-algorithms), [hash map](https://github.com/mishaalm2/HashMap)
- **Object-oriented Java:** [OOP practice](https://github.com/mishaalm2/java-oop-practice), [bank account](https://github.com/mishaalm2/java-bank-account), [stocks and companies](https://github.com/mishaalm2/java-stocks-and-companies)
- **Java basics and files:** [fundamentals](https://github.com/mishaalm2/java-fundamentals), [console apps](https://github.com/mishaalm2/java-console-apps), [file input and output](https://github.com/mishaalm2/java-file-io)
- **Web apps:** [Ghasla Go](https://github.com/mishaalm2/ghasla-go)
- **Cloud and networks:** [AWS training](https://github.com/mishaalm2/aws-cloud-training), [Packet Tracer labs](https://github.com/mishaalm2/cisco-packet-tracer-labs)
- **Databases and desktop apps:** [SQL practice](https://github.com/mishaalm2/sql-practice-databases), [JavaFX apps](https://github.com/mishaalm2/javafx-mini-apps)
- **Low level and graphics:** [digital logic circuits](https://github.com/mishaalm2/digital-logic-circuits), [MIPS assembly](https://github.com/mishaalm2/mips-assembly-basics), [graphics algorithms](https://github.com/mishaalm2/cpp-graphics-algorithms)

## Team projects

- **[Ghasla Go](https://github.com/mishaalm2/ghasla-go):** laundry pickup web app, team of five. I was the Product Owner and did the code
- **[SuperMarket](https://github.com/hubailmn/SuperMarket):** store system in Java with five user roles, inventory, cart and sales reports, team of three
- **[SudokuFX](https://github.com/hubailmn/SudokuFX):** Sudoku game in JavaFX, team of three
- **[JavaFX labs](https://github.com/hubailmn/JavaFX-Labs):** smart lamp, student manager, memory game and snake, with Mohammad Al Hubail
- **Java OOP course:** exercises on classes, inheritance, polymorphism and exceptions, with Mohammad Al Hubail
- **[Bank network](https://github.com/mishaalm2/cisco-packet-tracer-labs/tree/main/bank-network):** network for a bank with three buildings, team of five
- **[Lab door access control](https://github.com/mishaalm2/digital-logic-circuits):** digital circuit simplified with Karnaugh maps, team of three
- **RainbowCrack study:** team report on how rainbow tables break password hashes, and how salting stops them
- **Smart home system:** problem description and stakeholders for a home automation proposal, team of six
- **AI speed test:** comparison of seven laptops with Geekbench AI, team of seven
