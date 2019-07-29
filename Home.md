# 1 Introduction

This Wiki is a guide into my personal workbook that is meant to achieve Scalbility attribute in SaaS that are developed as MVP. Moreover the Wiki also aims to achieve other architectural attributes described by standards accepted by software engineering community [1]. For instance, "Modifiability", "Security", "Performance" and "Availability".

## 1.1 Model

The discussion here follows a standard model of computing. The model is useful because any project that has multiple functional areas, goes out of the realm of comprehension pretty quickly if not documented and understood in adherence to a simplified model. The model we use is an abstraction known widely as a Unix File System. A Unix file system describes the abstraction with which any simple or complex application running on a single computer should be structured. The same Unix filesystem model can describe a multi-user multi-functional application running on a hybrid cloud.

Note: [Unix Filesystem abstraction](http://homepages.uc.edu/~thomam/Intro_Unix_Text/File_System.html)

## 1.2 Quantitative Analysis

The quality of a SaaS system can be quantified with the help of attributes that are adopted as a standard by practising software engineers. Standard quality attributes describe how a software system would evolve from a MVP into a scalable software solution that serves the business purpose. One of the primary quality attributes of a system is its "Modifiability". Like all other attributes Modifiability is achieved with a bunch of tactics, which are the result of discovery by professional software engineers with their multiple years of experience.

# 2 State

[Core library: ETCD](https://www.redhat.com/en/blog/red-hat-contributes-etcd-cornerstone-kubernetes-cloud-native-computing-foundation). ETCD, is a key-value store that holds the shared state of the system. This state is a many-to-many relationship object that is shared among microservices that have high cohesion. The shared state is meant to increase coupling among modules that work together to maintain the state object of the overall system. 

# 2.1 Designing State of SaaS

At the most abstract level we will follow ["Unix File System"](http://homepages.uc.edu/~thomam/Intro_Unix_Text/File_System.html) model. So, SaaS's middleware state would look like:

![SaaS State Top Level Abstraction](http://homepages.uc.edu/~thomam/Intro_Unix_Text/Images/unix_file_system.png)

# 2.2 Communication of State and Sub-State among the modules

Modules communicate among themselves to exchange information in order to collaborate on the state. The communication model must be designed in such a manner that it is backward compatible and extensible with ease.

The communication among the modules adheres to an interface that is modeled like XML. For instance JSON or Protocol Buffers. We will be using Proto3, which allows for auto generation of code in golang.

[Proto3](https://developers.google.com/protocol-buffers/docs/proto3)


# 3 Modifiability

The current focus is to achieve Modifiability in the Design of Stateful Service. A stateful service can be seen as a manager service for a collection of services that are designed to influence modification and use of the state of the system.

Unlike Stateless services Stateful service needs to take Modifiability more seriously. This is true because a business aims to exponentially evolve the state of a business. The exponential evolution of state with minimal friction requires carefully designed constraints and provisions into a system.

## 3.1 Tactics to achieve "Modifiability" of system.

![Tactics to achieve Modifiability](https://image.slidesharecdn.com/sap3chapter7-140630124448-phpapp02/95/software-architecture-in-practice-chapter-7-8-638.jpg?cb=1404133011)

Following tactics must be understood for why they are needed and what do they accomplish.

- Split Module : It the module has a lot of responsibility, then divide it among multiple modules.
- Increase Semantic Coherence : This is driven by business functions.
- Encapsulate : Provide an explicit interface; API.
- Use an intermediary : To break dependency between two modules A and B, introduce an intermediary between A and B. 
- Restrict Dependencies : Restrict a modules visibility. A Singleton pattern can be put to use to achieve this. Layered architecture is an example of this.
- Refactor
- Abstract Common Services
- Defer binding

---
**NOTE**

Modifiability revolves around Module.
Objective is to minimize coupling and increase cohesion. 

2a. Cohesion. Cohesion is about "Unity of Purpose".

**Tactic to improve cohesion:** Remove responsibilities that are unaffected by anticipated change. Things that do not change must be kept separately from the things that change. Common aspects of modules must be moved up in abstraction hierarchy.


2b. Coupling. Coupling is the probability that change in one module would lead to a change in other modules.

**Tactic to reduce coupling:** If module A and B have high coupling, then place intermediaries of different sort between A and B

---

# References

[1]L. Bass, P. Clements, and R. Kazman, Software Architecture in Practice, 3rd ed. Addison-Wesley Professional, 2012. 
