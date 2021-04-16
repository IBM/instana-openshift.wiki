# Title

Integrate Instana with a Microservice Application on OpenShift

# Quick Links

https://github.com/IBM/instana-openshift

# Technologies

* Instana
* OpenShift
* Microservices

# Summary

In this code pattern, we will integrate Instana with a polyglot microservice travel application on OpenShift. Instana is a fully automated Enterprise Observability solution, with infrastructure monitoring and Application Performance Management (APM), designed specifically for the challenges of managing microservice and cloud-native applications. We will generate traffic to the application using Puppeteer and analyze the traffic on the Instana dashboard. The travel application used in this code pattern is a part of the Bee Travels project that focuses on some of the first version services of the application. The services included in this code pattern are:
* Destination v1 (Node.js)
* Car Rental v1 (Node.js)
* Hotel v1 (Python)
* Currency Exchange (Node.js)
* UI (Node.js/React)

# Description

Bee Travels is a polyglot demo microservice application that is created to demonstrate key capabilities of Kubernetes, OpenShift, Istio, Knative, and many other cloud-native technologies.

Bee Travels uses best practices in the software development lifecycle and wildly used open source technologies. This application encompasses the full developer life cycle experience and is also written in recommended coding languages.

With Bee Travels being a microservice application, it has services that depend on one another as well as the application depending on various cloud-native technologies. This is where Instana comes into play. Instana is a fully automated Enterprise Observability solution, with infrastructure monitoring and Application Performance Management (APM) solution designed specifically for the challenges of managing microservice and cloud-native applications. Instana ingests observability metrics, traces every request, and profiles every process automatically. Instana breaks through your application environment complexity to show how everything fits together in context. This can help in visualizing how your application components work together as well as debugging errors in your application.

# Flow

![](https://github.com/IBM/instana-openshift/blob/main/img/architecture.png)

1. The Puppeteer script generates traffic to the Bee Travels application running in the OpenShift cluster.
2. The Instana code in each service of the Bee Travels application sends data about each respective service to the Instana Agent in the OpenShift cluster.
3. The Instana Agent sends that data to your account on Instana where you can analyze/monitor the Bee Travels microservices through the Instana dashboard.

# Instructions 

In this code pattern we will do the following:

1. Install required prerequisites for completing the code pattern
2. Fork the repo
3. Integrate Instana into the Bee Travels application's code
4. Deploy the application to OpenShift and create an instance of an Instana Agent
5. Generate traffic using Pupeteer and analyze the traffic with Instana