# Restaurant Ordering System

**A Java console project modeling restaurant orders with object-oriented design patterns.** The code separates products, order items, payments, discounts, notifications, and an in-memory repository into focused packages.

[Run locally](#run-locally) · [Example](#example) · [Design overview](#design-overview)

## What this project demonstrates

- Order, product, user, and order-item domain models.
- A generic in-memory repository with lookup, existence checks, deletion, and counting.
- A builder for constructing orders.
- Discount strategies and factories for selecting discounts and payment methods.
- Payment and notification abstractions with concrete implementations.
- Quantity and stock validation using domain exceptions.

The current entry point is a console demonstration. It creates sample products and orders, then exercises repository operations. There is no web server, REST API, GUI, or database setup in this project.

## Requirements

- JDK **21**, matching the compiler configuration in [`pom.xml`](pom.xml).
- Maven and Git.

## Run locally

```bash
git clone https://github.com/omarsaidkamel/restaurant-ordering-system.git
cd restaurant-ordering-system
mvn clean compile
java -cp target/classes com.restaurant.Main
```

Run these commands from the repository root. The project does not include a Maven wrapper or an executable-JAR configuration, so the classpath command above starts the declared main class directly.

## Example

[`Main.java`](src/main/java/com/restaurant/Main.java) creates a sample user, four products, and three orders. It then finds product `2`, checks for product `10`, and deletes product `3`.

The corresponding print statements are expected to include:

```text
Product found: Pizza
Product with id 10 exists: false
Product deleted successfully
```

This excerpt is derived from the source, rather than captured from a verified runtime session. The demo data is held in memory and is recreated each time the process starts.

To explore the design, start with `Main.java`, change one sample product or order quantity, and follow the relevant domain classes. `OrderService` contains stock-checking behavior; `Main` does not invoke every service or pattern in the project.

## Design overview

| Package | Responsibility |
| --- | --- |
| [`entity`](src/main/java/com/restaurant/entity/) | Domain objects and identity contracts |
| [`repository`](src/main/java/com/restaurant/repository/) | Generic in-memory storage |
| [`builder`](src/main/java/com/restaurant/builder/) | Order construction |
| [`discount`](src/main/java/com/restaurant/discount/) | Fixed, percentage, and no-discount strategies |
| [`factory`](src/main/java/com/restaurant/factory/) | Discount and payment selection |
| [`payment`](src/main/java/com/restaurant/payment/) | Cash, card, and wallet abstractions |
| [`notification`](src/main/java/com/restaurant/notification/) | App, email, and SMS notification classes |
| [`service`](src/main/java/com/restaurant/service/) | Order, payment, and notification coordination |
| [`exception`](src/main/java/com/restaurant/exception/) | Quantity, stock, and order errors |

Payment and notification classes illustrate the domain design; they should not be interpreted as integrations with live payment gateways, email providers, or SMS services.

## Verification and next steps

The setup and example were reviewed against the Maven file and Java source. No runtime or automated-test result is claimed for this documentation update.

Useful next additions are unit tests for repository operations, stock boundaries, and discount calculations, followed by a repeatable integration example that exercises the services together.

No UI screenshots are included because this is a console application.
