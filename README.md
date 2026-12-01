# Object-Oriented Programming: PRR Telecom Network

Project for the **Object-Oriented Programming (PO)** course at Instituto Superior Técnico, 2022/2023.

**PRR** is a **Java** application for managing a telecommunications network: clients, their terminals, the communications between them, and the billing that follows. It's built around classic **design patterns** and passes all **118 of the course's public tests**.

## Course Objectives

- Understand the object-oriented paradigm, its advantages, disadvantages and limitations
- Use its core concepts: encapsulation, abstraction, inheritance and polymorphism
- Program in an object-oriented language: Java
- Use design patterns to solve application design and refactoring problems
- Write test cases for applications

## What It Does

- **Clients** register terminals and move between **Normal**, **Gold** and **Platinum** levels based on their usage and balance. Each level has its own tariff plan.
- **Terminals** (basic or fancy) can be idle, busy, silent or off, and can mark other terminals as friends to get discounts.
- **Communications** are text messages, voice calls or video calls (video only on fancy terminals). Each is priced by the sender's tariff plan when it ends.
- **Notifications** tell clients when a terminal they tried to reach becomes available again.
- **Payments and debts** are tracked per communication, terminal and client, along with the network's global balance.
- **Lookups** list clients with or without debts, unused terminals, terminals with a positive balance, and communications to or from a client.
- The whole network can be **imported** from a text file and **saved and loaded** with Java serialization.

## Design

```mermaid
classDiagram
    direction LR
    Network "1" o-- "*" Client
    Network "1" o-- "*" Terminal
    Network "1" o-- "*" Communication
    Client "1" o-- "*" Terminal
    Client *-- Level
    Level <|-- Normal
    Level <|-- Gold
    Level <|-- Platinum
    Level --> BasicTariff
    BasicTariff <|-- NormalPlan
    BasicTariff <|-- GoldPlan
    BasicTariff <|-- PlatPlan
    Terminal <|-- BasicTerminal
    Terminal <|-- FancyTerminal
    Terminal *-- State
    State <|-- Idle
    State <|-- Busy
    State <|-- Silent
    State <|-- Off
    Communication <|-- Text
    Communication <|-- Voice
    Communication <|-- Video
    Communication --> Terminal : sender / receiver
    Client --> NotificationStrategy
    NotificationStrategy <|.. DefaultMethod
```

| Pattern | Where it's used |
|---|---|
| **State** | A terminal's state (idle, busy, silent, off) decides which communications it can send or receive. A client's level (normal, gold, platinum) changes as the client uses the network. |
| **Strategy** | Tariff plans price each communication according to the client's level. Notification delivery is a swappable strategy. |
| **Visitor** | Lookups and listings walk clients, terminals and communications through visitors, with selectors to filter them, so new queries don't touch the core classes. |
| **Command** | Every menu option in the text interface is a separate command class (`DoRegisterClient`, `DoSendTextCommunication`, …). |

The project is split into two layers:
- **`prr-core`**: the domain model and all the logic
- **`prr-app`**: the text menus, built on the course's `po-uilib` interface library, which only talk to the core through `NetworkManager`

## Build and Run

Requires Java. From the repository root:

```bash
mkdir -p classes
javac -d classes $(find po-uilib/src project/prr-core/src project/prr-app/src -name "*.java")

# start with an empty network
java -cp classes prr.app.App

# or import a network from a file
java -cp classes -Dimport=network.import prr.app.App
```

To run the public tests:

```bash
cd prr-tests-ef-daily-202210311903
CLASSPATH=../classes ./runtests.sh
```

## Repository Structure

```
project/
├── prr-core/   # Domain model: network, clients, terminals, communications, tariffs
├── prr-app/    # Text interface: one command class per menu option
└── uml/        # UML class diagrams (hand-drawn, first delivery)
po-uilib/       # User-interface library provided by the course
prr-tests-ef-daily-202210311903/   # Public tests (118 cases)
```

## Authors

- João Fidalgo
- Rodrigo Friães
