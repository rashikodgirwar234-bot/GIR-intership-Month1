#### Name: Rashi Balaji Kodgirwar
#### Student ID: STU-00060
#### Organization: GIR Technologies
#### Internship Domain: DevSecOps

# GIR-internship-month1

## Day 18 – Jenkins Theory

## 1. Introduction to Jenkins

Jenkins is an open-source automation server used in software development. It helps developers automate tasks like building, testing and deploying applications.

During software development, developers make changes to the code regularly. Every time changes are made, the application needs to be built and tested to check whether everything is working properly.

Doing these tasks manually again and again takes time. This is where Jenkins comes into the picture. It helps perform these repetitive tasks automatically.

Jenkins is mainly used in the CI/CD process, which makes software development and delivery easier.

## 2. Why Do We Need Automation?

Before understanding Jenkins, we need to understand why automation is required.

Let's take a simple example of making a wooden doll.

Suppose we have raw wood and want to convert it into a finished wooden doll. We need to perform different steps:

1. Take the raw wood.
2. Cut it into the required shape.
3. Check its strength and quality.
4. Finally, send it to the store for selling.

We cannot directly send raw wood to the store. It has to go through all these steps.

The same concept is followed in software development. We start with source code, build the application, test it and finally deploy it.

### Figure 1: Wooden Doll Example

```mermaid
flowchart LR
    A["Raw Wood<br/>Source"] --> B["Cut into Shape<br/>Build"]
    B --> C["Check Strength<br/>Test"]
    C --> D["Send to Store<br/>Deploy"]
```

**Understanding the example:**

| Wooden Doll Process | Software Development |
|---|---|
| Raw wood | Source code |
| Cutting into shape | Building the application |
| Checking strength | Testing the application |
| Sending to store | Deploying the application |

Just like the wooden doll needs to pass through different stages before reaching the store, software also needs to pass through different stages before reaching users.

Jenkins helps automate these stages and reduces the need to perform everything manually.

## 3. Basic Stages of Software Development

In class, we discussed three important stages of software development:

**1. Build**

In this stage, the source code is converted into an application that can be executed. The required dependencies and files are also processed.

**2. Test**

After building the application, we check whether it is working correctly. Testing helps identify errors and bugs before the application is released.

**3. Deploy**

Once the application passes the required checks, it is deployed to the required environment so that users can access it.

### Figure 2: Software Development Process

```mermaid
flowchart LR
    A["Source Code"] --> B["Build"]
    B --> C["Test"]
    C --> D["Deploy"]
    D --> E["Final Application"]
```

The main goal of these stages is to deliver good-quality software to users.

## 4. Continuous Integration (CI)

CI stands for **Continuous Integration**.

In a software project, multiple developers may work on the same application. Each developer makes changes to different parts of the code.

Instead of waiting until the entire project is completed, developers regularly add their code changes to a shared repository.

These changes can then be automatically built and tested.

For example, when a developer makes changes and pushes the code to GitHub, Jenkins can detect the changes and start the build and testing process.

**Why is CI important?**

- It helps developers integrate code regularly.
- It identifies errors at an early stage.
- It reduces problems when combining code from different developers.
- It helps maintain code quality.
- It reduces repetitive manual work.

In simple words, CI means regularly combining code changes and checking whether the updated application is working properly.

### Figure 3: Continuous Integration Workflow

```mermaid
flowchart TD
    A["Developer writes code"] --> B["Push code to GitHub"]
    B --> C["Jenkins detects changes"]
    C --> D["Build Application"]
    D --> E["Run Tests"]
    E --> F{"Tests Passed?"}
    F -->|Yes| G["Continue to next stage"]
    F -->|No| H["Fix Errors"]
    H --> A
```

## 5. Continuous Delivery (CD)

CD stands for **Continuous Delivery**.

After the application is successfully built and tested, the next step is to prepare it for release.

Continuous Delivery makes sure that the application is always in a condition where it can be deployed to the production environment.

However, the final deployment to production may still require manual approval.

For example, after testing is completed, the application can be moved to a staging environment. The team checks whether everything is working properly. Once approved, it can be released to production.

### Environments in Continuous Delivery

**Testing Environment:** This environment is used to check the application and identify errors.

**Staging Environment:** This environment is similar to the actual production environment. It is used for final checking before release.

**Production Environment:** This is the environment where the actual users access the application.

### Figure 4: Continuous Delivery Process

```mermaid
flowchart TD
    A["Source Code"] --> B["Build"]
    B --> C["Testing Environment"]
    C --> D["Staging Environment"]
    D --> E["Ready for Release"]
    E --> F["Manual Approval"]
    F --> G["Production Environment"]
```

The main idea of Continuous Delivery is to keep the application ready for release, even if the final production deployment requires approval.

## 6. Continuous Deployment

Continuous Deployment is another approach in which the deployment process is automated.

After developers push their code, Jenkins can build the application and run the required tests.

If all the tests pass, the application is automatically deployed to the production environment without waiting for separate manual release approval.

This helps deliver software updates more frequently.

### Figure 5: Continuous Deployment Process

```mermaid
flowchart TD
    A["Source Code"] --> B["Build"]
    B --> C["Run Tests"]
    C --> D{"Tests Passed?"}
    D -->|Yes| E["Automatic Deployment"]
    E --> F["Production Environment"]
    D -->|No| G["Fix Errors"]
    G --> A
```

## 7. Difference Between Continuous Integration, Continuous Delivery and Continuous Deployment

All three concepts are related, but they perform different roles in the software development process.

| Concept | Meaning |
|---|---|
| Continuous Integration (CI) | Regularly integrates code changes and automatically builds and tests them. |
| Continuous Delivery (CD) | Keeps the application ready for release, with production deployment potentially requiring manual approval. |
| Continuous Deployment (CD) | Automatically deploys changes to production after successful checks. |

The main difference is how far the automation goes in the software delivery process.

## 8. How Jenkins Helps in CI/CD

Jenkins connects different stages of software development and helps automate them.

For example, when a developer pushes updated code to a GitHub repository, Jenkins can start the configured process.

It can build the application, execute test cases and proceed with deployment based on the pipeline configuration.

This makes the complete process easier to manage and reduces manual effort.

### Figure 6: Overall Jenkins CI/CD Workflow

```mermaid
flowchart TD
    A["Developer"] --> B["GitHub Repository"]
    B --> C["Jenkins"]
    C --> D["Build"]
    D --> E["Test"]
    E --> F{"Build and Tests Successful?"}
    F -->|No| G["Notify Developer"]
    F -->|Yes| H["Prepare for Release"]
    H --> I["Deploy to Production"]
    I --> J["Application Available to Users"]
```

## 9. What I Learned in Day 1

In my first Jenkins class, I learned the basic concepts of Jenkins and why automation is important in software development.

The important things I understood are:

- Jenkins is an open-source automation server.
- Jenkins helps automate the build, test and deployment processes.
- Automation reduces repetitive manual work.
- CI is used to integrate and test code changes regularly.
- Continuous Delivery keeps an application ready for release.
- Continuous Deployment automatically releases successfully tested changes.
- Testing before deployment helps improve application quality.

## 10. Conclusion

This class helped me understand the basic idea behind Jenkins and its role in DevOps. I learned that software development is not only about writing code. The application also needs to be built, tested and deployed properly.

I also understood the importance of CI/CD and how automation helps make the software delivery process faster and more reliable.

This is the foundation for learning Jenkins practically and understanding how it is used in real-world projects.
