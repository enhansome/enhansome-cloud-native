# Awesome Cloud Native with stars

> A curated list of open-source cloud native tools, software, and tutorials.

Cloud Native is a behavior and design philosophy. At its essence, any behavior or approach that improves resource utilization and application delivery efficiency in the cloud is called Cloud Native.

## Table of Contents

* [AI & Machine Learning Platforms](#ai--machine-learning-platforms)
* [API Design & Documentation](#api-design--documentation)
* [API Gateways & Proxies](#api-gateways--proxies)
* [Build & Packaging Automation](#build--packaging-automation)
* [Cluster Provisioning & Lifecycle](#cluster-provisioning--lifecycle)
* [Configuration & Policy Automation](#configuration--policy-automation)
* [Continuous Delivery & GitOps](#continuous-delivery--gitops)
* [Cost & Governance](#cost--governance)
* [Dashboards & Portals](#dashboards--portals)
* [Data Processing & Analytics](#data-processing--analytics)
* [Data Protection & Backup](#data-protection--backup)
* [Databases](#databases)
* [Developer Workspaces & Productivity](#developer-workspaces--productivity)
* [Diagnostics & Troubleshooting](#diagnostics--troubleshooting)
* [Edge & IoT](#edge--iot)
* [Kubernetes Operators](#kubernetes-operators)
* [Load Balancing & Ingress](#load-balancing--ingress)
* [Logging](#logging)
* [Networking & Connectivity](#networking--connectivity)
* [Networking Utilities](#networking-utilities)
* [Observability & Monitoring](#observability--monitoring)
* [Reliability & Chaos Engineering](#reliability--chaos-engineering)
* [RPC Frameworks](#rpc-frameworks)
* [Runtimes & Platforms](#runtimes--platforms)
* [Security & Compliance](#security--compliance)
* [Serverless Platforms](#serverless-platforms)
* [Service Discovery & Registry](#service-discovery--registry)
* [Service Mesh](#service-mesh)
* [Storage & Data Management](#storage--data-management)
* [Streaming & Messaging](#streaming--messaging)
* [Testing & Conformance](#testing--conformance)
* [Tracing & Profiling](#tracing--profiling)
* [Tutorials & Learning](#tutorials--learning)
* [Workload Orchestration & Scheduling](#workload-orchestration--scheduling)

## AI & Machine Learning Platforms

* [tensorflow](https://github.com/tensorflow/tensorflow) ⭐ 201,959 | 🐛 3,455 | 🌐 C++ | 📅 2026-12-02 - Computation using data flow graphs for scalable machine learning.
* [pytorch](https://github.com/pytorch/pytorch) ⭐ 105,891 | 🐛 18,834 | 🌐 Python | 📅 2026-12-02 - Tensors and Dynamic neural networks in Python with strong GPU acceleration.
* [keras](https://github.com/keras-team/keras) ⭐ 64,459 | 🐛 348 | 🌐 Python | 📅 2026-12-01 - Keras is a high-level neural networks API, written in Python and capable of running on top of TensorFlow, CNTK, or Theano.
* [paddlepaddle](https://github.com/PaddlePaddle/Paddle) ⭐ 24,153 | 🐛 1,493 | 🌐 C++ | 📅 2026-12-02 - PArallel Distributed Deep LEarning: Machine Learning Framework from Industrial Practice, providing high-performance single-machine, distributed training and cross-platform deployment for deep learning and machine learning.
* [jina](https://github.com/jina-ai/jina) ⭐ 21,852 | 🐛 25 | 🌐 Python | 📅 2025-03-24 - Cloud-native neural search framework for 𝙖𝙣𝙮 kind of data.
* [kubeflow](https://github.com/kubeflow/kubeflow) ⭐ 15,985 | 🐛 1 | 📅 2026-09-30 - Machine Learning Toolkit for Kubernetes.
* [predictionio](https://github.com/apache/predictionio) ⚠️ Archived - PredictionIO, a machine learning server for developers and ML engineers.
* [allennlp](https://github.com/allenai/allennlp) ⚠️ Archived - An open-source NLP research library, built on PyTorch.
* [caffe2](https://github.com/facebookarchive/caffe2) ⚠️ Archived - Caffe2 is a lightweight, modular, and scalable deep learning framework.
* [h2o-3](https://github.com/h2oai/h2o-3) ⭐ 7,534 | 🐛 2,857 | 🌐 Jupyter Notebook | 📅 2026-11-11 - Open Source Fast Scalable Machine Learning API For Smarter Applications (Deep Learning, Gradient Boosting, Random Forest, Generalized Linear Modeling (Logistic Regression, Elastic Net), K-Means, PCA, Stacked Ensembles.)
* [kserve](https://github.com/kserve/kserve) ⭐ 6,290 | 🐛 348 | 🌐 Go | 📅 2026-12-02 - Standardized Serverless ML Inference Platform on Kubernetes.
* [leaf](https://github.com/autumnai/leaf) ⭐ 5,539 | 🐛 32 | 🌐 Rust | 📅 2024-03-20 - Open Machine Intelligence Framework for Hackers. (GPU/CPU).
* [seldon-core](https://github.com/SeldonIO/seldon-core) ⭐ 4,785 | 🐛 395 | 🌐 Go | 📅 2026-03-23 - A framework to deploy, manage and scale your production machine learning to thousands of models.
* [elasticdl](https://github.com/sql-machine-learning/elasticdl) ⭐ 742 | 🐛 89 | 🌐 Python | 📅 2024-01-26 - Kubernetes-native Deep Learning Framework.
* [kubedl](https://github.com/kubedl-io/kubedl) ⭐ 533 | 🐛 62 | 🌐 Go | 📅 2024-03-04 - Run your deep learning workloads on Kubernetes more easily and efficiently.
* [vivacious-cli](https://github.com/Viavcious-cloud/vivacious-cli) ⭐ 1 | 🐛 2 | 🌐 TypeScript | 📅 2026-09-29 - Preflight CUDA memory validation and unified multi-cloud GPU orchestrator for cloud-native model training.

[↑ Back to top](#table-of-contents)

## Data Processing & Analytics

* [pachyderm](https://github.com/pachyderm/pachyderm) ⭐ 6,311 | 🐛 939 | 🌐 Go | 📅 2025-02-03 - Reproducible Data Science at Scale!
* [sqlflow](https://github.com/sql-machine-learning/sqlflow) ⭐ 5,184 | 🐛 250 | 🌐 Go | 📅 2024-04-18 - Brings SQL and AI together.
* [fast-data-dev](https://github.com/lensesio/fast-data-dev) ⭐ 2,077 | 🐛 83 | 🌐 Shell | 📅 2026-09-10 - Kafka Docker for development. Kafka, Zookeeper, Schema Registry, Kafka-Connect, Landoop Tools, 20+ connectors.
* [wallaroo](https://github.com/WallarooLabs/wallaroo) ⭐ 1,485 | 🐛 352 | 🌐 Pony | 📅 2026-09-03 - Ultrafast and elastic data processing.
* [v6d](https://github.com/alibaba/v6d) ⭐ 970 | 🐛 127 | 🌐 C++ | 📅 2026-01-22 - vineyard (v6d), an in-memory immutable data manager.
* [spark](https://github.com/apache-spark-on-k8s/spark) ⚠️ Archived - Apache Spark enhanced with native Kubernetes scheduler back-end.
* [spark-on-kubernetes-helm](https://github.com/jahstreet/spark-on-kubernetes-helm) ⭐ 200 | 🐛 21 | 🌐 Mustache | 📅 2022-10-20 - Spark on Kubernetes infrastructure Helm charts repo.

[↑ Back to top](#table-of-contents)

## API Gateways & Proxies

* [litellm](https://github.com/BerriAI/litellm) ⭐ 64,314 | 🐛 5,774 | 🌐 Python | 📅 2026-12-02 - Python SDK, Proxy Server (LLM Gateway) to call 100+ LLM APIs in OpenAI format - \[Bedrock, Azure, OpenAI, VertexAI, Cohere, Anthropic, Sagemaker, HuggingFace, Replicate, Groq].
* [kong](https://github.com/Kong/kong) ⭐ 44,436 | 🐛 237 | 🌐 Lua | 📅 2026-11-23 - The Microservice API Gateway.
* [apisix](https://github.com/apache/apisix) ⭐ 17,393 | 🐛 265 | 🌐 Lua | 📅 2026-12-02 - The Cloud-Native API Gateway.
* [tyk](https://github.com/TykTechnologies/tyk) ⭐ 10,910 | 🐛 528 | 🌐 Go | 📅 2026-12-02 - Tyk Open Source API Gateway written in Go, supporting REST, GraphQL, TCP and gRPC protocols.
* [higress](https://github.com/alibaba/higress) ⭐ 9,906 | 🐛 1,497 | 🌐 Go | 📅 2026-12-02 - Next-generation Cloud Native Gateway.
* [ocelot](https://github.com/ThreeMammals/Ocelot) ⭐ 8,722 | 🐛 63 | 🌐 C# | 📅 2026-11-23 - .NET core API Gateway.
* [lura](https://github.com/luraproject/lura) ⭐ 6,808 | 🐛 15 | 🌐 Go | 📅 2026-12-02 - Ultra performant API Gateway with middlewares. A project hosted at The Linux Foundation.
* [easegress](https://github.com/megaease/easegress) ⭐ 5,870 | 🐛 11 | 🌐 Go | 📅 2026-11-05 - A Cloud Native traffic orchestration system.
* [emissary-gateway](https://github.com/emissary-ingress/emissary) ⭐ 4,529 | 🐛 415 | 🌐 Python | 📅 2026-12-02 - Open source Kubernetes-native API gateway for microservices built on the Envoy Proxy.
* [gateway](https://github.com/envoyproxy/gateway) ⭐ 3,186 | 🐛 803 | 🌐 Go | 📅 2026-12-02 - Manages Envoy Proxy as a standalone or Kubernetes-based application gateway.
* [express-gateway](https://github.com/ExpressGateway/express-gateway) ⭐ 3,025 | 🐛 82 | 🌐 JavaScript | 📅 2024-05-14 - A microservices API Gateway built on top of ExpressJS.
* [orange](https://github.com/orlabs/orange) ⭐ 2,302 | 🐛 77 | 🌐 Lua | 📅 2023-08-25 - OpenResty/Nginx Gateway for API Monitoring and Management.
* [bricksllm](https://github.com/bricks-cloud/BricksLLM) ⭐ 1,232 | 🐛 22 | 🌐 Go | 📅 2025-01-05 - Enterprise-grade API gateway that helps you monitor and impose cost or rate limits per API key. Get fine-grained access control and monitoring per user, application, or environment. Supports OpenAI, Azure OpenAI, Anthropic, vLLM, and open-source LLMs.
* [nginx-gateway-fabric](https://github.com/nginxinc/nginx-gateway-fabric) ⭐ 1,203 | 🐛 129 | 🌐 Go | 📅 2026-12-02 - NGINX Gateway Fabric provides an implementation for the Gateway API using NGINX as the data plane.
* [haproxy-ingress](https://github.com/jcmoraisjr/haproxy-ingress) ⭐ 1,181 | 🐛 84 | 🌐 Go | 📅 2026-11-30 - HaProxy Ingress.
* [hango-gateway](https://github.com/hango-io/hango-gateway) ⭐ 457 | 🐛 18 | 🌐 Python | 📅 2023-12-14 - Hango API Gateway, build on Envoy & Istio.
* [batch-processing-gateway](https://github.com/apple/batch-processing-gateway) ⚠️ Archived - The gateway component to make Spark on K8s much easier for Spark users.
* [gloo](https://github.com/solo-io/gloo) ⭐ 173 | 🐛 1,816 | 🌐 Go | 📅 2026-12-02 - The Feature-rich, Kubernetes-native, Next-Generation API Gateway Built on Envoy.
* [alb](https://github.com/alauda/alb) ⭐ 69 | 🐛 0 | 🌐 Go | 📅 2026-11-12 - ALB (Another Load Balancer) is a Kubernetes Gateway powered by OpenResty with years of production experience from Alauda.
* [sbproxy](https://github.com/soapbucket/sbproxy) - Single-binary AI gateway and reverse proxy with 103+ LLM providers, cost-based routing, rate limiting, and declarative YAML configuration.

[↑ Back to top](#table-of-contents)

## Continuous Delivery & GitOps

* [terraform](https://github.com/hashicorp/terraform) ⭐ 50,452 | 🐛 1,938 | 🌐 Go | 📅 2026-12-01 - Terraform is a tool for building, changing, and combining infrastructure safely and efficiently.
* [drone](https://github.com/drone/drone) ⭐ 39,011 | 🐛 135 | 🌐 Go | 📅 2026-12-02 - Drone is a Continuous Delivery platform built on Docker, written in Go.
* [opentofu](https://github.com/opentofu/opentofu) ⭐ 31,060 | 🐛 388 | 🌐 Go | 📅 2026-12-02 - OpenTofu lets you declaratively manage your cloud infrastructure.
* [helm](https://github.com/helm/helm) ⭐ 30,551 | 🐛 525 | 🌐 Go | 📅 2026-12-01 - The Kubernetes Package Manager.
* [jenkins](https://github.com/jenkinsci/jenkins) ⭐ 26,844 | 🐛 3,624 | 🌐 Java | 📅 2026-12-02 - Jenkins automation server.
* [pulumi](https://github.com/pulumi/pulumi) ⭐ 25,974 | 🐛 2,535 | 🌐 Go | 📅 2026-12-02 - A multi-language, multi-cloud development platform -- your code, your cloud, your team.
* [argo-cd](https://github.com/argoproj/argo-cd/) ⭐ 24,736 | 🐛 4,529 | 🌐 Go | 📅 2026-12-02 - Declarative continuous deployment for Kubernetes.
* [argo](https://github.com/argoproj/argo) ⭐ 17,133 | 🐛 1,411 | 🌐 Go | 📅 2026-12-02 - Get stuff done with container-native workflows for Kubernetes.
* [dagger](https://github.com/dagger/dagger) ⭐ 16,665 | 🐛 303 | 🌐 Go | 📅 2026-12-02 - A programmable CI/CD engine that runs your pipelines in containers.
* [skaffold](https://github.com/GoogleContainerTools/skaffold) ⭐ 15,925 | 🐛 924 | 🌐 Go | 📅 2026-11-23 - Easy and Repeatable Kubernetes Development.
* [kaniko](https://github.com/GoogleContainerTools/kaniko) ⚠️ Archived - Build Container Images In Kubernetes.
* [jib](https://github.com/GoogleContainerTools/jib) ⭐ 14,458 | 🐛 260 | 🌐 Java | 📅 2026-12-01 - Build container images for your Java applications.
* [meshery](https://github.com/meshery/meshery) ⭐ 12,392 | 🐛 2,892 | 🌐 Go | 📅 2026-12-02 - A open source cloud native manager that enables the design and management of all Kubernetes-based infrastructure and applications (multi-cloud).
* [crossplane](https://github.com/crossplane/crossplane) ⭐ 12,292 | 🐛 200 | 🌐 Go | 📅 2026-12-02 - An Open Source Multicloud Control Plane.
* [kustomize](https://github.com/kubernetes-sigs/kustomize) ⭐ 12,224 | 🐛 204 | 🌐 Go | 📅 2026-12-01 - Customization of kubernetes YAML configurations.
* [kompose](https://github.com/kubernetes/kompose) ⭐ 10,654 | 🐛 18 | 🌐 Go | 📅 2026-11-24 - Go from Docker Compose to Kubernetes.
* [tilt](https://github.com/tilt-dev/tilt) ⭐ 10,156 | 🐛 513 | 🌐 Go | 📅 2026-12-01 - A multi-service dev environment for teams on Kubernetes.
* [spinnaker](https://github.com/spinnaker/spinnaker) ⭐ 9,820 | 🐛 135 | 🌐 Java | 📅 2026-12-02 - Spinnaker is an open source, multi-cloud continuous delivery platform for releasing software changes with high velocity and confidence.
* [pipeline](https://github.com/tektoncd/pipeline) ⭐ 9,120 | 🐛 573 | 🌐 Go | 📅 2026-12-01 - A cloud-native Pipeline resource.
* [ko](https://github.com/ko-build/ko) ⭐ 8,597 | 🐛 61 | 🌐 Go | 📅 2026-12-02 - Build and deploy Go applications on Kubernetes.
* [woodpecker](https://github.com/laszlocph/woodpecker) ⭐ 8,313 | 🐛 381 | 🌐 Go | 📅 2026-12-02 - Fork of drone.io v0.8 since drone is not fully opensource anymore.
* [spec](https://github.com/score-spec/spec) ⭐ 8,107 | 🐛 13 | 🌐 Makefile | 📅 2026-09-07 - The score specification file.
* [kubevela](https://github.com/oam-dev/kubevela) ⭐ 7,934 | 🐛 180 | 🌐 Go | 📅 2026-12-02 - Make shipping applications more enjoyable.
* [jsonnet](https://github.com/google/jsonnet) ⭐ 7,606 | 🐛 228 | 🌐 Jsonnet | 📅 2026-03-30 - Jsonnet - The data templating language.
* [flux](https://github.com/fluxcd/flux) ⚠️ Archived - A tool for turning container images into running Kubernetes services.
* [helm-dashboard](https://github.com/komodorio/helm-dashboard) ⭐ 5,867 | 🐛 13 | 🌐 TypeScript | 📅 2026-12-01 - The missing UI for Helm - visualize your releases.
* [devtron](https://github.com/devtron-labs/devtron) ⭐ 5,648 | 🐛 796 | 🌐 Go | 📅 2026-12-02 - Software Delivery Workflow For Kubernetes
* [flagger](https://github.com/weaveworks/flagger) ⭐ 5,441 | 🐛 418 | 🌐 Go | 📅 2026-11-16 - Progressive delivery Kubernetes operator (Canary, A/B Testing and Blue/Green deployments) .
* [wing](https://github.com/winglang/wing) ⭐ 5,405 | 🐛 880 | 🌐 TypeScript | 📅 2026-10-07 - A cloud-oriented programming language that allows developers to build distributed systems, leveraging cloud services as first-class citizens.
* [kubeapps](https://github.com/kubeapps/kubeapps) ⚠️ Archived - A web-based UI for deploying and managing applications in Kubernetes clusters.
* [cdk8s](https://github.com/awslabs/cdk8s) ⭐ 4,859 | 🐛 69 | 🌐 JavaScript | 📅 2026-12-02 - Define Kubernetes native apps and abstractions using object-oriented programming.
* [cds](https://github.com/ovh/cds) ⭐ 4,845 | 🐛 168 | 🌐 Go | 📅 2026-12-02 - Enterprise-Grade Continuous Delivery & DevOps Automation Open Source Platform.
* [werf](https://github.com/werf/werf) ⭐ 4,739 | 🐛 17 | 🌐 Go | 📅 2026-12-01 - The CLI tool gluing Git, Docker, Helm, and Kubernetes with any CI system to implement CI/CD and Giterminism.
* [waypoint](https://github.com/hashicorp/waypoint) ⚠️ Archived - A tool to build, deploy, and release any application on any platform.
* [jx](https://github.com/jenkins-x/jx) ⭐ 4,693 | 🐛 145 | 🌐 Go | 📅 2026-11-30 - A command line tool for installing and working with Jenkins X.
* [arkade](https://github.com/alexellis/arkade) ⭐ 4,632 | 🐛 19 | 🌐 Go | 📅 2026-11-17 - Kubernetes apps for developers.
* [helmfile](https://github.com/roboll/helmfile) ⭐ 4,032 | 🐛 525 | 🌐 Go | 📅 2023-04-27 - Deploy Kubernetes Helm Charts.
* [ballerina-lang](https://github.com/ballerina-platform/ballerina-lang) ⭐ 3,879 | 🐛 1,749 | 🌐 Ballerina | 📅 2026-12-02 - Ballerina is a new programming language for integration built on a sequence diagram metaphor.
* [spegel](https://github.com/spegel-org/spegel) ⭐ 3,845 | 🐛 27 | 🌐 Go | 📅 2026-11-30 - Stateless cluster local OCI registry mirror.
* [gitkube](https://github.com/hasura/gitkube) ⭐ 3,843 | 🐛 44 | 🌐 Go | 📅 2023-08-31 - Gitkube: Build and deploy docker images to Kubernetes using git push.
* [kargo](https://github.com/akuity/kargo) ⭐ 3,822 | 🐛 266 | 🌐 Go | 📅 2026-12-02 - Application lifecycle orchestration.
* [hygieia](https://github.com/Hygieia/Hygieia) ⚠️ Archived - CapitalOne DevOps Dashboard.
* [argo-rollouts](https://github.com/argoproj/argo-rollouts) ⭐ 3,633 | 🐛 699 | 🌐 Go | 📅 2026-12-02 - Progressive delivery controller for blue-green, canary, and experiments on Kubernetes.
* [garden](https://github.com/garden-io/garden) ⭐ 3,625 | 🐛 248 | 🌐 TypeScript | 📅 2026-08-24 - Development orchestrator for Kubernetes, containers and serverless functions.
* [zadig](https://github.com/koderover/zadig) ⭐ 3,289 | 🐛 44 | 🌐 Go | 📅 2026-12-02 - Zadig is a cloud native, distributed, developer-oriented continuous delivery product.
* [spec](https://github.com/oam-dev/spec) ⭐ 3,184 | 🐛 112 | 📅 2026-11-13 - The Open Application Model specification.
* [cue](https://github.com/cuelang/cue) ⚠️ Archived - Validate and define text-based and dynamic configuration.
* [erda](https://github.com/erda-project/erda) ⭐ 2,753 | 🐛 5 | 🌐 Go | 📅 2026-11-26 - An enterprise-grade application building, deploying, monitoring platform (An iPaaS).
* [binderhub](https://github.com/jupyterhub/binderhub) ⭐ 2,674 | 🐛 266 | 🌐 Python | 📅 2026-12-01 - Run your code in the cloud, with technology so advanced, it feels like magic!
* [source-to-image](https://github.com/openshift/source-to-image) ⭐ 2,542 | 🐛 19 | 🌐 Go | 📅 2026-12-02 - A tool for building/building artifacts from source and injecting into docker images.
* [kcl](https://github.com/kcl-lang/kcl) ⭐ 2,452 | 🐛 14 | 🌐 Rust | 📅 2026-11-24 - KCL is a constraint-based record & functional language mainly used in configuration and policy scenarios. (CNCF Sandbox Project).
* [hub](https://github.com/artifacthub/hub) ⭐ 2,120 | 🐛 34 | 🌐 TypeScript | 📅 2026-12-02 - Find, install and publish Cloud Native packages
* [sealer](https://github.com/alibaba/sealer) ⭐ 2,086 | 🐛 227 | 🌐 Go | 📅 2025-06-03 - Seal your applications all dependencies and kubernetes into CloudImage! Build Deliver and Run user-defined clusters in one command.
* [timoni](https://github.com/stefanprodan/timoni) ⭐ 2,029 | 🐛 34 | 🌐 Go | 📅 2026-12-02 - Timoni is a package manager for Kubernetes, powered by CUE and inspired by Helm.
* [cloudbase-framework](https://github.com/Tencent/cloudbase-framework) ⚠️ Archived - 🚀 A front-end and back-end integrated deployment tool 🔥 One-click deploy to serverless architecture.
* [kpt](https://github.com/GoogleContainerTools/kpt) ⭐ 1,913 | 🐛 286 | 🌐 Go | 📅 2026-11-30 - Kpt is a toolkit to help you manage, manipulate, customize, and apply Kubernetes Resource configuration data files.
* [keptn](https://github.com/keptn/keptn) ⚠️ Archived - Keptn is a control-plane for continuous delivery and operations enable cloud-native applications to run autonomously.
* [fabric8](https://github.com/fabric8io/fabric8) ⚠️ Archived - fabric8 is an open source microservices platform based on Docker, Kubernetes and Jenkins.
* [radius](https://github.com/radius-project/radius) ⭐ 1,675 | 🐛 399 | 🌐 Go | 📅 2026-12-02 - Radius is a cloud-native, portable application platform that makes app development easier for teams building cloud-native apps.
* [lastbackend](https://github.com/lastbackend/lastbackend) ⭐ 1,655 | 🐛 9 | 🌐 Go | 📅 2023-07-19 - Container orchestration with CI\&CD, cli and amazing UI.
* [pipeline](https://github.com/banzaicloud/pipeline) ⭐ 1,499 | 🐛 128 | 🌐 Go | 📅 2023-11-24 - REST API to provision or reuse managed Kubernetes clusters in the cloud and deploy cloud native apps.
* [helmsman](https://github.com/Praqma/helmsman) ⭐ 1,496 | 🐛 0 | 🌐 Go | 📅 2026-12-01 - Helm Charts as Code.
* [tenv](https://github.com/tofuutils/tenv) ⭐ 1,476 | 🐛 50 | 🌐 Go | 📅 2026-11-30 - OpenTofu / Terraform / Terragrunt and Atmos version manager.
* [krane](https://github.com/Shopify/krane) ⭐ 1,419 | 🐛 71 | 🌐 Ruby | 📅 2026-11-25 - A command-line tool that helps you ship changes to a Kubernetes namespace and understand the result.
* [habitus](https://github.com/cloud66-oss/habitus) ⭐ 1,400 | 🐛 8 | 🌐 Go | 📅 2020-02-05 - A build flow tool for Docker.
* [pipecd](https://github.com/pipe-cd/pipecd) ⭐ 1,376 | 🐛 268 | 🌐 Go | 📅 2026-12-02 - The One CD for All {applications, platforms, operations} - Complete and unified CD to deploy any application to any platform
* [monday](https://github.com/eko/monday) ⭐ 1,373 | 🐛 1 | 🌐 Go | 📅 2026-11-30 - A dev tool for microservice developers that run local applications and/or forward some others from Kubernetes or over SSH.
* [kusion](https://github.com/KusionStack/kusion) ⭐ 1,322 | 🐛 59 | 🌐 Go | 📅 2026-10-30 - A compile-to-cloud technology stack with tool chains and engine.
* [kenyata](https://github.com/spinnaker/kayenta) ⚠️ Archived - Automated Canary Service.
* [klotho](https://github.com/klothoplatform/klotho) ⭐ 1,144 | 🐛 170 | 🌐 Go | 📅 2026-01-21 - Write AWS applications at lightning speed.
* [kapp](https://github.com/carvel-dev/kapp) ⭐ 1,103 | 🐛 126 | 🌐 Go | 📅 2026-11-30 - kapp is a simple deployment tool focused on the concept of "Kubernetes application" — a set of resources with the same label.
* [cyclone](https://github.com/caicloud/cyclone) ⭐ 1,063 | 🐛 44 | 🌐 Go | 📅 2023-10-24 - Powerful workflow engine and end-to-end pipeline solutions implemented with native Kubernetes resources.
* [screwdriver](https://github.com/screwdriver-cd/screwdriver) ⭐ 1,051 | 🐛 60 | 🌐 JavaScript | 📅 2026-12-02 - An open source build platform designed for continuous delivery.
* [cnab-spec](https://github.com/cnabio/cnab-spec) ⭐ 971 | 🐛 31 | 🌐 Shell | 📅 2022-09-09 - Cloud Native Application Bundle Specification.
* [couler](https://github.com/couler-proj/couler) ⭐ 942 | 🐛 22 | 🌐 Python | 📅 2024-10-08 - Unified Interface for Constructing and Managing Workflows
* [devstream](https://github.com/devstream-io/devstream) ⭐ 868 | 🐛 3 | 🌐 Python | 📅 2025-03-12 - DevStream: the open-source DevOps toolchain manager (DTM).
* [crane](https://github.com/Dataman-Cloud/crane) ⭐ 750 | 🐛 16 | 🌐 Go | 📅 2023-08-31 - Yet another control plane based on docker built-in swarmkit.
* [gockerize](https://github.com/redbooth/gockerize) ⭐ 666 | 🐛 0 | 🌐 Shell | 📅 2018-03-02 - Package golang service into minimal docker containers.
* [draft](https://github.com/azure/draft) ⭐ 648 | 🐛 21 | 🌐 Go | 📅 2026-12-01 - A tool for developers to create cloud-native applications on Kubernetes.
* [smith](https://github.com/oracle/Smith) ⚠️ Archived - Smith: A microcontainer builder.
* [build](https://github.com/knative/build) ⚠️ Archived - A Kubernetes-native Build resource.
* [hyscale](https://github.com/hyscale/hyscale) ⭐ 444 | 🐛 15 | 🌐 Java | 📅 2023-03-30 - All things HyScale.
* [move2kube](https://github.com/konveyor/move2kube) ⭐ 412 | 🐛 61 | 🌐 Go | 📅 2025-03-06 - A tool to help users migrate their apps from legacy platforms like Cloud Foundry to Kubernetes and Openshift. Analyses the application source code and generates Kubernetes YAMLs, Helm Charts, Tekton Pipelines, etc. The analysis and generation can be heavily customized to produce the exact output that you want.
* [carvel](https://github.com/carvel-dev/carvel) ⭐ 409 | 🐛 88 | 🌐 HTML | 📅 2026-12-02 - Carvel provides a set of reliable, single-purpose, composable tools that aid in your application building, configuration, and deployment to Kubernetes. This repo contains information regarding the Carvel open-source community.
* [mkit](https://github.com/darkbitio/mkit) ⚠️ Archived - MKIT is a Managed Kubernetes Inspection Tool that validates several common security-related configuration settings of managed Kubernetes cluster objects and the workloads/resources running inside the cluster.
* [containerops](https://github.com/Huawei/containerops) ⭐ 339 | 🐛 4 | 🌐 Go | 📅 2022-05-31 - DevOps Orchestration Platform.
* [kedge](https://github.com/kedgeproject/kedge) ⚠️ Archived - Kedge - Concise Application Definition for Kubernetes.
* [charitify](https://github.com/kubepack/chartify) ⭐ 231 | 🐛 12 | 🌐 Go | 📅 2020-02-19 - Generate Helm Charts from Kubernetes objects.
* [qbec](https://github.com/splunk/qbec) ⭐ 191 | 🐛 43 | 🌐 Go | 📅 2026-10-09 - Configure kubernetes objects on multiple clusters using jsonnet.
* [hiboot](https://github.com/hidevopsio/hiboot) ⭐ 179 | 🐛 2 | 🌐 Go | 📅 2026-06-08 - Hiboot is a high performance web and cli application framework with dependency injection support.
* [cross-cloud](https://github.com/crosscloudci/cross-cloud) ⭐ 171 | 🐛 40 | 🌐 Shell | 📅 2021-04-26 - Cross Cloud Continuous Integration.
* [beetle](https://github.com/Clivern/Beetle) ⭐ 167 | 🐛 19 | 🌐 Go | 📅 2026-11-26 - Kubernetes multi-cluster deployment automation service.
* [autoapply](https://github.com/autoapply/autoapply) ⭐ 159 | 🐛 12 | 🌐 JavaScript | 📅 2025-11-14 - Automatically apply changes from a git repository to Kubernetes.
* [commandeer](https://github.com/commandeer/open) ⭐ 149 | 🐛 100 | 🌐 JavaScript | 📅 2023-03-06 - Cloud management desktop app for macOS, Windows, and Linux.
* [kubegen](https://github.com/errordeveloper/kubegen) ⭐ 135 | 🐛 17 | 🌐 Go | 📅 2018-06-01 - Kubegen – simple way to describe Kubernetes resources.
* [heighliner](https://github.com/h8r-dev/heighliner) ⭐ 132 | 🐛 0 | 🌐 Go | 📅 2022-07-15 - An app development platform using cloud native stacks.
* [conveyor](https://github.com/open-ug/conveyor) ⭐ 120 | 🐛 6 | 🌐 Go | 📅 2026-10-10 - Conveyor CI is an extensible Software Framework/Engine for building CI/CD Platforms.
* [kd](https://github.com/UKHomeOffice/kd) ⚠️ Archived - Minimalistic kubernetes resources deployment tool with templating.
* [armada](https://github.com/att-comdev/armada) ⚠️ Archived - A python orchestrator for a installing, upgrading, and managing a collection of helm charts, dependencies, and values overrides.
* [capact](https://github.com/capactio/capact) ⭐ 79 | 🐛 71 | 🌐 Go | 📅 2025-11-03 - A framework to manage applications and infrastructure in a unified way.
* [opencompose](https://github.com/redhat-developer/opencompose) ⚠️ Archived - A higher level abstraction for Kubernetes Resource.
* [kdo](https://github.com/stepro/kdo) ⭐ 63 | 🐛 8 | 🌐 Go | 📅 2026-01-30 - Deployless Development on Kubernetes.
* [helm-kanvas-snapshot](https://github.com/meshery/helm-kanvas-snapshot) ⭐ 45 | 🐛 17 | 🌐 Go | 📅 2026-09-01 - A Plugin that generates a visual snapshot of Helm charts.
* [qovery](https://github.com/Qovery/qovery-skills) ⭐ 15 | 🐛 5 | 🌐 Shell | 📅 2026-11-26 - Enterprise Kubernetes management platform for deploying applications, databases, Helm charts, and Terraform modules on AWS, GCP, Azure, and Scaleway. Includes Terraform provider, CLI, API, and AI Agent Skill.
* [kzero](https://github.com/hrodrig/kzero) ⭐ 4 | 🐛 3 | 🌐 Go | 📅 2026-11-22 - Declarative Kubernetes down/up/reset CLI for bastion maintenance playbooks with dry-run and notify.
* [argocd-gitops-updater-action](https://github.com/drumandbytes/argocd-gitops-updater-action) ⭐ 2 | 🐛 0 | 🌐 Python | 📅 2026-11-27 - GitHub Action that opens pull requests bumping Helm chart and container image versions in Argo CD and Kustomize GitOps repos.
* [circleci](https://github.com/circleci) - Continuous Integration and Deployment.

[↑ Back to top](#table-of-contents)

## Build & Packaging Automation

* [packer](https://github.com/hashicorp/packer) ⭐ 15,838 | 🐛 314 | 🌐 Go | 📅 2026-12-02 - Packer is a tool for creating identical machine images for multiple platforms from a single source configuration.
* [skopeo](https://github.com/containers/skopeo) ⭐ 11,450 | 🐛 78 | 🌐 Go | 📅 2026-11-24 - Work with remote images registries - retrieving information, images, signing content.
* [tini](https://github.com/krallin/tini) ⭐ 11,324 | 🐛 47 | 🌐 C | 📅 2025-05-08 - A tiny but valid `init` for containers.
* [buildx](https://github.com/docker/buildx) ⭐ 4,554 | 🐛 296 | 🌐 Go | 📅 2026-11-30 - Docker CLI plugin for extended build capabilities with BuildKit.
* [container-structure-test](https://github.com/GoogleContainerTools/container-structure-test) ⭐ 2,504 | 🐛 120 | 🌐 Go | 📅 2026-07-20 - Validate the structure of your container images.
* [docker-wine](https://github.com/scottyhardy/docker-wine) ⭐ 1,545 | 🐛 55 | 🌐 Shell | 📅 2025-05-29 - Docker image that includes Wine and Winetricks for running Windows applications on Linux and macOS.
* [dockerized](https://github.com/datastack-net/dockerized) ⭐ 1,267 | 🐛 8 | 🌐 Go | 📅 2023-08-31 - Run popular commandline tools within docker.
* [kpack](https://github.com/pivotal/kpack) ⭐ 1,087 | 🐛 116 | 🌐 Go | 📅 2026-08-17 - Kubernetes Native Container Build Service.
* [docker-pushrm](https://github.com/christian-korneck/docker-pushrm) ⭐ 153 | 🐛 6 | 🌐 Go | 📅 2024-06-10 - A Docker CLI plugin that that lets you push the README.md file from the current directory to Docker Hub. Also supports Quay and Harbor.
* [kuberlr](https://github.com/flavio/kuberlr) ⭐ 151 | 🐛 7 | 🌐 Go | 📅 2026-12-01 - A tool that simplifies the management of multiple versions of kubectl.
* [watchtower](https://github.com/openserbia/watchtower) ⭐ 5 | 🐛 0 | 🌐 Go | 📅 2026-11-11 - Automatically update running Docker containers.
* [layersmith](https://github.com/r0lfi/layersmith) ⭐ 4 | 🐛 0 | 🌐 Python | 📅 2026-11-02 - Build OCI images with Docker or Podman through a self-hosted web UI, TUI, or CLI, with editable Containerfiles and air-gap bundles.

[↑ Back to top](#table-of-contents)

## Configuration & Policy Automation

* [ansible](https://github.com/ansible/ansible) ⭐ 71,699 | 🐛 895 | 🌐 Python | 📅 2026-12-01 - Ansible is a radically simple IT automation platform that makes your applications and systems easier to deploy. Avoid writing scripts or custom code to deploy and update your applications — automate in a language that approaches plain English, using SSH, with no agents to install on remote systems.
* [unleash](https://github.com/Unleash/unleash) ⭐ 14,353 | 🐛 22 | 🌐 TypeScript | 📅 2026-12-02 - Open-source feature management platform to decouple deploy from release and enable continuous delivery safely.
* [reloader](https://github.com/stakater/Reloader) ⭐ 10,609 | 🐛 182 | 🌐 Go | 📅 2026-11-24 - A Kubernetes controller to watch changes in ConfigMap and Secrets and do rolling upgrades on Pods with their associated Deployment, StatefulSet, DaemonSet and DeploymentConfig.
* [datree](https://github.com/datreeio/datree) ⚠️ Archived - CLI tool that automatically scans Kubernetes manifests and Helm charts to ensure they follow best practices as well as your organization’s policies.
* [gatekeeper](https://github.com/open-policy-agent/gatekeeper) ⭐ 4,305 | 🐛 197 | 🌐 Go | 📅 2026-12-02 - Enforce Kubernetes admission policies using Open Policy Agent constraints.
* [kube-linter](https://github.com/stackrox/kube-linter) ⭐ 3,534 | 🐛 103 | 🌐 Go | 📅 2026-11-25 - KubeLinter is a static analysis tool that checks Kubernetes YAML files and Helm charts to ensure the applications represented in them adhere to best practices.
* [pluto](https://github.com/FairwindsOps/pluto) ⭐ 2,611 | 🐛 6 | 🌐 Go | 📅 2026-11-27 - A cli tool to help discover deprecated apiVersions in Kubernetes.
* [kapitan](https://github.com/kapicorp/kapitan) ⭐ 1,932 | 🐛 197 | 🌐 Python | 📅 2026-11-24 - Inventory-driven configuration generator for Kubernetes and infrastructure, using Jsonnet, Jinja2, Kadet, Helm, Kustomize, and CUE inputs.
* [container-transform](https://github.com/micahhausler/container-transform) ⭐ 1,408 | 🐛 29 | 🌐 Python | 📅 2020-05-11 - Transforms docker-compose, ECS, and Marathon configurations.
* [openfeature](https://github.com/open-feature/spec) ⭐ 1,304 | 🐛 55 | 🌐 Gherkin | 📅 2026-12-01 - Vendor-neutral feature flag standard and SDKs for cloud native apps.
* [ksonnet](https://github.com/ksonnet/ksonnet) ⚠️ Archived - A CLI-supported framework that streamlines writing and deployment of Kubernetes configurations to multiple clusters.
* [kubecfg](https://github.com/bitnami/kubecfg) ⚠️ Archived - A tool for managing complex enterprise Kubernetes environments as code.
* [ksonnet-lib](https://github.com/ksonnet/ksonnet-lib) ⚠️ Archived - (technical preview) Simplify working with Kubernetes.
* [microconfig](https://github.com/microconfig/microconfig) ⭐ 319 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-09 - Modern and simple way of microservice configuration management.
* [kubewarden](https://github.com/kubewarden/kubewarden-controller) ⭐ 248 | 🐛 141 | 🌐 Rust | 📅 2026-11-26 - Policy as code for Kubernetes powered by WebAssembly modules.
* [ktmpl](https://github.com/InQuicker/ktmpl) ⭐ 151 | 🐛 8 | 🌐 Rust | 📅 2017-10-20 - Parameterized templates for Kubernetes manifests.
* [kcg](https://github.com/bit-cloner/kcg) ⭐ 19 | 🐛 1 | 🌐 Go | 📅 2021-04-29 - Kubernetes config generator.
* [k8s-namespace-sync](https://github.com/somaz94/k8s-namespace-sync) ⭐ 4 | 🐛 0 | 🌐 Go | 📅 2026-11-30 - Kubernetes operator that copies Secrets and ConfigMaps from a source namespace to other namespaces and keeps them in sync, including namespaces created later, with glob filters on resource names.
* [kadet-hub](https://github.com/kadet-hub/registry) ⭐ 1 | 🐛 13 | 🌐 Python | 📅 2026-12-01 - Catalog of Kapitan generators that render Kubernetes manifests and Terraform, published to ghcr.io as signed OCI artifacts with SLSA provenance.
* [ax-lint](https://github.com/royalpinto007/ax-lint) ⭐ 0 | 🐛 1 | 🌐 TypeScript | 📅 2026-10-20 - Linter for Google AX manifests that checks Kubernetes-style YAML for contract errors plus policy warnings, offline and CI-ready.

[↑ Back to top](#table-of-contents)

## Cluster Provisioning & Lifecycle

* [minikube](https://github.com/kubernetes/minikube) ⭐ 32,285 | 🐛 673 | 🌐 Go | 📅 2026-12-02 - Run Kubernetes locally.
* [vagrant](https://github.com/hashicorp/vagrant) ⭐ 27,245 | 🐛 761 | 🌐 Ruby | 📅 2026-11-30 - Vagrant is a tool for building and distributing development environments.
* [kubespray](https://github.com/kubernetes-sigs/kubespray) ⭐ 18,871 | 🐛 182 | 🌐 Jinja | 📅 2026-12-02 - Setup a kubernetes cluster also mentioned as kargo.
* [sealos](https://github.com/labring/sealos) ⭐ 18,415 | 🐛 53 | 🌐 Go | 📅 2026-11-23 - Sealos is a Kubernetes distribution offering comprehensive solutions for both public and private clouds.
* [kops](https://github.com/kubernetes/kops) ⭐ 16,718 | 🐛 133 | 🌐 Go | 📅 2026-11-30 - Kubernetes Operations (kops) - Production Grade K8s Installation, Upgrades, and Management.
* [kind](https://github.com/kubernetes-sigs/kind) ⭐ 15,662 | 🐛 230 | 🌐 Go | 📅 2026-12-01 - Kubernetes IN Docker - local clusters for testing Kubernetes.
* [talos](https://github.com/talos-systems/talos) ⭐ 11,623 | 🐛 301 | 🌐 Go | 📅 2026-12-02 - A modern OS for Kubernetes.
* [kubeasz](https://github.com/easzlab/kubeasz) ⭐ 11,467 | 🐛 2 | 🌐 Jinja | 📅 2026-11-14 - Install K8s clusters with Ansible playbooks, explains component interaction principles, simple to use, and unaffected by the network environment in China.
* [microk8s](https://github.com/ubuntu/microk8s) ⭐ 9,392 | 🐛 160 | 🌐 Python | 📅 2026-11-30 - A kubernetes cluster in a snap.
* [eksctl](https://github.com/weaveworks/eksctl) ⭐ 5,220 | 🐛 98 | 🌐 Go | 📅 2026-12-01 - A CLI for Amazon EKS.
* [cluster-api](https://github.com/kubernetes-sigs/cluster-api) ⭐ 4,465 | 🐛 177 | 🌐 Go | 📅 2026-12-02 - Kubernetes-style APIs for declaratively managing cluster lifecycle across providers.
* [kubeadm](https://github.com/kubernetes/kubeadm) ⭐ 4,001 | 🐛 37 | 🌐 Go | 📅 2026-12-01 - Aggregator for issues filed against kubeadm.
* [gardener](https://github.com/gardener/gardener) ⭐ 3,491 | 🐛 259 | 🌐 Go | 📅 2026-12-02 - Kubernetes API server extension and controller manager providing conformant Kubernetes clusters (a.k.a. (off)shoot clusters) as a service (with day-2 ops) on Alibaba, AWS, Azure, GCP, and OpenStack.
* [cloudpods](https://github.com/yunionio/cloudpods) ⭐ 2,978 | 🐛 219 | 🌐 Go | 📅 2026-12-02 - A cloud-native open-source unified multi-cloud and hybrid-cloud platform.
* [kubefirst](https://github.com/kubefirst/kubefirst) ⭐ 2,061 | 🐛 289 | 🌐 Go | 📅 2026-11-15 - The Kubefirst Open Source Platform.
* [kubernetes-vagrant-centos-cluster](https://github.com/rootsongjc/kubernetes-vagrant-centos-cluster) ⚠️ Archived - Setting up a distributed Kubernetes cluster along with Istio service mesh locally with Vagrant and VirtualBox.
* [fleet](https://github.com/rancher/fleet) ⭐ 1,741 | 🐛 188 | 🌐 Go | 📅 2026-12-02 - Manage large fleets of Kubernetes clusters.
* [clusternet](https://github.com/clusternet/clusternet) ⭐ 1,462 | 🐛 72 | 🌐 Go | 📅 2026-11-23 - Managing your Kubernetes clusters (including public, private, edge, etc) as easily as visiting the Internet.
* [kube-fledged](https://github.com/senthilrch/kube-fledged) ⭐ 1,387 | 🐛 25 | 🌐 Go | 📅 2026-11-14 - A kubernetes add-on for creating and managing a cache of container images in a kubernetes cluster.
* [usernetes](https://github.com/rootless-containers/usernetes) ⭐ 996 | 🐛 21 | 🌐 Shell | 📅 2026-11-15 - Kubernetes installable under $HOME, without the root privileges.
* [claudie](https://github.com/berops/claudie) ⭐ 795 | 🐛 65 | 🌐 Go | 📅 2026-12-01 - Cloud-agnostic managed Kubernetes.
* [kstone](https://github.com/tkestack/kstone) ⭐ 691 | 🐛 23 | 🌐 Go | 📅 2022-09-02 - Kstone is an etcd management platform, providing cluster management, monitoring, backup, inspection, data migration, visual viewing of etcd data, and intelligent diagnosis.
* [tectonic-installer](https://github.com/coreos/tectonic-installer) ⚠️ Archived - Install a Kubernetes cluster the CoreOS Tectonic Way: HA, self-hosted, RBAC, etcd Operator, and more.
* [kubean](https://github.com/kubean-io/kubean) ⭐ 538 | 🐛 9 | 🌐 Go | 📅 2026-12-02 - Kubernetes lifecycle management operator based on kubespray.
* [spinifex](https://github.com/mulgadc/spinifex) ⭐ 442 | 🐛 15 | 🌐 Go | 📅 2026-12-02 - Open source AWS-compatible platform for bare-metal, on-prem, and edge deployments. Run EC2, S3, EBS, and VPC-compatible services on your own hardware — no managed cloud required.
* [wksctl](https://github.com/weaveworks/wksctl) ⚠️ Archived - Open Source Weaveworks Kubernetes System.
* [tensile-kube](https://github.com/virtual-kubelet/tensile-kube) ⭐ 288 | 🐛 4 | 🌐 Go | 📅 2025-12-05 - A Kubernetes Provider.
* [ksctl](https://github.com/kubesimplify/ksctl) ⚠️ Archived - A Generic Kubernetes Management CLI tool for multi-cloud Kubernetes clusters.
* [cluster-lifecycle-manager](https://github.com/zalando-incubator/cluster-lifecycle-manager) ⭐ 249 | 🐛 21 | 🌐 Go | 📅 2026-12-02 - Cluster Lifecycle Manager (CLM) to provision and update multiple Kubernetes clusters.
* [kip](https://github.com/elotl/kip) ⭐ 232 | 🐛 34 | 🌐 Go | 📅 2023-02-25 - Virtual-kubelet provider running pods in cloud instances.
* [kubeup](https://github.com/kubeup/archon) ⭐ 195 | 🐛 8 | 🌐 Go | 📅 2017-11-01 - Cluster operation the Kubernetes way.
* [cloud-native-sandbox](https://github.com/rootsongjc/cloud-native-sandbox) ⚠️ Archived - Cloud Native Sandbox can help you setup a standalone Kubernetes and Istio environment with Docker on you own laptop.

[↑ Back to top](#table-of-contents)

## Developer Workspaces & Productivity

* [client-go](https://github.com/kubernetes/client-go) ⭐ 9,921 | 🐛 0 | 🌐 Go | 📅 2026-11-25 - Go client for Kubernetes.
* [telepresence](https://github.com/telepresenceio/telepresence) ⭐ 7,337 | 🐛 9 | 🌐 Go | 📅 2026-12-02 - Local development against a remote Kubernetes or OpenShift cluster.
* [che](https://github.com/eclipse/che) ⭐ 7,173 | 🐛 202 | 🌐 TypeScript | 📅 2026-12-01 - Eclipse Che: Next-generation Eclipse IDE. Open source workspace server and cloud IDE.
* [devspace](https://github.com/devspace-cloud/devspace) ⭐ 5,253 | 🐛 142 | 🌐 Go | 📅 2026-12-02 - Cloud Native Software Development with Kubernetes and Docker - simply run "devspace up" in any of your projects and start coding directly on top of Kubernetes (works with minikube, self-hosted and cloud-based clusters).
* [kubefwd](https://github.com/txn2/kubefwd) ⭐ 4,190 | 🐛 8 | 🌐 Go | 📅 2026-12-01 - Bulk port forwarding Kubernetes services for local development.
* [kube-ps1](https://github.com/jonmosco/kube-ps1) ⭐ 3,815 | 🐛 3 | 🌐 Shell | 📅 2026-09-25 - Kubernetes prompt info for bash and zsh.
* [kubernetes-client](https://github.com/fabric8io/kubernetes-client) ⭐ 3,690 | 🐛 123 | 🌐 Java | 📅 2026-11-30 - Java client for Kubernetes & OpenShift 3.
* [okteto](https://github.com/okteto/okteto) ⭐ 3,559 | 🐛 37 | 🌐 Go | 📅 2026-12-01 - Local development experience for Kubernetes apps.
* [kubectl-tree](https://github.com/ahmetb/kubectl-tree) ⭐ 3,450 | 🐛 18 | 🌐 Go | 📅 2026-11-30 - kubectl plugin to browse Kubernetes object hierarchies as a tree 🎄 (using? star the repo!)
* [kubie](https://github.com/sbstp/kubie) ⭐ 2,676 | 🐛 66 | 🌐 Rust | 📅 2026-11-28 - A more powerful alternative to kubectx and kubens.
* [kube-shell](https://github.com/cloudnativelabs/kube-shell) ⭐ 2,390 | 🐛 67 | 🌐 Python | 📅 2022-11-02 - Kubernetes shell: An integrated shell for working with the Kubernetes CLI.
* [kubebox](https://github.com/astefanutti/kubebox) ⭐ 2,222 | 🐛 41 | 🌐 JavaScript | 📅 2024-06-17 - Terminal console for Kubernetes clusters.
* [xlskubectl](https://github.com/learnk8s/xlskubectl) ⭐ 2,004 | 🐛 7 | 🌐 JavaScript | 📅 2022-09-23 - A spreadsheet to control your Kubernetes cluster.
* [nocalhost](https://github.com/nocalhost/nocalhost) ⭐ 1,890 | 🐛 82 | 🌐 Go | 📅 2026-08-19 - Nocalhost is Cloud Native Dev Environment.
* [wa](https://github.com/wa-lang/wa/) ⭐ 1,771 | 🐛 6 | 🌐 Go | 📅 2026-04-30 - The Wa Programming Language: Simple, maintainable, compiled language for developing WebAssembly software.
* [kftray](https://github.com/hcavarsan/kftray) ⭐ 1,583 | 🐛 26 | 🌐 Rust | 📅 2026-12-01 - Manage and run multiple kubectl port-forward configurations directly in the menu bar, syncing configurations with git repositories.
* [ksync](https://github.com/ksync/ksync) ⚠️ Archived - Sync files between your local system and a kubernetes cluster.
* [dockersh](https://github.com/Yelp/dockersh) ⚠️ Archived - A shell which places users into individual docker containers.
* [fubectl](https://github.com/kubermatic/fubectl) ⭐ 1,012 | 🐛 9 | 🌐 Go | 📅 2026-11-06 - Reduces repetitive interactions with kubectl.
* [cloudtty](https://github.com/cloudtty/cloudtty) ⭐ 663 | 🐛 21 | 🌐 Go | 📅 2026-11-30 - A Friendly Kubernetes CloudShell (Web Terminal) !
* [kvdi](https://github.com/tinyzimmer/kvdi) ⭐ 458 | 🐛 44 | 🌐 Go | 📅 2023-10-20 - A Kubernetes-native Virtual Desktop Infrastructure.
* [macos-vz-kubelet](https://github.com/agoda-com/macOS-vz-kubelet) ⭐ 413 | 🐛 9 | 🌐 Go | 📅 2026-07-06 - Run native macOS workloads on Kubernetes.
* [mindaro](https://github.com/microsoft/mindaro) ⚠️ Archived - Bridge to Kubernetes - for Visual Studio and Visual Studio Code
* [freshpod](https://github.com/googlecloudplatform/freshpod) ⚠️ Archived - Restart Pods on Minikube automatically on image rebuilds.
* [kubelibrary](https://github.com/devopsspiral/KubeLibrary) ⭐ 145 | 🐛 31 | 🌐 Python | 📅 2026-08-13 - Kubernetes library for Robot Framework.
* [go-kubectx](https://github.com/aca/go-kubectx) ⚠️ Archived - 5x-10x faster alternative to kubectx. Uses client-go.
* [kubeonoff](https://github.com/GambitResearch/kubeonoff) ⭐ 24 | 🐛 0 | 🌐 JavaScript | 📅 2020-08-07 - A simple web UI for managing Kubernetes deployments.
* [k](https://github.com/yggheim/k) ⭐ 15 | 🐛 0 | 🌐 Shell | 📅 2020-05-27 - Exec into kubernetes pod easy (via kubectl).

[↑ Back to top](#table-of-contents)

## Diagnostics & Troubleshooting

* [k8sgpt](https://github.com/k8sgpt-ai/k8sgpt) ⭐ 8,364 | 🐛 66 | 🌐 Go | 📅 2026-12-02 - Giving Kubernetes Superpowers to everyone.
* [stern](https://github.com/stern/stern) ⭐ 4,932 | 🐛 29 | 🌐 Go | 📅 2026-12-01 - Multi pod and container log tailing for Kubernetes.
* [kube-no-trouble](https://github.com/doitintl/kube-no-trouble) ⭐ 3,702 | 🐛 30 | 🌐 Go | 📅 2026-09-17 - Easily check your clusters for use of deprecated APIs.
* [ksniff](https://github.com/eldadru/ksniff) ⭐ 3,473 | 🐛 68 | 🌐 Go | 📅 2024-08-02 - Kubectl plugin to ease sniffing on Kubernetes pods using tcpdump and Wireshark.
* [robusta](https://github.com/robusta-dev/robusta) ⭐ 3,143 | 🐛 213 | 🌐 Python | 📅 2026-12-02 - Open source Kubernetes troubleshooting and automation platform.
* [kubespy](https://github.com/pulumi/kubespy) ⭐ 3,091 | 🐛 14 | 🌐 Go | 📅 2026-12-02 - Tools for observing Kubernetes resources in real time, powered by Pulumi.
* [kube-capacity](https://github.com/robscott/kube-capacity) ⭐ 2,679 | 🐛 52 | 🌐 Go | 📅 2025-11-21 - A simple CLI that provides an overview of the resource requests, limits, and utilization in a Kubernetes cluster.
* [kubectl-trace](https://github.com/iovisor/kubectl-trace) ⭐ 2,188 | 🐛 49 | 🌐 Go | 📅 2026-04-16 - Schedule bpftrace programs on your kubernetes cluster using the kubectl.
* [kail](https://github.com/boz/kail) ⭐ 2,064 | 🐛 34 | 🌐 Go | 📅 2025-07-03 - Kubernetes log viewer.
* [cri-tools](https://github.com/kubernetes-sigs/cri-tools) ⭐ 2,035 | 🐛 14 | 🌐 Go | 📅 2026-12-01 - CLI and validation tools for Kubelet Container Runtime Interface (CRI).
* [terminus](https://github.com/godaddy/terminus) ⭐ 1,912 | 🐛 17 | 🌐 JavaScript | 📅 2025-08-20 - Graceful shutdown and Kubernetes readiness / liveness checks for any Node.js HTTP applications.
* [squash](https://github.com/solo-io/squash) ⭐ 1,756 | 🐛 88 | 🌐 Go | 📅 2022-06-09 - The debugger for microservices.
* [memfree](https://github.com/memfreeme/memfree) ⭐ 1,514 | 🐛 25 | 🌐 TypeScript | 📅 2026-07-06 - Open Source Hybrid AI Search Engine, Instantly Get Accurate Answers from the Internet, Bookmarks, Notes, and Docs. Support One-Click Deployment.
* [kubeletctl](https://github.com/cyberark/kubeletctl) ⭐ 918 | 🐛 7 | 🌐 Go | 📅 2025-08-06 - A client for kubelet.
* [kubetap](https://github.com/soluble-ai/kubetap) ⭐ 652 | 🐛 19 | 🌐 Go | 📅 2023-08-30 - Kubectl plugin to interactively proxy Kubernetes Services with ease.
* [kube-lineage](https://github.com/tohjustin/kube-lineage) ⭐ 460 | 🐛 9 | 🌐 Go | 📅 2024-07-07 - A CLI tool to display all dependencies or dependents of an object in a Kubernetes cluster.
* [kubectl-doctor](https://github.com/emirozer/kubectl-doctor) ⭐ 364 | 🐛 10 | 🌐 Go | 📅 2022-10-06 - Kubectl cluster triage plugin for Kubernetes (brew doctor equivalent).
* [crashcart](https://github.com/oracle/crashcart) ⚠️ Archived - CrashCart: sideload binaries into a running container.
* [pangolin](https://github.com/dpeckett/pangolin) ⚠️ Archived - An enhanced Horizontal Pod Autoscaler for Kubernetes.
* [kubeutr](https://github.com/mr-karan/kubekutr) ⚠️ Archived - Cookie cutter templating tool for scaffolding K8s manifests.
* [akmatori](https://github.com/akmatori/akmatori) ⭐ 63 | 🐛 29 | 🌐 Go | 📅 2026-12-01 - Self-hosted AIOps platform that investigates Alertmanager, PagerDuty, Grafana, Datadog and Zabbix alerts with LLM agents through Kubernetes, SSH and monitoring tools, and puts risky remediation actions behind human approval.
* [kubehandler](https://github.com/gojektech/kubehandler) ⭐ 29 | 🐛 0 | 🌐 Go | 📅 2022-08-05 - A framework for writing Kubernetes controllers.
* [kubeload](https://github.com/Efrat19/kubeload) ⭐ 24 | 🐛 3 | 🌐 Go | 📅 2024-03-03 - Jobs managing K8S operator for IAC-oriented load tests.
* [groot](https://github.com/hrodrig/groot) ⭐ 23 | 🐛 0 | 🌐 Go | 📅 2026-12-01 - Read-only Kubernetes diagnostics CLI that collects pod logs, events, and API context into one .tar.gz archive for incident response and RCA.
* [kubeiql](https://github.com/yipeeio/kubeiql) ⭐ 16 | 🐛 0 | 🌐 Go | 📅 2018-11-29 - A GraphQL interface for Kubernetes.
* [releaserun-cli](https://github.com/Releaserun/releaserun-cli) ⭐ 1 | 🐛 0 | 🌐 TypeScript | 📅 2026-03-15 - CLI tool to check Kubernetes manifests for deprecated/removed APIs, scan dependencies for vulnerabilities, and track version lifecycle status.
* [application-profiler](https://github.com/nudgebee/application-profiler) ⭐ 0 | 🐛 5 | 🌐 Go | 📅 2026-11-26 - On-demand profiling agent for Kubernetes workloads that captures flamegraphs, JFR recordings, heap dumps, thread dumps, and pprof without restarting or modifying target pods.

[↑ Back to top](#table-of-contents)

## Testing & Conformance

* [keploy](https://github.com/keploy/keploy) ⭐ 20,066 | 🐛 826 | 🌐 Go | 📅 2026-12-02 - Open-source platform for creating safe, isolated production sandboxes for API, integration, and E2E testing.
* [test-infra](https://github.com/kubernetes/test-infra) ⭐ 4,030 | 🐛 132 | 🌐 Go | 📅 2026-12-02 - Test infrastructure for the Kubernetes project.
* [kwok](https://github.com/kubernetes-sigs/kwok) ⭐ 3,237 | 🐛 51 | 🌐 Go | 📅 2026-11-27 - Kubernetes WithOut Kubelet - Simulates thousands of Nodes and Clusters.
* [sonobuoy](https://github.com/vmware-tanzu/sonobuoy) ⭐ 3,052 | 🐛 38 | 🌐 Go | 📅 2026-11-27 - Heptio Sonobuoy is a diagnostic tool that makes it easier to understand the state of a Kubernetes cluster by running a set of Kubernetes conformance tests in an accessible and non-destructive manner.
* [jumpstarter](https://github.com/jumpstarter-dev/jumpstarter) ⭐ 237 | 🐛 87 | 🌐 Python | 📅 2026-12-02 - Open source hardware-in-the-loop testing framework with Kubernetes-native device management and CI/CD integration.
* [seaworthy](https://github.com/cakehappens/seaworthy) ⭐ 40 | 🐛 0 | 🌐 Go | 📅 2020-08-10 - A CLI to verify Kubernetes resource health.

[↑ Back to top](#table-of-contents)

## Data Protection & Backup

* [ark](https://github.com/vmware-tanzu/velero) ⭐ 10,394 | 🐛 824 | 🌐 Go | 📅 2026-12-02 - Heptio Ark is a utility for managing disaster recovery, specifically for your Kubernetes cluster resources and persistent volumes. Brought to you by Heptio.
* [stash](https://github.com/stashed/stash) ⭐ 1,423 | 🐛 125 | 🌐 Go | 📅 2026-11-13 - Backup your Kubernetes Volumes.
* [dotmesh](https://github.com/dotmesh-io/dotmesh) ⭐ 533 | 🐛 221 | 🌐 Go | 📅 2023-09-01 - Dotmesh (dm) is like git for your data volumes (databases, files etc) in Docker and Kubernetes.
* [k8s-snapshots](https://github.com/miracle2k/k8s-snapshots) ⭐ 348 | 🐛 21 | 🌐 Python | 📅 2026-01-05 - Automatic Volume Snapshots on Kubernetes.

[↑ Back to top](#table-of-contents)

## Cost & Governance

* [karpenter](https://github.com/aws/karpenter) ⭐ 7,738 | 🐛 292 | 🌐 Go | 📅 2026-12-01 - Kubernetes Node Autoscaling: built for flexibility, performance, and scalability.
* [cost-model](https://github.com/kubecost/cost-model) ⭐ 6,838 | 🐛 384 | 🌐 Go | 📅 2026-12-01 - Cross-cloud cost allocation models for workloads running on Kubernetes.
* [opencost](https://github.com/opencost/opencost) ⭐ 6,838 | 🐛 384 | 🌐 Go | 📅 2026-12-01 - Kubernetes cost monitoring powered by open allocation models.
* [resoto](https://github.com/someengineering/resoto) ⭐ 2,088 | 🐛 27 | 🌐 Python | 📅 2026-03-28 - Resoto creates an inventory of your cloud, provides deep visibility, and reacts to changes in your infrastructure.
* [lotus](https://github.com/uselotus/lotus) ⭐ 1,843 | 🐛 34 | 🌐 Python | 📅 2026-11-30 - Open Source Pricing & Packaging Infrastructure for SaaS.
* [escalator](https://github.com/atlassian/escalator) ⭐ 688 | 🐛 18 | 🌐 Go | 📅 2026-11-30 - Escalator is a batch or job optimized horizontal autoscaler for Kubernetes.
* [kube-downscaler](https://github.com/hjacobs/kube-downscaler) ⚠️ Archived - Scale down Kubernetes deployments after work hours. GoKubeDownscaler is the actively maintained modern successor to this project.
* [gokubedownscaler](https://github.com/caas-team/gokubedownscaler) ⭐ 138 | 🐛 15 | 🌐 Go | 📅 2026-12-01 - Scale down Kubernetes resources and CRDs after work hours, modern rewrite and successor of kube-downscaler.
* [burn](https://github.com/tanrikuluozlem/burn) ⭐ 121 | 🐛 9 | 🌐 Go | 📅 2026-11-30 - CLI tool for Kubernetes cost analysis with per-namespace breakdown, real cloud pricing, and AI-powered recommendations.
* [attune](https://github.com/attune-io/attune) ⭐ 83 | 🐛 1 | 🌐 Go | 📅 2026-12-01 - Kubernetes operator for in-place pod resource right-sizing from Prometheus metrics.
* [mnemo-jvm-warden](https://github.com/baokhang83/mnemo-jvm-warden) - Kubernetes controller and sidecar that resize JVM pod memory on a schedule with in-place resize, releasing heap before shrinking the pod.

[↑ Back to top](#table-of-contents)

## Networking Utilities

* [netshoot](https://github.com/nicolaka/netshoot) ⭐ 11,121 | 🐛 44 | 🌐 Shell | 📅 2026-11-23 - A Docker + Kubernetes network trouble-shooting swiss-army container.
* [dragonfly2](https://github.com/dragonflyoss/Dragonfly2) ⭐ 3,372 | 🐛 43 | 🌐 Go | 📅 2026-12-02 - Dragonfly is an intelligent P2P based file distribution system.
* [kt-connect](https://github.com/alibaba/kt-connect) ⭐ 1,678 | 🐛 112 | 🌐 Go | 📅 2024-06-18 - Manage and Integration with your Kubernetes dev environment more efficient.
* [tor-controller](https://github.com/kragniz/tor-controller) ⭐ 532 | 🐛 10 | 🌐 Go | 📅 2021-09-26 - Run Tor onion services on Kubernetes.
* [k8s-mirror](https://github.com/darkbitio/k8s-mirror) ⚠️ Archived - Creates a local mirror of a Kubernetes cluster in a docker container to support offline reviewing.
* [kconmon](https://github.com/Stono/kconmon) ⚠️ Archived - A Kubernetes node connectivity monitoring tool.
* [podtnl](https://github.com/narendranathreddythota/podtnl) ⭐ 65 | 🐛 4 | 🌐 Go | 📅 2022-10-20 - A Powerful CLI that makes your pod available to online without exposing a Kubernetes service.
* [istio-pod-network-controller](https://github.com/sabre1041/istio-pod-network-controller) ⭐ 29 | 🐛 7 | 🌐 Go | 📅 2019-09-17 - Controller to manage Istio Pod Network.

[↑ Back to top](#table-of-contents)

## API Design & Documentation

* [swagger](https://github.com/swagger-api/swagger-ui) ⭐ 29,096 | 🐛 1,166 | 🌐 JavaScript | 📅 2026-12-02 - Swagger UI is a collection of HTML, JavaScript, and CSS assets that dynamically generate beautiful documentation from a Swagger-compliant API.
* [aglio](https://github.com/danielgtaylor/aglio) ⭐ 4,739 | 🐛 135 | 🌐 CoffeeScript | 📅 2019-05-13 - An API Blueprint renderer with theme support that outputs static HTML.
* [drakov](https://github.com/Aconex/drakov) ⭐ 475 | 🐛 52 | 🌐 JavaScript | 📅 2023-04-24 - Mock Server that implements the API Blueprint specification.

[↑ Back to top](#table-of-contents)

## Databases

* [redis](https://github.com/redis/redis) ⭐ 77,910 | 🐛 3,173 | 🌐 C | 📅 2026-12-02 - Redis is an in-memory database that persists on disk. The data model is key-value, but many different kind of values are supported: Strings, Lists, Sets, Sorted Sets, Hashes, HyperLogLogs, Bitmaps.
* [nocodb](https://github.com/nocodb/nocodb) ⭐ 65,669 | 🐛 199 | 🌐 TypeScript | 📅 2026-12-02 - The Open Source Airtable alternative.
* [etcd](https://github.com/etcd-io/etcd) ⭐ 52,693 | 🐛 572 | 🌐 Go | 📅 2026-12-01 - Distributed reliable key-value store for the most critical data of a distributed system.
* [milvus](https://github.com/milvus-io/milvus) ⭐ 46,791 | 🐛 1,551 | 🌐 Go | 📅 2026-12-02 - Vector database for scalable similarity search and AI applications.
* [tidb](https://github.com/pingcap/tidb) ⭐ 40,799 | 🐛 7,844 | 🌐 Go | 📅 2026-12-02 - TiDB is a distributed NewSQL database compatible with MySQL protocol.
* [leveldb](https://github.com/google/leveldb) ⭐ 39,590 | 🐛 442 | 🌐 C++ | 📅 2026-11-12 - LevelDB is a fast key-value storage library written at Google that provides an ordered mapping from string keys to string values.
* [cockroachdb](https://github.com/cockroachdb/cockroach/) ⭐ 32,655 | 🐛 7,714 | 🌐 Go | 📅 2026-11-18 - CockroachDB - the open source, cloud-native SQL database.
* [influxdb](https://github.com/influxdata/influxdb) ⭐ 31,841 | 🐛 2,179 | 🌐 Rust | 📅 2026-12-02 - Scalable datastore for metrics, events, and real-time analytics.
* [mongodb](https://github.com/mongodb/mongo) ⭐ 28,793 | 🐛 53 | 🌐 C++ | 📅 2026-12-02 - MongoDB is an open source database that uses a document-oriented data model.
* [rethinkdb](https://github.com/rethinkdb/rethinkdb) ⭐ 27,017 | 🐛 1,337 | 🌐 C++ | 📅 2026-12-01 - The open-source database for the realtime web.
* [timescaledb](https://github.com/timescale/timescaledb) ⭐ 23,918 | 🐛 487 | 🌐 C | 📅 2026-12-02 - An open-source time-series SQL database optimized for fast ingest and complex queries. Packaged as a PostgreSQL extension.
* [sharding-sphere](https://github.com/apache/shardingsphere) ⭐ 20,847 | 🐛 262 | 🌐 Java | 📅 2026-12-02 - Distributed database middleware.
* [tikv](https://github.com/tikv/tikv) ⭐ 16,978 | 🐛 1,988 | 🌐 Rust | 📅 2026-12-01 - Distributed transactional key-value database, originally created to complement TiDB.
* [arangodb](https://github.com/arangodb/arangodb) ⭐ 14,311 | 🐛 850 | 🌐 C++ | 📅 2026-12-02 - ArangoDB is a native multi-model database with flexible data models for documents, graphs, and key-values. Build high performance applications using a convenient SQL-like query language or JavaScript extensions.
* [nebula](https://github.com/vesoft-inc/nebula) ⭐ 12,487 | 🐛 705 | 🌐 C++ | 📅 2026-09-08 - A distributed, fast open-source graph database featuring horizontal scalability and high availability.
* [oceanbase](https://github.com/oceanbase/oceanbase) ⭐ 10,455 | 🐛 613 | 🌐 C++ | 📅 2026-11-27 - A distributed, banking suitable, open-source related database featuring high scalability and high compatibility.
* [databend](https://github.com/datafuselabs/databend) ⭐ 9,513 | 🐛 466 | 🌐 Rust | 📅 2026-12-02 - An elastic and reliable Serverless Data Warehouse, offers Blazing Fast Query and combines Elasticity, Simplicity, Low cost of the Cloud, built to make the Data Cloud easy.
* [tinydb](https://github.com/msiemens/tinydb) ⭐ 7,585 | 🐛 16 | 🌐 Python | 📅 2026-11-24 - TinyDB is a lightweight document oriented database optimized for your happiness.
* [spicedb](https://github.com/authzed/spicedb) ⭐ 7,256 | 🐛 206 | 🌐 Go | 📅 2026-12-01 - Inspired by Google's Zanzibar paper, SpiceDB is a database system for managing security-critical application permissions.
* [couchdb](https://github.com/apache/couchdb) ⭐ 7,022 | 🐛 370 | 🌐 Erlang | 📅 2026-12-02 - Apache CouchDB is one of a new breed of database management systems.
* [opentsdb](https://github.com/OpenTSDB/opentsdb) ⭐ 5,065 | 🐛 538 | 🌐 Java | 📅 2024-12-12 - A scalable, distributed Time Series Database.
* [m3](https://github.com/m3db/m3) ⭐ 4,909 | 🐛 176 | 🌐 Go | 📅 2026-11-14 - M3 monorepo - Distributed TSDB, Aggregator and Query Engine, Prometheus Sidecar, Graphite Compatible, Metrics Platform.
* [stolon](https://github.com/sorintlab/stolon) ⭐ 4,830 | 🐛 154 | 🌐 Go | 📅 2024-07-08 - PostgreSQL cloud native High Availability and more.
* [kvrocks](https://github.com/KvrocksLabs/kvrocks) ⭐ 4,514 | 🐛 272 | 🌐 C++ | 📅 2026-12-02 - Kvrocks is a distributed key value NoSQL database based on RocksDB and compatible with Redis protocol.
* [polardb-for-postgresql](https://github.com/alibaba/PolarDB-for-PostgreSQL) ⭐ 3,212 | 🐛 2 | 🌐 C | 📅 2026-12-02 - PolarDB for PostgreSQL (PolarDB for short) is an open source database system based on PostgreSQL.
* [kubeblocks](https://github.com/apecloud/kubeblocks) ⭐ 3,179 | 🐛 277 | 🌐 Go | 📅 2026-12-02 - KubeBlocks is an open source system software that runs and manages data infrastructure on K8s. It helps developers, SREs, and platform engineers deploy and maintain dedicated DBPaaS, and supports a variety of public clouds and on-premise environments.
* [beringei](https://github.com/facebookarchive/beringei) ⚠️ Archived - Beringei is a high performance, in-memory storage engine for time series data.
* [libredb-studio](https://github.com/libredb/libredb-studio) ⭐ 1,382 | 🐛 66 | 🌐 TypeScript | 📅 2026-12-02 - A web-based SQL IDE that runs next to your data in Kubernetes, with an official Helm chart and an OLM operator, covering PostgreSQL, MySQL, MongoDB, Redis, ClickHouse and other engines.
* [promscale](https://github.com/timescale/promscale) ⚠️ Archived - Unified observability backend for metrics and traces powered by SQL and built on PostgreSQL and TimescaleDB.
* [xline](https://github.com/xline-kv/Xline) ⭐ 719 | 🐛 36 | 🌐 Rust | 📅 2026-11-23 - A geo-distributed KV store for metadata management.
* [montydb](https://github.com/davidlatwe/montydb) ⭐ 618 | 🐛 27 | 🌐 Python | 📅 2026-11-15 - Monty, Mongo tinified. MongoDB implemented in Python.
* [kubesql](https://github.com/xuxinkun/kubesql) ⭐ 53 | 🐛 4 | 🌐 Java | 📅 2022-11-16 - A tool using sql to query the resources of kubernetes, such as pod, node and so on.
* [mehdb](https://github.com/mhausenblas/mehdb) ⭐ 22 | 🐛 1 | 🌐 Go | 📅 2021-02-14 - Educational Kubernetes-native NoSQL datastore using StatefulSet and persistent volumes.
* [kubedb](https://github.com/k8sdb/cli) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2019-03-27 - KubeDB CLI to manage kubernetes ready production-grade Databases.

[↑ Back to top](#table-of-contents)

## Storage & Data Management

* [minio](https://github.com/minio/minio) ⚠️ Archived - Minio is an open source object storage server compatible with Amazon S3 APIs.
* [harbor](https://github.com/goharbor/harbor) ⭐ 29,841 | 🐛 1,098 | 🌐 Go | 📅 2026-12-02 - An open source trusted cloud native registry project that stores, signs, and scans content.
* [vitess](https://github.com/vitessio/vitess) ⭐ 21,442 | 🐛 1,187 | 🌐 Go | 📅 2026-12-02 - Vitess is a database clustering system for horizontal scaling of MySQL.
* [ceph](https://github.com/ceph/ceph) ⭐ 17,285 | 🐛 2,311 | 🌐 C++ | 📅 2026-12-02 - Ceph is a distributed object, block, and file storage platform.
* [juicefs](https://github.com/juicedata/juicefs) ⭐ 14,803 | 🐛 263 | 🌐 Go | 📅 2026-12-02 - A distributed POSIX file system built on top of Redis and S3.
* [rook](https://github.com/rook/rook) ⭐ 13,727 | 🐛 121 | 🌐 Go | 📅 2026-12-02 - File, Block, and Object Storage Services for your Cloud-Native Environment.
* [openebs](https://github.com/openebs/openebs) ⭐ 9,853 | 🐛 38 | 📅 2026-12-02 - OpenEBS is containerized block storage written in Go for cloud native and other environments w/ per container (or pod) QoS SLAs, tiering and replica policies across AZs and environments, and predictable and scalable performance.
* [fastdfs](https://github.com/happyfish100/fastdfs) ⭐ 9,262 | 🐛 469 | 🌐 C | 📅 2026-11-27 - FastDFS is an open source high performance distributed file system (DFS). It's major functions include: file storing, file syncing and file accessing, and design for high capacity and load balance.
* [longhorn](https://github.com/longhorn/longhorn) ⭐ 8,093 | 🐛 1,944 | 🌐 Shell | 📅 2026-12-01 - We put storage on cows and move them around from rancher.
* [chubaofs](https://github.com/chubaofs/chubaofs) ⭐ 5,708 | 🐛 290 | 🌐 Go | 📅 2026-11-27 - A distributed storage system for cloud native applications.
* [glusterfs](https://github.com/gluster/glusterfs) ⭐ 5,275 | 🐛 353 | 🌐 C | 📅 2026-11-25 - Gluster is a software defined distributed storage that can scale to several petabytes. It provides interfaces for object, block and file storage.
* [flocker](https://github.com/ClusterHQ/flocker) ⭐ 3,381 | 🐛 80 | 🌐 Python | 📅 2017-05-18 - Container data volume manager for your Dockerized application.
* [zot](https://github.com/project-zot/zot) ⭐ 3,104 | 🐛 78 | 🌐 Go | 📅 2026-12-02 - A production-ready vendor-neutral OCI-native container image registry (purely based on OCI Distribution Specification).
* [oras](https://github.com/oras-project/oras) ⭐ 2,521 | 🐛 51 | 🌐 Go | 📅 2026-12-02 - OCI registry client, managing content like artifacts, images, packages.
* [curve](https://github.com/opencurve/curve) ⭐ 2,386 | 🐛 134 | 🌐 C++ | 📅 2024-08-13 - Curve is a better-used cloud-native SDS storage system, featured with high performance, easy operation, cloud native. Curve is composed with CurveBS and CurveFS based on Raft.
* [torus](https://github.com/coreos/torus) ⚠️ Archived - Torus Distributed Storage.
* [convoy](https://github.com/rancher/convoy) ⚠️ Archived - A Docker volume plugin, managing persistent container volumes.
* [heketi](https://github.com/heketi/heketi) ⚠️ Archived - RESTful based volume management framework for GlusterFS.
* [zenko](https://github.com/scality/Zenko) ⭐ 673 | 🐛 19 | 🌐 Gherkin | 📅 2026-12-02 - Because everyone should be in control of their data.
* [hwameistor](https://github.com/hwameistor/hwameistor) ⭐ 659 | 🐛 6 | 🌐 Go | 📅 2026-11-27 - Hwameistor is an HA local storage system for cloud-native stateful workloads.
* [k8ssandra](https://github.com/k8ssandra/k8ssandra) ⭐ 461 | 🐛 247 | 🌐 YAML | 📅 2026-10-27 - K8ssandra is a collection of Helm charts for running Apache Cassandra on Kubernetes in production.
* [infinit](https://github.com/infinit/infinit) ⭐ 368 | 🐛 29 | 📅 2016-10-30 - The Infinit policy-based software-defined storage platform.
* [glusterd2](https://github.com/gluster/glusterd2) ⚠️ Archived - GlusterD-2.0 is the distributed management framework to be used for GlusterFS-4.0.
* [kubefs](https://github.com/configurator/kubefs) ⭐ 94 | 🐛 0 | 🌐 Go | 📅 2020-06-23 - Mount kubernetes metadata storage as a filesystem.
* [cagnard](https://github.com/k3rnL/cagnard) ⭐ 43 | 🐛 1 | 🌐 Go | 📅 2026-10-22 - Self-hosted storage browser for Unix filesystems and S3-compatible object storage with Docker and Kubernetes deployment support.
* [awesome-object-storage](https://github.com/mixpeek/awesome-object-storage) ⭐ 40 | 🐛 13 | 📅 2026-11-18 - Curated comparison of 21 S3-compatible object storage providers with pricing, gotchas, and tools.
* [leofs](https://leo-project.net/leofs/) - The LeoFS Storage System.

[↑ Back to top](#table-of-contents)

## Streaming & Messaging

* [kafka](https://github.com/apache/kafka) ⭐ 34,400 | 🐛 746 | 🌐 Java | 📅 2026-12-02 - A distributed streaming platform.
* [nsq](https://github.com/nsqio/nsq) ⭐ 25,782 | 🐛 90 | 🌐 Go | 📅 2026-08-11 - A realtime distributed messaging platform.
* [rocketmq](https://github.com/apache/rocketmq) ⭐ 22,670 | 🐛 735 | 🌐 Java | 📅 2026-12-01 - Apache RocketMQ is a distributed messaging and streaming platform with low latency, high performance and reliability, trillion-level capacity and flexible scalability.
* [gnatsd](https://github.com/nats-io/nats-server) ⭐ 21,278 | 🐛 479 | 🌐 Go | 📅 2026-12-02 - High-Performance server for NATS, the cloud native messaging system.
* [emqx](https://github.com/emqx/emqx) ⭐ 16,972 | 🐛 277 | 🌐 Erlang | 📅 2026-12-02 - EMQ X Broker - Scalable Distributed MQTT Message Broker for IoT in 5G Era.
* [pulsar](https://github.com/apache/pulsar) ⭐ 15,376 | 🐛 534 | 🌐 Java | 📅 2026-12-02 - A distributed messaging and streaming platform.
* [automq](https://github.com/AutoMQ/automq) ⭐ 10,941 | 🐛 68 | 🌐 Java | 📅 2026-12-02 - A cloud native implementation for Apache Kafka, reducing your cloud infrastructure bill by up to 90%.
* [jocko](https://github.com/travisjeffery/jocko) ⭐ 5,007 | 🐛 64 | 🌐 Go | 📅 2026-05-20 - Kafka implemented in Golang with built-in coordination (No ZK dep, single binary install, Cloud Native).
* [flume](https://github.com/apache/flume) ⭐ 2,568 | 🐛 79 | 🌐 Java | 📅 2026-12-01 - Apache Flume is a distributed, reliable, and available service for efficiently collecting, aggregating, and moving large amounts of log data.
* [eventmesh](https://github.com/WeBankFinTech/EventMesh) ⭐ 1,762 | 🐛 245 | 🌐 Java | 📅 2026-11-28 - EventMesh is a dynamic cloud-native eventing infrastructure used to decouple the application and backend middleware layer, which supports a wide range of use cases that encompass complex multi-cloud, widely distributed topologies using diverse technology stacks.
* [kubemq](https://github.com/kubemq-io/kubemq) ⭐ 662 | 🐛 5 | 🌐 Go | 📅 2023-02-18 - KubeMQ is Enterprise-grade message broker native for Docker and Kubernetes.
* [rabbitmq](https://github.com/rabbitmq) - RabbitMQ is the most widely deployed open source message broker.

[↑ Back to top](#table-of-contents)

## Service Mesh

* [istio](https://github.com/istio/istio) ⭐ 38,552 | 🐛 506 | 🌐 Go | 📅 2026-12-01 - Connect, secure, control, and observe services.
* [consul](https://github.com/hashicorp/consul) ⭐ 30,133 | 🐛 1,453 | 🌐 Go | 📅 2026-12-02 - Consul is a distributed, highly available, and data center aware solution to connect and configure applications across dynamic, distributed infrastructure.
* [linkerd2](https://github.com/linkerd/linkerd2) ⭐ 11,558 | 🐛 269 | 🌐 Go | 📅 2026-12-02 - Ultralight, security-first service mesh for Kubernetes. Main repo for Linkerd 2.x.
* [nginx-unit](https://github.com/nginx/unit) ⚠️ Archived - NGINX Unit is a new, lightweight, open source application server built to meet the demands of dynamic and distributed applications.
* [linkerd](https://github.com/linkerd/linkerd) ⭐ 5,301 | 🐛 147 | 🌐 Scala | 📅 2023-03-04 - Resilient service mesh for cloud native apps.
* [kuma](https://github.com/kumahq/kuma) ⭐ 4,024 | 🐛 107 | 🌐 Go | 📅 2026-11-30 - Universal Control Plane for your Service Mesh.
* [secretscanner](https://github.com/deepfence/SecretScanner) ⭐ 3,400 | 🐛 24 | 🌐 Go | 📅 2026-03-07 - Find secrets and passwords in container images and file systems.
* [osm](https://github.com/openservicemesh/osm) ⚠️ Archived - Open Service Mesh (OSM) is a lightweight, extensible, cloud native service mesh that allows users to uniformly manage, secure, and get out-of-the-box observability features for highly dynamic microservice environments.
* [maesh](https://github.com/containous/maesh) ⭐ 2,101 | 🐛 41 | 🌐 Go | 📅 2026-03-23 - Simpler Service Mesh.
* [sermant](https://github.com/sermant-io/Sermant) ⭐ 1,341 | 🐛 31 | 🌐 Java | 📅 2026-02-06 - A Cloud-Native Proxyless Service Mesh based on Java Bytecode Enhancement Technology.
* [merbridge](https://github.com/merbridge/merbridge) ⭐ 805 | 🐛 37 | 🌐 Go | 📅 2025-05-19 - Use eBPF to speed up your Service Mesh like crossing an Einstein-Rosen Bridge.
* [opensergo-specification](https://github.com/opensergo/opensergo-specification) ⭐ 788 | 🐛 28 | 🌐 Makefile | 📅 2024-05-22 - OpenSergo is an open, language-agnostic cloud-native service governance specification.
* [kmesh](https://github.com/kmesh-net/kmesh) ⭐ 771 | 🐛 531 | 🌐 Go | 📅 2026-11-26 - High Performance Service Mesh Data Plane Based on Programmable Kernel.
* [aeraki](https://github.com/aeraki-framework/aeraki) ⭐ 758 | 🐛 20 | 🌐 Go | 📅 2025-12-05 - Manage any layer 7 traffic in an Istio service mesh.
* [nginmesh](https://github.com/nginxinc/nginmesh) ⚠️ Archived - Service Mesh using Nginx.
* [easemesh](https://github.com/megaease/easemesh) ⭐ 517 | 🐛 14 | 🌐 Go | 📅 2024-04-01 - A service mesh implementation for connecting, control, and observe services in spring-cloud.
* [slime](https://github.com/slime-io/slime) ⭐ 424 | 🐛 30 | 🌐 Go | 📅 2025-02-26 - Slime is a CRD controller for istio.
* [amalgam8](https://github.com/amalgam8/amalgam8) ⭐ 157 | 🐛 22 | 🌐 Go | 📅 2025-08-18 - Content and Version-based Routing Fabric for Polyglot Microservices.
* [getmesh](https://github.com/tetratelabs/getmesh) ⭐ 140 | 🐛 22 | 🌐 Go | 📅 2023-09-14 - An integration, and lifecycle management CLI tool that ensures the use of supported and trusted versions of Istio.
* [servicecomb](https://github.com/ServiceComb) - ServiceComb is a microservice framework that provides an easy way to develop and deploy applications in the cloud.

[↑ Back to top](#table-of-contents)

## Service Discovery & Registry

* [apollo](https://github.com/ctripcorp/apollo) ⭐ 29,827 | 🐛 123 | 🌐 Java | 📅 2026-11-30 - Apollo is a reliable configuration management system suitable for microservice configuration management scenarios.
* [coredns](https://github.com/coredns/coredns) ⭐ 14,475 | 🐛 297 | 🌐 Go | 📅 2026-12-02 - CoreDNS is a DNS server that chains middleware.
* [zookeeper](https://github.com/apache/zookeeper) ⭐ 12,838 | 🐛 260 | 🌐 Java | 📅 2026-11-25 - Apache ZooKeeper is an effort to develop and maintain an open-source server which enables highly reliable distributed coordination.
* [eureka](https://github.com/Netflix/eureka) ⭐ 12,756 | 🐛 141 | 🌐 Java | 📅 2026-08-24 - AWS Service registry for resilient mid-tier load balancing and failover.
* [confd](https://github.com/kelseyhightower/confd) ⭐ 8,413 | 🐛 178 | 🌐 Go | 📅 2024-07-16 - Manage local application configuration files using templates and data from etcd or consul.
* [registrator](https://github.com/gliderlabs/registrator) ⭐ 4,674 | 🐛 257 | 🌐 Go | 📅 2025-05-22 - Service registry bridge for Docker with pluggable adapters.
* [vulcand](https://github.com/vulcand/vulcand) ⭐ 3,088 | 🐛 71 | 🌐 Go | 📅 2024-07-27 - Programmatic load balancer backed by Etcd.
* [polaris](https://github.com/polarismesh/polaris) ⭐ 2,570 | 🐛 110 | 🌐 Go | 📅 2025-10-14 - Service discovery and governance center for distributed and microservice architecture.
* [synapse](https://github.com/airbnb/synapse) ⭐ 2,057 | 🐛 46 | 🌐 Ruby | 📅 2023-10-21 - A transparent service discovery framework for connecting an SOA.
* [service-broker](https://github.com/openservicebrokerapi/servicebroker) ⭐ 1,487 | 🐛 28 | 🌐 Shell | 📅 2026-04-15 - Open Service Broker API Specification.
* [service-catalog](https://github.com/kubernetes-sigs/service-catalog) ⚠️ Archived - Consume services in Kubernetes using the Open Service Broker API.
* [clusterpedia](https://github.com/clusterpedia-io/clusterpedia) ⭐ 886 | 🐛 59 | 🌐 Go | 📅 2026-12-01 - Clusterpedia is used for complex resource searches across multiple clusters, support simultaneous search of a single kind of resource or multiple kinds of resources existing in multiple clusters.
* [admiral](https://github.com/istio-ecosystem/admiral) ⭐ 637 | 🐛 21 | 🌐 Go | 📅 2025-10-15 - Admiral provides automatic configuration generation, syncing and service discovery for multicluster Istio service mesh.
* [skydns](https://github.com/skynetservices/skydns1) ⭐ 522 | 🐛 5 | 🌐 Go | 📅 2017-07-08 - DNS for skynet or any other service discovery.
* [rotor](https://github.com/turbinelabs/rotor) ⭐ 306 | 🐛 3 | 🌐 Go | 📅 2019-08-08 - Rotor is a fast, lightweight bridge between your service discovery and the configuration APIs of Envoy. Rotor supports Kubernetes, Consul, AWS (EC2 and ECS), DC/OS, flat files, and even other EDS/CDS implementations.
* [kosmos](https://github.com/kosmos-io/kosmos) ⭐ 260 | 🐛 85 | 🌐 Go | 📅 2026-11-06 - The limitless expansion of Kubernetes. Make Kubernetes without boundaries.
* [steward](https://github.com/deis/steward) ⭐ 153 | 🐛 7 | 🌐 Go | 📅 2017-05-10 - The Kubernetes-native Service Broker.
* [open-service-broker-sdk](https://github.com/openshift/open-service-broker-sdk) ⭐ 30 | 🐛 0 | 🌐 Go | 📅 2017-08-11 - A starting point for creating service brokers implementing the Open Service Broker API.

[↑ Back to top](#table-of-contents)

## Networking & Connectivity

* [pingora](https://github.com/cloudflare/pingora) ⭐ 28,231 | 🐛 339 | 🌐 Rust | 📅 2026-11-23 - A library for building fast, reliable and evolvable network services.
* [cilium](https://github.com/cilium/cilium) ⭐ 25,953 | 🐛 1,056 | 🌐 Go | 📅 2026-12-02 - API-aware Networking and Security using eBPF and XDP.
* [flannel](https://github.com/coreos/flannel) ⭐ 9,571 | 🐛 25 | 🌐 Go | 📅 2026-12-01 - Flannel is a network fabric for containers, designed for Kubernetes.
* [weave](https://github.com/weaveworks/weave) ⚠️ Archived - Simple, resilient multi-host Docker networking and more.
* [cni](https://github.com/containernetworking/cni) ⭐ 6,169 | 🐛 164 | 🌐 Go | 📅 2026-10-26 - Container Network Interface - networking for Linux containers.
* [ziti](https://github.com/openziti/ziti) ⭐ 4,524 | 🐛 422 | 🌐 Go | 📅 2026-12-01 - The parent project for OpenZiti. Here you will find the executables for a fully zero trust, application embedded, programmable network.
* [hubble](https://github.com/cilium/hubble) ⭐ 4,403 | 🐛 44 | 🌐 Makefile | 📅 2026-12-01 - Hubble - Network, Service & Security Observability for Kubernetes.
* [multus](https://github.com/k8snetworkplumbingwg/multus-cni) ⭐ 2,977 | 🐛 27 | 🌐 Go | 📅 2026-11-27 - A CNI meta-plugin for multi-homed pods in Kubernetes.
* [submariner](https://github.com/submariner-io/submariner) ⭐ 2,716 | 🐛 24 | 🌐 Go | 📅 2026-12-01 - Connect all your Kubernetes clusters, no matter where they are in the world.
* [kube-router](https://github.com/cloudnativelabs/kube-router) ⭐ 2,516 | 🐛 29 | 🌐 Go | 📅 2026-12-01 - Kube-router, a turnkey solution for Kubernetes networking.
* [kube-ovn](https://github.com/alauda/kube-ovn) ⭐ 2,426 | 🐛 55 | 🌐 Go | 📅 2026-12-02 - Kube-OVN, a Kubernetes network fabric for enterprises that is rich in functions and easy in operations.
* [antrea](https://github.com/antrea-io/antrea) ⭐ 1,816 | 🐛 261 | 🌐 Go | 📅 2026-12-01 - Antrea is a Kubernetes networking based on Open vSwitch.
* [matchbox](https://github.com/poseidon/matchbox) ⭐ 1,432 | 🐛 6 | 🌐 Go | 📅 2026-11-27 - Network boot and provision Container Linux clusters (e.g. etcd3, Kubernetes, more).
* [bumblebee](https://github.com/solo-io/bumblebee) ⭐ 1,304 | 🐛 31 | 🌐 C | 📅 2026-10-30 - Get eBPF programs running from the cloud to the kernel in 1 line of bash.
* [spiderpool](https://github.com/spidernet-io/spiderpool) ⭐ 683 | 🐛 110 | 🌐 Go | 📅 2026-12-01 - Underlay and RDMA network solution of the Kubernetes, for bare metal, VM and any public cloud.
* [cni-genie](https://github.com/cni-genie/CNI-Genie) ⚠️ Archived - CNI-Genie for choosing pod network of your choice during deployment time. Supported pod networks - Calico, Flannel, Romana, Weave.
* [kubecdn](https://github.com/ilhaan/kubeCDN) ⭐ 414 | 🐛 0 | 🌐 HCL | 📅 2019-03-27 - Self-hosted CDN based on Kubernetes.
* [kubeslice](https://github.com/kubeslice/kubeslice) ⭐ 190 | 🐛 46 | 🌐 Mustache | 📅 2025-12-30 - KubeSlice enables Kubernetes pods and services to communicate seamlessly across clusters, clouds, edges, and data centers by creating logical application boundaries known as Slices.
* [knitter](https://github.com/ZTE/Knitter) ⭐ 154 | 🐛 12 | 🌐 Go | 📅 2020-09-16 - Kubernetes network solution.
* [istio-cni](https://github.com/istio/cni) ⚠️ Archived - Istio CNI to setup kubernetes pod namespaces to redirect traffic to sidecar proxy.
* [calico](https://github.com/projectcalico) - Cloud native networking and network security.
* [contiv](https://github.com/contiv) - Container networking for various use cases.

[↑ Back to top](#table-of-contents)

## Load Balancing & Ingress

* [caddy](https://github.com/caddyserver/caddy) ⭐ 79,849 | 🐛 332 | 🌐 Go | 📅 2026-12-02 - Fast, cross-platform HTTP/2 web server with automatic HTTPS.
* [traefik](https://github.com/containous/traefik) ⭐ 65,892 | 🐛 1,037 | 🌐 Go | 📅 2026-12-02 - Træfik, a modern reverse proxy.
* [nginx](https://github.com/nginx/nginx) ⭐ 34,209 | 🐛 511 | 🌐 C | 📅 2026-11-27 - Nginx is an HTTP and reverse proxy server, a mail proxy server, and a generic TCP/UDP proxy server, originally written by Igor Sysoev.
* [envoy](https://github.com/envoyproxy/envoy) ⭐ 29,336 | 🐛 1,956 | 🌐 C++ | 📅 2026-12-02 - C++ front/service proxy.
* [cloudflared](https://github.com/cloudflare/cloudflared) ⭐ 16,859 | 🐛 596 | 🌐 Go | 📅 2026-11-30 - Cloudflare Tunnel client (formerly Argo Tunnel).
* [bunkerweb](https://github.com/bunkerity/bunkerweb) ⭐ 11,345 | 🐛 198 | 🌐 Python | 📅 2026-12-02 - Open-source Web Application Firewall and reverse proxy with Kubernetes integration.
* [reverse-proxy](https://github.com/microsoft/reverse-proxy) ⭐ 9,666 | 🐛 195 | 🌐 C# | 📅 2026-11-30 - A toolkit for developing high-performance HTTP reverse proxy applications.
* [metallb](https://github.com/metallb/metallb) ⭐ 8,426 | 🐛 100 | 🌐 Go | 📅 2026-11-25 - A network load-balancer implementation for Kubernetes using standard routing protocols.
* [haproxy](https://github.com/haproxy/haproxy) ⭐ 7,030 | 🐛 406 | 🌐 C | 📅 2026-12-02 - HAProxy is a free, very fast and reliable solution offering high availability, load balancing, and proxying for TCP and HTTP-based applications.
* [katran](https://github.com/facebookincubator/katran) ⭐ 5,401 | 🐛 2 | 🌐 C | 📅 2026-12-01 - A high performance layer 4 load balancer.
* [nginx-kubernetes-ingress](https://github.com/nginxinc/kubernetes-ingress) ⭐ 5,115 | 🐛 228 | 🌐 Go | 📅 2026-12-02 - NGINX and NGINX Plus Ingress Controllers for Kubernetes.
* [ribbon](https://github.com/Netflix/ribbon) ⭐ 4,611 | 🐛 216 | 🌐 Java | 📅 2025-12-17 - Ribbon is a Inter Process Communication (remote procedure calls) library with built in software load balancers. The primary usage model involves REST calls with various serialization scheme support.
* [mosn](https://github.com/mosn/mosn) ⭐ 4,506 | 🐛 298 | 🌐 Go | 📅 2026-07-14 - MOSN is a cloud native proxy for edge or service mesh.
* [contour](https://github.com/projectcontour/contour) ⭐ 3,974 | 🐛 138 | 🌐 HTML | 📅 2026-11-29 - Contour is a Kubernetes ingress controller for Lyft's Envoy proxy.
* [skipper](https://github.com/zalando/skipper) ⭐ 3,336 | 🐛 318 | 🌐 Go | 📅 2026-12-01 - An HTTP router and reverse proxy for service composition, including use cases like Kubernetes Ingress.
* [kubernetes-ingress-controller](https://github.com/Kong/kubernetes-ingress-controller) ⭐ 2,414 | 🐛 295 | 🌐 Go | 📅 2026-11-27 - Deploy Kong in a native Kubernetes Ingress Controller.
* [gobetween](https://github.com/yyyar/gobetween) ⭐ 1,985 | 🐛 101 | 🌐 Go | 📅 2025-08-16 - Modern & minimalistic load balancer for the Cloud era.
* [loxilb](https://github.com/loxilb-io/loxilb) ⭐ 1,890 | 🐛 49 | 🌐 Go | 📅 2026-11-24 - eBPF powered cloud-native load-balancer providing efficient externalLB, clusterIP and nodePort services for Kubernetes.
* [inlets-operator](https://github.com/inlets/inlets-operator) ⭐ 1,438 | 🐛 8 | 🌐 Go | 📅 2026-10-23 - Add public LoadBalancers to your local Kubernetes clusters.
* [voyager](https://github.com/voyagermesh/voyager) ⭐ 1,351 | 🐛 118 | 🌐 Shell | 📅 2026-10-10 - Secure Ingress Controller for Kubernetes.
* [apisix-ingress-controller](https://github.com/apache/apisix-ingress-controller) ⭐ 1,152 | 🐛 28 | 🌐 Go | 📅 2026-11-30 - Ingress controller for K8s.
* [dev-proxy](https://github.com/microsoft/dev-proxy) ⭐ 855 | 🐛 19 | 🌐 C# | 📅 2026-12-02 - Dev Proxy is a command line tool that simulates real world behaviors of HTTP APIs, including Microsoft Graph, locally.
* [gimbal](https://github.com/projectcontour/gimbal) ⚠️ Archived - Heptio Gimbal is an ingress load balancing platform capable of routing traffic to multiple Kubernetes and OpenStack clusters. Built by Heptio in partnership with Actapio.
* [func-e](https://github.com/tetratelabs/func-e) ⭐ 383 | 🐛 1 | 🌐 Go | 📅 2026-11-24 - func-e (pronounced funky) makes running Envoy easy.
* [kedge](https://github.com/improbable-eng/kedge) ⚠️ Archived - kEdge - Kubernetes Edge Proxy for gRPC and HTTP Microservices.
* [kong-ingress](https://github.com/koli/kong-ingress) ⚠️ Archived - A Kubernetes Ingress for Kong.

[↑ Back to top](#table-of-contents)

## RPC Frameworks

* [brpc](https://github.com/apache/incubator-brpc) ⭐ 17,654 | 🐛 482 | 🌐 C++ | 📅 2026-12-01 - Most common RPC framework used throughout Baidu, with 600,000+ instances and 500+ kinds of services, called "baidu-rpc" inside Baidu.
* [thrift](https://github.com/apache/thrift) ⭐ 10,972 | 🐛 45 | 🌐 C++ | 📅 2026-12-01 - Apache thrift.
* [tars](https://github.com/TarsCloud/Tars) ⭐ 10,078 | 🐛 48 | 🌐 C++ | 📅 2026-07-18 - Tars is a high-performance RPC framework based on name service and Tars protocol, also integrated administration platform, and implemented hosting-service via flexible schedule.
* [finagle](https://github.com/twitter/finagle) ⭐ 8,873 | 🐛 65 | 🌐 Scala | 📅 2026-08-13 - A fault tolerant, protocol-agnostic RPC system.
* [proxygen](https://github.com/facebook/proxygen) ⭐ 8,391 | 🐛 49 | 🌐 C++ | 📅 2026-12-02 - A collection of C++ HTTP libraries including an easy to use HTTP server.
* [kitex](https://github.com/cloudwego/kitex) ⭐ 8,078 | 🐛 87 | 🌐 Go | 📅 2026-12-02 - A high-performance and strong-extensibility Golang RPC framework that helps developers build microservices.
* [sofa-rpc](https://github.com/sofastack/sofa-rpc) ⭐ 3,917 | 🐛 24 | 🌐 Java | 📅 2026-12-01 - SOFARPC is a high-performance, high-extensibility, production-level Java RPC framework.
* [sofa-bolt](https://github.com/sofastack/sofa-bolt) ⭐ 2,503 | 🐛 40 | 🌐 Java | 📅 2026-08-26 - SOFABolt is a lightweight, easy to use and high performance remoting framework based on Netty.
* [drpc](https://github.com/storj/drpc) ⭐ 1,636 | 🐛 13 | 🌐 Go | 📅 2026-12-01 - drpc is a lightweight, drop-in replacement for gRPC.
* [grpc](https://github.com/grpc) - A high performance, open source, general-purpose RPC framework.
* [rsocket](https://github.com/rsocket) - Streaming message protocol with Reactive Extension/Stream semantics.

[↑ Back to top](#table-of-contents)

## Runtimes & Platforms

* [moby](https://github.com/moby/moby) ⭐ 72,340 | 🐛 3,978 | 🌐 Go | 📅 2026-12-01 - Moby Project - a collaborative project for the container ecosystem to assemble container-based systems.
* [podman](https://github.com/containers/podman) ⭐ 33,444 | 🐛 1,008 | 🌐 Go | 📅 2026-12-02 - A tool for managing OCI containers and pods.
* [lima](https://github.com/AkihiroSuda/lima) ⭐ 22,540 | 🐛 560 | 🌐 Go | 📅 2026-12-02 - Linux virtual machines, on macOS (aka "Linux-on-Mac", "macOS subsystem for Linux", "containerd for Mac", unofficially).
* [containerd](https://github.com/containerd/containerd) ⭐ 21,554 | 🐛 569 | 🌐 Go | 📅 2026-12-01 - An open and reliable container runtime.
* [gvisor](https://github.com/google/gvisor) ⭐ 20,187 | 🐛 1,207 | 🌐 Go | 📅 2026-12-02 - Sandboxed Container Runtime.
* [rkt](https://github.com/rkt/rkt) ⚠️ Archived - Rkt is a pod-native container engine for Linux. It is composable, secure, and built on standards.
* [agones](https://github.com/googleforgames/agones) ⭐ 7,108 | 🐛 60 | 🌐 Go | 📅 2026-12-01 - Dedicated Game Server Hosting and Scaling for Multiplayer Games on Kubernetes.
* [spin](https://github.com/fermyon/spin) ⭐ 6,590 | 🐛 274 | 🌐 Rust | 📅 2026-12-01 - Spin is an open source framework for building and running fast, secure, and composable cloud microservices with WebAssembly.
* [wazero](https://github.com/tetratelabs/wazero) ⭐ 6,495 | 🐛 77 | 🌐 Go | 📅 2026-11-30 - The zero dependency WebAssembly runtime for Go developers.
* [wasm-micro-runtime](https://github.com/bytecodealliance/wasm-micro-runtime) ⭐ 6,245 | 🐛 660 | 🌐 C | 📅 2026-12-01 - WebAssembly Micro Runtime (WAMR).
* [cri-o](https://github.com/cri-o/cri-o) ⭐ 5,696 | 🐛 152 | 🌐 Go | 📅 2026-12-02 - Open Container Initiative-based implementation of Kubernetes Container Runtime Interface.
* [pouch](https://github.com/alibaba/pouch) ⭐ 4,635 | 🐛 10 | 🌐 Go | 📅 2024-08-22 - Pouch is an open-source project created to promote the container technology movement.
* [crun](https://github.com/containers/crun) ⭐ 4,256 | 🐛 49 | 🌐 C | 📅 2026-11-30 - A fast and lightweight fully featured OCI runtime and C library for running containers.
* [img](https://github.com/genuinetools/img) ⭐ 3,988 | 🐛 109 | 🌐 Go | 📅 2024-05-19 - Standalone, daemon-less, unprivileged Dockerfile and OCI compatible container image builder.
* [krustlet](https://github.com/deislabs/krustlet) ⭐ 3,598 | 🐛 165 | 🌐 Rust | 📅 2023-10-02 - Kubernetes Rust Kubelet.
* [firecracker-containerd](https://github.com/firecracker-microvm/firecracker-containerd) ⚠️ Archived - firecracker-containerd enables containerd to manage containers as Firecracker microVMs.
* [wasmcloud](https://github.com/wasmCloud/wasmCloud) ⭐ 2,497 | 🐛 97 | 🌐 Rust | 📅 2026-12-02 - wasmCloud is a universal host runtime for actors built with WebAssembly and capability providers.
* [hyperd](https://github.com/hyperhq/hyperd) ⚠️ Archived - HyperContainer Daemon.
* [openchoreo](https://github.com/openchoreo/openchoreo) ⭐ 1,941 | 🐛 325 | 🌐 Go | 📅 2026-12-02 - OpenChoreo is a developer platform for Kubernetes.
* [kuasar](https://github.com/kuasar-io/kuasar) ⭐ 1,464 | 🐛 32 | 🌐 Rust | 📅 2026-06-05 - An efficient container runtime that provides cloud-native, all-scenario multiple sandbox container solutions.
* [runwasi](https://github.com/containerd/runwasi) ⭐ 1,351 | 🐛 71 | 🌐 Rust | 📅 2026-11-20 - Facilitates running Wasm/WASI workloads managed by containerd.
* [cloud-in-a-bottle](https://github.com/cloud-in-a-bottle/cloud-in-a-bottle) ⭐ 1,250 | 🐛 9 | 🌐 Python | 📅 2026-12-01 - Self-hosted platform that builds Git-sourced apps into rootless Podman containers, each with its own subdomain and optional TCP/UDP ports.
* [railcar](https://github.com/oracle/railcar) ⚠️ Archived - RailCar: Rust implementation of the Open Containers Initiative oci-runtime.
* [virtlet](https://github.com/Mirantis/virtlet) ⭐ 764 | 🐛 7 | 🌐 Go | 📅 2020-04-18 - Kubernetes CRI implementation for running VM workloads.
* [frakti](https://github.com/kubernetes/frakti) ⚠️ Archived - The hypervisor-based container runtime for Kubernetes.
* [mocker](https://github.com/us/mocker) ⭐ 371 | 🐛 0 | 🌐 Swift | 📅 2026-10-28 - Docker-compatible container CLI for macOS, built on Apple's Containerization framework.
* [containerd-wasm-shims](https://github.com/deislabs/containerd-wasm-shims) ⚠️ Archived - Containerd shims for running WebAssembly workloads in Kubernetes.
* [kubernetes-lts](https://github.com/klts-io/kubernetes-lts) ⭐ 217 | 🐛 49 | 🌐 Shell | 📅 2026-09-30 - Kubernetes LTS(long term support).
* [forge](https://github.com/reliant-labs/forge) ⭐ 13 | 🐛 54 | 🌐 Go | 📅 2026-12-02 - Go and React framework and CLI that generates Connect RPC services from protobuf and SQL migrations and deploys them to Kubernetes, Docker Compose or host processes.
* [jokku](https://github.com/wes/jokku) ⭐ 4 | 🐛 0 | 🌐 Go | 📅 2026-10-17 - Self-hosted PaaS with Dokku's git push workflow that runs each app instance in a Firecracker microVM across a cluster.
* [katacontainers](https://katacontainers.io/) - Kata Containers is a new open source project building extremely lightweight virtual machines that seamlessly plug into the containers ecosystem.

[↑ Back to top](#table-of-contents)

## Workload Orchestration & Scheduling

* [kubernetes](https://github.com/kubernetes/kubernetes) ⭐ 129,497 | 🐛 3,313 | 🌐 Go | 📅 2026-12-02 - Production-Grade Container Scheduling and Management.
* [compose](https://github.com/docker/compose) ⭐ 39,204 | 🐛 101 | 🌐 Go | 📅 2026-12-02 - Define and run multi-container applications with Docker.
* [conductor](https://github.com/Netflix/conductor) ⚠️ Archived - Conductor is a microservices orchestration engine.
* [cluster-autoscaler](https://github.com/kubernetes/autoscaler) ⭐ 9,011 | 🐛 341 | 🌐 Go | 📅 2026-12-02 - Kubernetes Cluster Autoscaler for dynamic node scaling across cloud providers.
* [volcano](https://github.com/volcano-sh/volcano) ⭐ 6,128 | 🐛 989 | 🌐 Go | 📅 2026-12-01 - A Kubernetes Native Batch System (Project under CNCF).
* [serf](https://github.com/hashicorp/serf) ⭐ 6,085 | 🐛 108 | 🌐 Go | 📅 2026-11-24 - Service orchestration and management tool by hashicorp.
* [deis](https://github.com/deis/deis) ⚠️ Archived - Deis v1, the CoreOS and Docker PaaS: Your PaaS. Your Rules.
* [karmada](https://github.com/karmada-io/karmada) ⭐ 5,784 | 🐛 969 | 🌐 Go | 📅 2026-12-02 - Open, Multi-Cloud, Multi-Cluster Kubernetes Orchestration.
* [swarm](https://github.com/docker/classicswarm) ⚠️ Archived - Swarm: a Docker-native clustering system.
* [descheduler](https://github.com/kubernetes-sigs/descheduler) ⭐ 5,587 | 🐛 79 | 🌐 Go | 📅 2026-11-18 - Descheduler for Kubernetes.
* [kruise](https://github.com/openkruise/kruise) ⭐ 5,396 | 🐛 125 | 🌐 Go | 📅 2026-11-30 - Automate application workloads management on Kubernetes.
* [mesos](https://github.com/apache/mesos) ⭐ 5,370 | 🐛 11 | 🌐 C++ | 📅 2026-05-15 - Apache Mesos abstracts CPU, memory, storage, and other compute resources away from machines (physical or virtual), enabling fault-tolerant and elastic distributed systems to easily be built and run effectively.
* [hami](https://github.com/Project-HAMi/HAMi) ⭐ 5,197 | 🐛 42 | 🌐 Go | 📅 2026-12-02 - Heterogeneous GPU Sharing on Kubernetes.
* [marathon](https://github.com/mesosphere/marathon) ⚠️ Archived - Deploy and manage containers (including Docker) on top of Apache Mesos at scale.
* [kueue](https://github.com/kubernetes-sigs/kueue) ⭐ 3,214 | 🐛 1,007 | 🌐 Go | 📅 2026-12-02 - Kubernetes-native Job Queueing.
* [service-fabric](https://github.com/Microsoft/service-fabric) ⭐ 3,070 | 🐛 849 | 📅 2026-11-04 - Service Fabric is a distributed systems platform for packaging, deploying, and managing stateless and stateful distributed applications and containers at large scale.
* [kcp](https://github.com/kcp-dev/kcp) ⭐ 2,859 | 🐛 182 | 🌐 Go | 📅 2026-12-02 - Multi-tenant control plane for running many virtual Kubernetes clusters.
* [fleet](https://github.com/coreos/fleet) ⚠️ Archived - Fleet ties together systemd and etcd into a distributed init system.
* [koordinator](https://github.com/koordinator-sh/koordinator) ⭐ 1,788 | 🐛 225 | 🌐 Go | 📅 2026-11-30 - QoS based scheduling system for hybrid orchestration workloads on Kubernetes, bringing workloads the best layout and status.
* [eks-distro](https://github.com/aws/eks-distro) ⭐ 1,460 | 🐛 163 | 🌐 Shell | 📅 2026-12-01 - Amazon EKS Distro (EKS-D) is a Kubernetes distribution based on and used by Amazon Elastic Kubernetes Service (EKS) to create reliable and secure Kubernetes clusters.
* [ocm](https://github.com/open-cluster-management-io/OCM) ⭐ 1,147 | 🐛 60 | 🌐 Go | 📅 2026-12-01 - The open-cluster-management.io project is focused on enabling end-to-end visibility and control across your Kubernetes clusters.
* [blox](https://github.com/blox/blox) ⚠️ Archived - Open source tools for building custom schedulers on Amazon ECS.
* [kubeadmiral](https://github.com/kubewharf/kubeadmiral) ⭐ 935 | 🐛 43 | 🌐 Go | 📅 2026-05-11 - Multi-cluster Kubernetes Orchestration.
* [vamp](https://github.com/magneticio/vamp) ⚠️ Archived - Vamp - canary releasing and autoscaling for microservice systems.
* [swan](https://github.com/Dataman-Cloud/swan) ⭐ 405 | 🐛 19 | 🌐 Go | 📅 2018-01-29 - A Distributed, Highly Available Mesos Scheduler, Inspired by the design of Google Borg.
* [peon](https://github.com/Peon-sh/Peon) ⭐ 104 | 🐛 2 | 🌐 TypeScript | 📅 2026-12-02 - Open-source self-hosted Docker PaaS for deploying Git apps, Compose stacks, databases, and static sites to your own servers.
* [alameda](https://github.com/containers-ai/alameda) ⭐ 11 | 🐛 1 | 📅 2021-01-08 - Intelligent Resources Orchestrator for Kubernetes by using machine learning.
* [dcos](https://github.com/dcos) - Datacenter Operating System.

[↑ Back to top](#table-of-contents)

## Serverless Platforms

* [serverless](https://github.com/serverless/serverless) ⭐ 46,934 | 🐛 1,210 | 🌐 JavaScript | 📅 2026-12-01 - Serverless Framework – Build web, mobile and IoT applications with serverless architectures using AWS Lambda, Azure Functions, Google CloudFunctions & more!
* [firecracker](https://github.com/firecracker-microvm/firecracker) ⭐ 38,309 | 🐛 175 | 🌐 Rust | 📅 2026-12-01 - Secure and fast microVMs for serverless computing.
* [openfaas](https://github.com/openfaas/faas) ⭐ 26,276 | 🐛 31 | 🌐 Go | 📅 2026-10-23 - OpenFaaS - Serverless Functions Made Simple for Docker & Kubernetes.
* [dapr](https://github.com/dapr/dapr) ⭐ 26,236 | 🐛 520 | 🌐 Go | 📅 2026-12-02 - Dapr is a portable, event-driven, runtime for building distributed applications across cloud and edge.
* [thanos](https://github.com/thanos-io/thanos) ⭐ 14,300 | 🐛 966 | 🌐 Go | 📅 2026-11-26 - Highly available Prometheus setup with long term storage capabilities.
* [keda](https://github.com/kedacore/keda) ⭐ 10,754 | 🐛 302 | 🌐 Go | 📅 2026-12-01 - KEDA is a Kubernetes-based Event Driven Autoscaling component. It provides event driven scale for any container running in Kubernetes.
* [fission](https://github.com/fission/fission) ⭐ 8,954 | 🐛 52 | 🌐 Go | 📅 2026-12-01 - Fast Serverless Functions for Kubernetes.
* [laf](https://github.com/labring/laf) ⭐ 7,536 | 🐛 46 | 🌐 TypeScript | 📅 2026-07-30 - Laf is a cloud development platform offering ready-to-use resources like cloud functions, databases, and storage. It empowers developers to quickly unleash their creativity.
* [kubeless](https://github.com/kubeless/kubeless) ⚠️ Archived - Kubernetes Native Serverless Framework.
* [serving](https://github.com/knative/serving) ⭐ 6,136 | 🐛 167 | 🌐 Go | 📅 2026-12-01 - Kubernetes-based, scale-to-zero, request-driven compute.
* [spec](https://github.com/cloudevents/spec) ⭐ 5,968 | 🐛 25 | 🌐 Python | 📅 2026-11-20 - CloudEvents Specification.
* [fn](https://github.com/fnproject/fn) ⭐ 5,952 | 🐛 160 | 🌐 Go | 📅 2026-11-24 - The container native, cloud agnostic serverless platform.
* [nuclio](https://github.com/nuclio/nuclio) ⭐ 5,777 | 🐛 122 | 🌐 Go | 📅 2026-12-01 - High-Performance Serverless event and data processing platform.
* [tau](https://github.com/taubyte/tau) ⭐ 5,177 | 🐛 11 | 🌐 Go | 📅 2026-11-12 - Easily build Cloud Computing Platforms with features like Serverless WebAssembly Functions, Frontend Hosting, Object Storage, K/V Database, and Pub-Sub Messaging.
* [ironfunctions](https://github.com/iron-io/functions) ⭐ 3,210 | 🐛 94 | 🌐 Go | 📅 2023-09-15 - IronFunctions - the serverless microservices platform.
* [fx](https://github.com/metrue/fx) ⭐ 2,225 | 🐛 85 | 🌐 Go | 📅 2023-10-24 - Poor man's serverless framework based on Docker, Function as a Service with painless.
* [faas-netes](https://github.com/openfaas/faas-netes) ⭐ 2,172 | 🐛 38 | 🌐 Go | 📅 2026-11-19 - Enable Kubernetes as a backend for Functions as a Service (OpenFaaS).
* [serverless-devs](https://github.com/Serverless-Devs/Serverless-Devs) ⭐ 1,831 | 🐛 67 | 🌐 TypeScript | 📅 2026-02-01  - Serverless Devs developer tool.
* [openfunction](https://github.com/OpenFunction/OpenFunction) ⭐ 1,656 | 🐛 105 | 🌐 Go | 📅 2024-06-19 - Cloud Native Function-as-a-Service Platform.
* [eventing](https://github.com/knative/eventing) ⭐ 1,565 | 🐛 150 | 🌐 Go | 📅 2026-12-01 - Open source specification and implementation of Knative event binding and delivery.
* [layotto](https://github.com/mosn/layotto) ⭐ 850 | 🐛 46 | 🌐 Go | 📅 2026-12-01 - A fast and efficient cloud native application runtime.
* [riff](https://github.com/projectriff/riff) ⚠️ Archived - Riff is for functions.
* [easyfaas](https://github.com/baidu/EasyFaaS) ⭐ 609 | 🐛 9 | 🌐 Go | 📅 2022-10-20 - EasyFaaS is a stateless, high-performance function compute service engine with light dependencies, strong adaptability, and low resource usage.
* [sqoop](https://github.com/solo-io/sqoop) ⭐ 529 | 🐛 23 | 🌐 Go | 📅 2020-06-17 - The GraphQL Engine powered by Gloo.
* [dispatch](https://github.com/vmware/dispatch) ⚠️ Archived - Dispatch is a framework for deploying and managing serverless style applications.
* [osiris](https://github.com/deislabs/osiris) ⚠️ Archived - A general purpose, scale-to-zero component for Kubernetes.
* [booster](https://github.com/boostercloud/booster) ⭐ 447 | 🐛 289 | 🌐 TypeScript | 📅 2026-11-13 - Booster is a framework for building and deploying reliable and scalable event-driven serverless applications.
* [funktion](https://github.com/funktionio/funktion/) ⭐ 296 | 🐛 11 | 🌐 Go | 📅 2017-11-29 - A CLI tool for working with funktion.
* [knative-lambda-runtime](https://github.com/triggermesh/knative-lambda-runtime) ⚠️ Archived - Running AWS Lambda Functions on Knative/Kubernetes Clusters.
* [firecamp](https://github.com/cloudstax/firecamp) ⭐ 215 | 🐛 22 | 🌐 Go | 📅 2024-04-11 - Serverless Platform for the stateful services.
* [knix](https://github.com/knix-microfunctions/knix) ⚠️ Archived - KNIX MicroFunctions is a serverless computing platform that combines container-based resource isolation with a lightweight execution model using processes to significantly improve resource efficiency and decrease the function startup latency. KNIX MicroFunctions works in Knative as well as bare metal or virtual machine-based environments.
* [openwhisk](http://openwhisk.apache.org/) - Apache OpenWhisk (Incubating) is a serverless, open source cloud platform that executes functions in response to events at any scale.

[↑ Back to top](#table-of-contents)

## Kubernetes Operators

* [prometheus-operator](https://github.com/coreos/prometheus-operator) ⭐ 10,002 | 🐛 262 | 🌐 Go | 📅 2026-12-01 - Prometheus Operator creates/configures/manages Prometheus clusters atop Kubernetes.
* [kubebuilder](https://github.com/kubernetes-sigs/kubebuilder) ⭐ 9,387 | 🐛 57 | 🌐 Go | 📅 2026-12-01 - Kubebuilder - SDK for building Kubernetes APIs using CRDs.
* [operator-sdk](https://github.com/operator-framework/operator-sdk) ⭐ 7,698 | 🐛 92 | 🌐 Go | 📅 2026-10-21 - SDK for building Kubernetes applications. Provides high level APIs, useful abstractions, and project scaffolding.
* [kubevirt](https://github.com/kubevirt/kubevirt) ⭐ 7,263 | 🐛 693 | 🌐 Go | 📅 2026-12-02 - Kubernetes Virtualization Operator with API and runtime in order to define and manage virtual machines.
* [strimzi-kafka-operator](https://github.com/strimzi/strimzi-kafka-operator) ⭐ 5,990 | 🐛 183 | 🌐 Java | 📅 2026-12-02 - Apache Kafka running on Kubernetes.
* [kubeoperator](https://github.com/KubeOperator/KubeOperator) ⚠️ Archived - KubeOperator is an open source lightweight Kubernetes distribution focused on helping enterprises plan, deploy, and operate production-grade K8s clusters.
* [spark-on-k8s-operator](https://github.com/GoogleCloudPlatform/spark-on-k8s-operator) ⭐ 3,163 | 🐛 172 | 🌐 Python | 📅 2026-11-30 - Kubernetes operator for managing the lifecycle of Apache Spark applications on Kubernetes.
* [keel](https://github.com/keel-hq/keel) ⭐ 2,748 | 🐛 239 | 🌐 Go | 📅 2026-11-01 - Kubernetes Operator to automate Helm, DaemonSet, StatefulSet & Deployment updates.
* [kopf](https://github.com/nolar/kopf) ⭐ 2,664 | 🐛 181 | 🌐 Python | 📅 2026-11-29 - A Python framework to write Kubernetes operators in just few lines of code.
* [operator-lifecycle-manager](https://github.com/operator-framework/operator-lifecycle-manager) ⭐ 1,866 | 🐛 14 | 🌐 Go | 📅 2026-12-01 - A management framework for extending Kubernetes with Operators.
* [kube-green](https://github.com/kube-green/kube-green) ⭐ 1,392 | 🐛 59 | 🌐 Go | 📅 2026-09-02 - A Kubernetes operator to reduce CO2 footprint of your clusters.
* [kubegres](https://github.com/reactive-tech/kubegres) ⭐ 1,350 | 🐛 80 | 🌐 Go | 📅 2025-01-04 - Kubegres is a Kubernetes operator allowing to deploy one or many clusters of PostgreSql instances and manage databases replication, failover and backup.
* [tidb-operator](https://github.com/pingcap/tidb-operator) ⭐ 1,339 | 🐛 423 | 🌐 Go | 📅 2026-11-29 - TiDB operator creates and manages TiDB clusters running in Kubernetes.
* [kudo](https://github.com/kudobuilder/kudo) ⭐ 1,215 | 🐛 190 | 🌐 Go | 📅 2023-08-22 - Kubernetes Universal Declarative Operator (KUDO).
* [kaito](https://github.com/Azure/kaito) ⭐ 1,046 | 🐛 113 | 🌐 Go | 📅 2026-12-02 - Kubernetes AI Toolchain Operator.
* [k0smotron](https://github.com/k0sproject/k0smotron) ⭐ 762 | 🐛 56 | 🌐 Go | 📅 2026-12-02 - k0smotron is a powerful open-source tool for the efficient management of k0s Kubernetes clusters.
* [vault-secrets-operator](https://github.com/ricoberger/vault-secrets-operator) ⭐ 689 | 🐛 16 | 🌐 Go | 📅 2026-12-01 - Create Kubernetes secrets from Vault for a secure GitOps based workflow.
* [fabedge](https://github.com/FabEdge/fabedge) ⭐ 526 | 🐛 2 | 🌐 Go | 📅 2026-10-28 - Secure Edge Networking Based On Kubernetes And KubeEdge.
* [kubedirector](https://github.com/bluek8s/kubedirector) ⭐ 409 | 🐛 85 | 🌐 Go | 📅 2026-03-26 - Kubernetes Director (aka KubeDirector) for deploying and managing stateful applications on Kubernetes.
* [clickhouse-operator](https://github.com/ClickHouse/clickhouse-operator) ⭐ 325 | 🐛 19 | 🌐 Go | 📅 2026-12-01 - The official Kubernetes operator for ClickHouse that deploys and manages ClickHouse and ClickHouse Keeper clusters.
* [kubecarrier](https://github.com/kubermatic/kubecarrier) ⚠️ Archived - KubeCarrier - Service Management at Scale.
* [eunomia](https://github.com/KohlsTechnology/eunomia) ⚠️ Archived - A GitOps Operator for Kubernetes.
* [kubevirtbmc](https://github.com/kubevirtbmc/kubevirtbmc) ⭐ 131 | 🐛 24 | 🌐 Go | 📅 2026-11-19 - A Kubernetes operator of virtual BMCs that provide Redfish and IPMI services for KubeVirt virtual machines.
* [gateway-operator](https://github.com/kong/gateway-operator) ⭐ 110 | 🐛 241 | 🌐 Go | 📅 2026-12-02 - Kong Gateway Operator is a Kubernetes Operator that can manage your Kong Ingress Controller, Kong Gateway Data Planes, or both together when running on Kubernetes.
* [agenttier](https://github.com/agenttier/agenttier) ⭐ 46 | 🐛 29 | 🌐 Go | 📅 2026-10-18 - Kubernetes-native operator that manages isolated, persistent sandboxes for human developers and AI agents through Sandbox CRDs, with built-in governance, warm-pod pool, and a streaming agent-mode REST API.
* [xline-operator](https://github.com/xline-kv/xline-operator) ⭐ 16 | 🐛 3 | 🌐 Go | 📅 2024-02-19 - A powerful tool designed to automate the process of bootstrapping, monitoring, snapshotting, and recovering an xline cluster on Kubernetes.
* [bank-vaults](https://github.com/banzaicloud/bank-vaults) ⚠️ Archived - A Vault swiss-army knife: a K8s operator, Go client with automatic token renewal, automatic configuration, multiple unseal options and more. A CLI tool to init, unseal and configure Vault (auth methods, secret engines). Direct secret injection into Pods.
* [jupyter-notebook-validator-operator](https://github.com/tosin2013/jupyter-notebook-validator-operator) ⭐ 3 | 🐛 17 | 🌐 Go | 📅 2026-10-31 - Validates Jupyter notebooks on Kubernetes/OpenShift (Papermill, golden outputs, Git, model validation).

[↑ Back to top](#table-of-contents)

## Edge & IoT

* [k3s](https://github.com/k3s-io/k3s) ⭐ 34,603 | 🐛 111 | 🌐 Go | 📅 2026-12-01 - Lightweight Kubernetes.
* [kubeedge](https://github.com/kubeedge/kubeedge) ⭐ 7,647 | 🐛 1,467 | 🌐 Go | 📅 2026-11-28 - Kubernetes Native Edge Computing Framework (project under CNCF).
* [k0s](https://github.com/k0sproject/k0s) ⭐ 6,628 | 🐛 267 | 🌐 Go | 📅 2026-12-02 - Zero Friction Kubernetes.
* [openyurt](https://github.com/openyurtio/openyurt) ⭐ 2,008 | 🐛 129 | 🌐 Go | 📅 2026-11-30 - Extending your native Kubernetes to edge(project under CNCF).
* [baetyl](https://github.com/baetyl/baetyl) ⭐ 1,899 | 🐛 9 | 🌐 Go | 📅 2024-05-11 - Extend cloud computing, data and service seamlessly to edge devices.
* [kairos](https://github.com/kairos-io/kairos) ⭐ 1,878 | 🐛 499 | 🌐 Go | 📅 2026-12-02 - The immutable Linux meta-distribution for edge Kubernetes.
* [iotedge](https://github.com/Azure/iotedge) ⭐ 1,511 | 🐛 111 | 🌐 C# | 📅 2026-12-01 - The IoT Edge OSS project.
* [akri](https://github.com/project-akri/akri) ⭐ 1,267 | 🐛 101 | 🌐 Rust | 📅 2026-10-27 - A Kubernetes Resource Interface for the Edge.
* [superedge](https://github.com/superedge/superedge) ⭐ 1,070 | 🐛 39 | 🌐 Go | 📅 2024-02-20 - An edge-native container management system for edge computing.
* [eliot](https://github.com/ernoaapa/eliot) ⭐ 267 | 🐛 10 | 🌐 Go | 📅 2018-12-18 - Open source system for managing containerized applications in IoT device.
* [octopus](https://github.com/cnrancher/octopus) ⚠️ Archived - Lightweight device management system for Kubernetes/k3s.

[↑ Back to top](#table-of-contents)

## Observability & Monitoring

* [grafana](https://github.com/grafana/grafana) ⭐ 78,404 | 🐛 3,238 | 🌐 Go | 📅 2026-12-02 - The tool for beautiful monitoring and metric analytics & dashboards for Graphite, InfluxDB & Prometheus & More.
* [prometheus](https://github.com/prometheus/prometheus) ⭐ 68,100 | 🐛 1,179 | 🌐 Go | 📅 2026-12-01 - The Prometheus monitoring system and time series database.
* [kibana](https://github.com/elastic/kibana) ⭐ 21,403 | 🐛 14,622 | 🌐 TypeScript | 📅 2026-12-02 - Kibana analytics and search dashboard for Elasticsearch.
* [cadvisor](https://github.com/google/cadvisor) ⭐ 19,563 | 🐛 81 | 🌐 Go | 📅 2026-11-20 - Analyzes resource usage and performance characteristics of running containers.
* [docker-elk](https://github.com/deviantony/docker-elk) ⭐ 18,384 | 🐛 5 | 🌐 Shell | 📅 2026-12-02 - The ELK stack powered by Docker and Compose.
* [victoriametrics](https://github.com/VictoriaMetrics/VictoriaMetrics) ⭐ 18,281 | 🐛 803 | 🌐 Go | 📅 2026-12-02 - VictoriaMetrics: fast, cost-effective monitoring solution and time series database.
* [statsd](https://github.com/statsd/statsd) ⭐ 18,078 | 🐛 94 | 🌐 JavaScript | 📅 2025-05-20 - Daemon for easy but powerful stats aggregation.
* [nightingale](https://github.com/ccfos/nightingale) ⭐ 13,541 | 🐛 214 | 🌐 Go | 📅 2026-12-02 - Self-hosted alerting for metrics, logs, and databases, with a built-in AI agent and MCP server.
* [kubeshark](https://github.com/kubeshark/kubeshark) ⭐ 12,152 | 🐛 153 | 🌐 Go | 📅 2026-11-24 - The API traffic viewer for Kubernetes providing deep visibility into all API traffic and payloads going in, out and across containers and pods inside a Kubernetes cluster. Think TCPDump and Wireshark re-invented for Kubernetes.
* [highlight](https://github.com/highlight/highlight) ⭐ 9,397 | 🐛 597 | 🌐 TypeScript | 📅 2026-10-23 - The open source, full-stack monitoring platform. Error monitoring, session replay, logging and more.
* [opentelemetry-collector](https://github.com/open-telemetry/opentelemetry-collector) ⭐ 7,827 | 🐛 700 | 🌐 Go | 📅 2026-12-02 - Vendor-neutral telemetry pipelines for metrics, logs, and traces.
* [pixie](https://github.com/pixie-io/pixie) ⭐ 6,567 | 🐛 402 | 🌐 C++ | 📅 2026-11-09 - Instant Kubernetes-Native Application Observability.
* [kube-state-metrics](https://github.com/kubernetes/kube-state-metrics) ⭐ 6,247 | 🐛 105 | 🌐 Go | 📅 2026-12-02 - Add-on agent to generate and expose cluster-level metrics.
* [octant](https://github.com/vmware-tanzu/octant) ⚠️ Archived - Highly extensible platform for developers to better understand the complexity of Kubernetes clusters.
* [scope](https://github.com/weaveworks/scope) ⭐ 5,902 | 🐛 455 | 🌐 Go | 📅 2023-07-07 - Monitoring, visualisation & management for Docker & Kubernetes.
* [cortex](https://github.com/cortexproject/cortex) ⭐ 5,884 | 🐛 288 | 🌐 Go | 📅 2026-12-01 - A multitenant, horizontally scalable Prometheus as a Service.
* [tetragon](https://github.com/cilium/tetragon) ⭐ 5,255 | 🐛 334 | 🌐 C | 📅 2026-12-02 - eBPF-based Security Observability and Runtime Enforcement.
* [parca](https://github.com/parca-dev/parca) ⭐ 5,029 | 🐛 221 | 🌐 TypeScript | 📅 2026-11-30 - Continuous profiling for analysis of CPU and memory usage, down to the line number and throughout time. Saving infrastructure cost, improving performance, and increasing reliability.
* [elasticsearch-hq](https://github.com/ElasticHQ/elasticsearch-HQ) ⭐ 4,987 | 🐛 82 | 🌐 JavaScript | 📅 2024-01-31 - Monitoring and Management Web Application for ElasticSearch instances and clusters.
* [deepflow](https://github.com/deepflowys/deepflow) ⭐ 4,334 | 🐛 305 | 🌐 Go | 📅 2026-12-02 - A highly automated observability platform.
* [metaflow](https://github.com/metaflowys/metaflow) ⭐ 4,334 | 🐛 305 | 🌐 Go | 📅 2026-12-02 - MetaFlow is an automated observability platform for cloud-native developers.
* [vizceral](https://github.com/Netflix/vizceral) ⭐ 4,100 | 🐛 54 | 🌐 JavaScript | 📅 2023-11-28 - WebGL visualization for displaying animated traffic graphs.
* [kiali](https://github.com/kiali/kiali) ⭐ 3,651 | 🐛 89 | 🌐 Go | 📅 2026-12-02 - Kiali project to help istio service mesh observability.
* [open-falcon](https://github.com/XiaoMi/open-falcon) ⭐ 3,016 | 🐛 32 | 📅 2018-07-05 - Enterprise Internet monitoring system from Xiaomi.
* [inspektor-gadget](https://github.com/inspektor-gadget/inspektor-gadget) ⭐ 2,984 | 🐛 439 | 🌐 C | 📅 2026-12-02 - The eBPF tool and systems inspection framework for Kubernetes, containers and Linux hosts.
* [goldpinger](https://github.com/bloomberg/goldpinger) ⭐ 2,746 | 🐛 38 | 🌐 JavaScript | 📅 2026-10-05 - Debugging tool for Kubernetes which tests and displays connectivity between nodes in the cluster.
* [ebpftop](https://github.com/Netflix/bpftop) ⭐ 2,716 | 🐛 5 | 🌐 C | 📅 2026-11-04 - bpftop provides a dynamic real-time view of running eBPF programs. It displays the average runtime, events per second, and estimated total CPU % for each program.
* [perses](https://github.com/perses/perses) ⭐ 2,566 | 🐛 268 | 🌐 Go | 📅 2026-12-01 - The CNCF candidate for observability visualisation.
* [naftis](https://github.com/XiaoMi/naftis) ⭐ 1,879 | 🐛 30 | 🌐 Go | 📅 2023-08-19 - An excellent dashboard for Istio built with love.
* [kube-ops-view](https://github.com/hjacobs/kube-ops-view) ⚠️ Archived - Kubernetes Operational View - read-only system dashboard for multiple K8s clusters.
* [kepler](https://github.com/sustainable-computing-io/kepler) ⭐ 1,609 | 🐛 77 | 🌐 Go | 📅 2026-12-02 - Kepler (Kubernetes-based Efficient Power Level Exporter) uses eBPF to probe performance counters and other system stats, use ML models to estimate workload energy consumption based on these stats, and exports them as Prometheus metrics.
* [sloop](https://github.com/salesforce/sloop) ⭐ 1,586 | 🐛 60 | 🌐 Go | 📅 2026-02-17 - Kubernetes History Visualization.
* [kindling](https://github.com/Kindling-project/kindling) ⭐ 1,062 | 🐛 28 | 🌐 Go | 📅 2026-11-17 - eBPF-based CloudNative Monitor tool.
* [owl](https://github.com/TalkingData/owl) ⭐ 836 | 🐛 6 | 🌐 Go | 📅 2026-04-16 - Distributed monitoring system from TalkingData.
* [tobs](https://github.com/timescale/tobs) ⚠️ Archived - tobs - The Observability Stack for Kubernetes. Easy install of a full observability stack into a k8s cluster with a CLI tool or Helm charts.
* [nexclipper](https://github.com/NexClipper/NexClipper) ⭐ 563 | 🐛 8 | 🌐 Go | 📅 2023-05-05 - An open source software for monitoring Kubernetes and containers.
* [kubenurse](https://github.com/postfinance/kubenurse) ⭐ 502 | 🐛 10 | 🌐 Go | 📅 2026-11-30 - Kubernetes network monitoring.
* [sofa-lookout](https://github.com/sofastack/sofa-lookout) ⭐ 373 | 🐛 37 | 🌐 Java | 📅 2023-12-01 - Lookout can help you to measure and monitor the status of the target system with its multi-dimensional metrics.
* [vistio](https://github.com/nmnellis/vistio) ⭐ 370 | 🐛 5 | 🌐 JavaScript | 📅 2018-10-20 - Visualize your Istio mesh using Netflix's Vizceral.
* [monosi](https://github.com/monosidev/monosi) ⭐ 326 | 🐛 32 | 🌐 Python | 📅 2022-09-25 - Open source data observability platform.
* [kelemetry](https://github.com/kubewharf/kelemetry) ⭐ 279 | 🐛 19 | 🌐 Go | 📅 2025-11-20 - Global control plane tracing for Kubernetes.
* [kubernetes-zabbix](https://github.com/monitoringartist/kubernetes-zabbix) ⭐ 267 | 🐛 0 | 📅 2018-12-14 - Kubernetes Zabbix/Grafana cluster (bare metal, Google Computer Engine - GCE, Google Container Engine - GKE).
* [hawkular-metrics](https://github.com/hawkular/hawkular-metrics) ⚠️ Archived - Time Series Metrics Engine based on Cassandra.
* [starship](https://github.com/tricorder-observability/Starship) ⭐ 161 | 🐛 90 | 🌐 Go | 📅 2023-04-06 - Next-generation Observability platform built with eBPF+WASM.
* [lake](https://github.com/merico-dev/lake) ⭐ 137 | 🐛 0 | 🌐 Go | 📅 2025-07-17 - Data lake for dev.
* [middleware](https://github.com/middleware-labs/mw-agent) ⭐ 79 | 🐛 5 | 🌐 Go | 📅 2026-12-02 - Full-stack observability platform with SRE agent.
* [solidping](https://github.com/fclairamb/solidping) ⭐ 75 | 🐛 7 | 🌐 Go | 📅 2026-12-02 - Uptime and synthetic monitoring with status pages, in-cluster private agents and a Helm chart.
* [istio-ui](https://github.com/jukylin/istio-ui) ⭐ 52 | 🐛 1 | 🌐 JavaScript | 📅 2018-10-24 - Istio config management backend.
* [topic](https://github.com/yurirocha15/topic) ⭐ 3 | 🐛 0 | 🌐 Go | 📅 2026-11-14 - Top-like terminal UI that runs inside a container or Kubernetes pod and reports usage against the container's cgroup limits.
* [searchlight](https://github.com/searchlight/searchlight) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2024-05-02 - Alerts for Kubernetes.

[↑ Back to top](#table-of-contents)

## Logging

* [elasticsearch](https://github.com/elastic/elasticsearch) ⭐ 78,922 | 🐛 6,768 | 🌐 Java | 📅 2026-12-02 - Open Source, Distributed, RESTful Search Engine.
* [loki](https://github.com/grafana/loki) ⭐ 29,320 | 🐛 1,052 | 🌐 Go | 📅 2026-12-02 - Like Prometheus, but for logs.
* [vector](https://github.com/vectordotdev/vector) ⭐ 23,039 | 🐛 2,608 | 🌐 Rust | 📅 2026-12-02 - High-performance observability data router for logs, metrics, and traces.
* [telegraf](https://github.com/influxdata/telegraf) ⭐ 17,931 | 🐛 427 | 🌐 Go | 📅 2026-12-02 - The plugin-driven server agent for collecting & reporting metrics.
* [fluentd](https://github.com/fluent/fluentd) ⭐ 13,631 | 🐛 130 | 🌐 Ruby | 📅 2026-12-02 - Fluentd: Unified Logging Layer (project under CNCF).
* [beats](https://github.com/elastic/beats) ⭐ 12,658 | 🐛 1,136 | 🌐 Go | 📅 2026-12-02 - Beats - Lightweight shippers for Elasticsearch & Logstash.
* [quickwit](https://github.com/quickwit-oss/quickwit) ⭐ 11,834 | 🐛 870 | 🌐 Rust | 📅 2026-12-02 - Open-source & cloud-native log management & analytics.
* [fluent-bit](https://github.com/fluent/fluent-bit) ⭐ 8,224 | 🐛 908 | 🌐 C | 📅 2026-12-02 - Fast and Lightweight Log/Data Forwarder for Linux, BSD and macOS.
* [heapster](https://github.com/kubernetes-retired/heapster) ⚠️ Archived - Compute Resource Usage Analysis and Monitoring of Container Clusters.
* [log-pilot](https://github.com/AliyunContainerService/log-pilot) ⚠️ Archived - Collect logs in docker containers.
* [loggie](https://github.com/loggie-io/loggie/) ⭐ 1,329 | 🐛 160 | 🌐 Go | 📅 2024-07-25 - A lightweight, cloud-native data transfer agent and aggregator.
* [dagger](https://github.com/CloudmindsRobot/dagger) ⭐ 253 | 🐛 4 | 🌐 Vue | 📅 2021-03-05 - Dagger is a log query and management system based on Loki.
* [collectbeat](https://github.com/eBay/collectbeat) ⚠️ Archived - Beats with discovery capabilities for environments like Kubernetes.
* [egg](https://github.com/ducc/egg) ⭐ 14 | 🐛 1 | 🌐 Go | 📅 2021-02-25 - The simple error aggregator.
* [flume](http://flume.apache.org/) - Flume is a distributed, reliable, and available service for efficiently collecting, aggregating, and moving large amounts of log data.

[↑ Back to top](#table-of-contents)

## Tracing & Profiling

* [sentry](https://github.com/getsentry/sentry) ⭐ 45,917 | 🐛 2,243 | 🌐 Python | 📅 2026-12-02 - Sentry is a cross-platform crash reporting and aggregation platform.
* [skywalking](https://github.com/apache/skywalking) ⭐ 25,040 | 🐛 38 | 🌐 Java | 📅 2026-12-01 - An APM system for tracing, monitoring, diagnosing distributed systems, especially based on microservices, cloud native and container.
* [jaeger](https://github.com/jaegertracing/jaeger) ⭐ 23,479 | 🐛 591 | 🌐 Go | 📅 2026-12-02 - Jaeger, a Distributed Tracing System.
* [zipkin](https://github.com/openzipkin/zipkin) ⭐ 17,482 | 🐛 176 | 🌐 Java | 📅 2026-11-18 - Zipkin is a distributed tracing system.
* [pinpoint](https://github.com/naver/pinpoint) ⭐ 13,876 | 🐛 470 | 🌐 Java | 📅 2026-12-02 - Pinpoint is an open source APM (Application Performance Management) tool for large-scale distributed systems written in Java.
* [opentelemetry](https://github.com/open-telemetry/opentelemetry-specification) ⭐ 4,411 | 🐛 280 | 🌐 Makefile | 📅 2026-12-01 - An observability framework for cloud-native software.
* [appdash](https://github.com/sourcegraph/appdash) ⚠️ Archived - Application tracing system for Go, based on Google's Dapper.
* [sofa-tracker](https://github.com/sofastack/sofa-tracer) ⭐ 1,126 | 🐛 53 | 🌐 Java | 📅 2026-11-09 - SOFATracer is a component for the distributed system call trace. And through a unified traceId logging the logs of various network calls in the invoking link . These logs can be used for quick discovery of faults, service governance, etc.
* [opencensus](https://github.com/census-instrumentation) - A single distribution of libraries that automatically collect traces and metrics from your app, display them locally, and send them to any backend.
* [opentracing](https://github.com/opentracing) - Consistent, expressive, vendor-neutral APIs for distributed tracing and context propagation.

[↑ Back to top](#table-of-contents)

## Security & Compliance

* [trivy](https://github.com/aquasecurity/trivy) ⭐ 39,958 | 🐛 364 | 🌐 Go | 📅 2026-12-02 - Scanner for vulnerabilities in container images, file systems, and Git repositories, as well as for configuration issues and hard-coded secrets.
* [keycloak](https://github.com/keycloak/keycloak) ⭐ 38,180 | 🐛 3,694 | 🌐 Java | 📅 2026-12-02 - Open Source Identity and Access Management For Modern Applications and Services.
* [vault](https://github.com/hashicorp/vault) ⭐ 36,583 | 🐛 1,503 | 🌐 Go | 📅 2026-12-01 - A tool for managing secrets.
* [teleport](https://github.com/gravitational/teleport) ⭐ 21,157 | 🐛 3,255 | 🌐 Go | 📅 2026-12-01 - Certificate authority and access plane for SSH, Kubernetes, web apps, databases and desktops.
* [supertokens-core](https://github.com/supertokens/supertokens-core) ⭐ 15,344 | 🐛 157 | 🌐 Java | 📅 2026-11-27 - Open source alternative to Auth0 / Firebase Auth / AWS Cognito.
* [casdoor](https://github.com/casdoor/casdoor) ⭐ 15,010 | 🐛 91 | 🌐 Go | 📅 2026-12-01 - Identity and access management (IAM) and single sign-on server with OIDC, OAuth 2.0, SAML, CAS, LDAP, RADIUS, SCIM and MFA, with a web UI and a Helm chart
* [cert-manager](https://github.com/jetstack/cert-manager) ⭐ 14,187 | 🐛 285 | 🌐 Go | 📅 2026-12-01 - Automatically provision and manage TLS certificates in Kubernetes.
* [kratos](https://github.com/ory/kratos) ⭐ 14,015 | 🐛 242 | 🌐 Go | 📅 2026-07-29 - Next-gen identity server (think Auth0, Okta, Firebase) with Ory-hardened authentication, MFA, FIDO2, profile management, identity schemas, social sign in, registration, account recovery, service-to-service and IoT auth. Can work as an OAuth2 / OpenID Connect Provider. Golang, headless, API-only - without templating or theming headaches.
* [grype](https://github.com/anchore/grype) ⭐ 13,389 | 🐛 492 | 🌐 Go | 📅 2026-12-01 - A vulnerability scanner for container images and filesystems.
* [opa](https://github.com/open-policy-agent/opa) ⭐ 12,553 | 🐛 285 | 🌐 Go | 📅 2026-12-02 - An open source project to policy-enable your service.
* [kubescape](https://github.com/armosec/kubescape) ⭐ 12,027 | 🐛 104 | 🌐 Go | 📅 2026-12-02 - Kubescape is the first tool for testing if Kubernetes is deployed securely as defined in Kubernetes Hardening Guidance by to NSA and CISA.
* [dex](https://github.com/dexidp/dex) ⭐ 11,287 | 🐛 557 | 🌐 Go | 📅 2026-12-01 - OpenID Connect Identity (OIDC) and OAuth 2.0 Provider with Pluggable Connectors.
* [clair](https://github.com/quay/clair) ⭐ 11,106 | 🐛 59 | 🌐 Go | 📅 2026-12-01 - Vulnerability Static Analysis for Containers.
* [syft](https://github.com/anchore/syft) ⭐ 10,014 | 🐛 781 | 🌐 Go | 📅 2026-11-27 - CLI tool and library for generating a Software Bill of Materials from container images and filesystems.
* [docker-bench-security](https://github.com/docker/docker-bench-security) ⭐ 9,717 | 🐛 28 | 🌐 Shell | 📅 2026-06-04 - The Docker Bench for Security is a script that checks for dozens of common best-practices around deploying Docker containers in production.
* [falco](https://github.com/falcosecurity/falco) ⭐ 9,637 | 🐛 61 | 🌐 C++ | 📅 2026-11-30 - Behavioral Activity Monitoring With Container Support.
* [firezone](https://github.com/firezone/firezone) ⭐ 9,209 | 🐛 420 | 🌐 Elixir | 📅 2026-12-02 - VPN server and Linux firewall built on WireGuard®. Supports SSO, MFA, and user-scoped access rules.
* [checkov](https://github.com/bridgecrewio/checkov/) ⭐ 9,191 | 🐛 295 | 🌐 Python | 📅 2026-12-02 - A static analysis tool for infrastructure as code - to prevent misconfigs at build time.
* [kyverno](https://github.com/kyverno/kyverno/) ⭐ 8,403 | 🐛 806 | 🌐 Go | 📅 2026-12-02 - Kubernetes Native Policy Management.
* [kube-bench](https://github.com/aquasecurity/kube-bench) ⭐ 8,282 | 🐛 114 | 🌐 Go | 📅 2026-11-30 - The Kubernetes Bench for Security is a Go application that checks whether Kubernetes is deployed according to security best practices.
* [external-secrets](https://github.com/external-secrets/external-secrets) ⭐ 6,974 | 🐛 394 | 🌐 Go | 📅 2026-12-02 - Sync secrets from external stores like AWS Secrets Manager or Vault into Kubernetes.
* [cosign](https://github.com/sigstore/cosign) ⭐ 6,497 | 🐛 159 | 🌐 Go | 📅 2026-12-01 - Container signing, verification, and provenance powered by Sigstore.
* [opal](https://github.com/permitio/opal) ⭐ 5,527 | 🐛 70 | 🌐 Python | 📅 2026-11-30 - An administration layer for Policy Engines, detecting changes to both policy and policy data in real time and pushing live updates to your agents.
* [pomerium](https://github.com/pomerium/pomerium/) ⭐ 5,124 | 🐛 181 | 🌐 Go | 📅 2026-12-02 - Pomerium is a zero-trust context and identity aware access gateway inspired by BeyondCorp.
* [coraza](https://github.com/corazawaf/coraza) ⭐ 4,072 | 🐛 160 | 🌐 Go | 📅 2026-12-02 - OWASP Coraza WAF is a golang modsecurity compatible web application firewall library.
* [notary](https://github.com/theupdateframework/notary) ⚠️ Archived - Notary is a Docker project that allows anyone to have trust over arbitrary collections of data.
* [authenticator](https://github.com/kubernetes-sigs/aws-iam-authenticator) ⭐ 2,339 | 🐛 20 | 🌐 Go | 📅 2026-11-24 - A tool for using AWS IAM credentials to authenticate to a Kubernetes cluster.
* [kube-lego](https://github.com/jetstack/kube-lego) ⚠️ Archived - Automatically request certificates for Kubernetes Ingress resources from Let's Encrypt.
* [goldfish](https://github.com/Caiyeon/goldfish) ⚠️ Archived - A HashiCorp Vault UI panel written with VueJS and Vault native Go API.
* [kube2iam](https://github.com/jtblin/kube2iam) ⭐ 2,040 | 🐛 14 | 🌐 HTML | 📅 2026-05-08 - kube2iam provides different AWS IAM roles for pods running on Kubernetes.
* [spiffe](https://github.com/spiffe/spiffe) ⭐ 1,918 | 🐛 71 | 🌐 Shell | 📅 2026-12-01 - The SPIFFE Project.
* [cedar](https://github.com/cedar-policy/cedar) ⭐ 1,915 | 🐛 183 | 🌐 Rust | 📅 2026-12-02 - Core implementation of the Cedar language.
* [grafeas](https://github.com/Grafeas/Grafeas) ⭐ 1,569 | 🐛 62 | 🌐 Go | 📅 2026-10-26 - Cloud artifact metadata CRUD API and resource specifications.
* [kubesec](https://github.com/controlplaneio/kubesec) ⭐ 1,491 | 🐛 28 | 🌐 Go | 📅 2026-10-08 - Security risk analysis for Kubernetes resources.
* [trivy-action](https://github.com/aquasecurity/trivy-action) ⭐ 1,483 | 🐛 181 | 🌐 Shell | 📅 2026-12-01 - Runs Trivy as GitHub action to scan your Docker container image for vulnerabilities.
* [infra](https://github.com/infrahq/infra) ⭐ 1,472 | 🐛 27 | 🌐 Go | 📅 2026-12-01 - Infra provides authentication and access management to servers and Kubernetes clusters.
* [kubiscan](https://github.com/cyberark/KubiScan) ⭐ 1,438 | 🐛 7 | 🌐 Python | 📅 2025-05-25 - A tool to scan Kubernetes cluster for risky permissions.
* [topaz](https://github.com/aserto-dev/topaz) ⭐ 1,370 | 🐛 11 | 🌐 Go | 📅 2026-12-01 - Cloud-native authorization for modern applications and APIs.
* [neuvector](https://github.com/neuvector/neuvector) ⭐ 1,361 | 🐛 307 | 🌐 Go | 📅 2026-12-01 - Kubernetes-native container security platform.
* [darkmoon](https://github.com/ASCIT31/Dark-Moon) ⭐ 1,336 | 🐛 6 | 🌐 Python | 📅 2026-11-22 - Open source autonomous AI penetration testing platform that orchestrates 80+ offensive tools via Markdown playbooks, with a proof trail per finding.
* [in-toto](https://github.com/in-toto/in-toto) ⭐ 1,060 | 🐛 71 | 🌐 Python | 📅 2026-08-27 - in-toto is a framework to protect supply chain integrity.
* [tracekit](https://github.com/Cygnux-Labs/Tracekit) ⭐ 1,021 | 🐛 69 | 🌐 Python | 📅 2026-12-02 - Policy gate and signed record for AI agent tool calls, run as a Kubernetes sidecar or a central signer: it allows, denies or holds each call for a person and writes a hash-chained log that verifies offline.
* [kubed](https://github.com/appscode/kubed) ⭐ 1,015 | 🐛 54 | 🌐 Go | 📅 2026-10-10 - A Kubernetes Cluster Operator Daemon.
* [trousseau](https://github.com/oleiade/trousseau) ⭐ 954 | 🐛 20 | 🌐 Go | 📅 2026-09-23 - File based encrypted key-value store.
* [kamus](https://github.com/Soluto/kamus) ⚠️ Archived - An open source, git-ops, zero-trust secret encryption and decryption solution for Kubernetes applications.
* [kritis](https://github.com/grafeas/kritis) ⭐ 707 | 🐛 86 | 🌐 Go | 📅 2026-09-01 - Deploy-time Policy Enforcer for Kubernetes applications.
* [guard](https://github.com/appscode/guard) ⭐ 618 | 🐛 56 | 🌐 Go | 📅 2026-10-28 - Kubernetes Authentication WebHook Server.
* [trust-manager](https://github.com/cert-manager/trust-manager) ⭐ 410 | 🐛 49 | 🌐 Go | 📅 2026-11-29 - trust-manager is an operator for distributing trust bundles across a Kubernetes cluster.
* [rback](https://github.com/team-soteria/rback) ⭐ 400 | 🐛 8 | 🌐 Go | 📅 2021-01-04 - RBAC in Kubernetes visualizer.
* [dockscan](https://github.com/kost/dockscan) ⭐ 219 | 🐛 1 | 🌐 Ruby | 📅 2016-08-27 - Dockscan is security vulnerability and audit scanner for Docker installations.
* [rond](https://github.com/rond-authz/rond) ⭐ 161 | 🐛 36 | 🌐 Go | 📅 2026-11-26 - A lightweight container for distributed security policy evaluation.
* [vilicus](https://github.com/edersonbrilhante/vilicus) ⭐ 86 | 🐛 16 | 🌐 SCSS | 📅 2023-01-07 - Vilicus is an open source tool that orchestrates security scans of container images(docker/oci) and centralizes all results into a database for further analysis and metrics.
* [brood-box](https://github.com/stacklok/brood-box) ⭐ 82 | 🐛 14 | 🌐 Go | 📅 2026-12-01 - CLI tool for running coding agents inside hardware-isolated microVMs with workspace snapshot isolation and egress control.
* [cloud-audit](https://github.com/gebalamariusz/cloud-audit) ⭐ 75 | 🐛 11 | 🌐 Python | 📅 2026-10-14 - Fast, opinionated AWS security scanner with 47 curated checks. Each finding includes copy-paste remediation in AWS CLI and Terraform. Features attack chain detection and a diff command for CI/CD pipeline gating.
* [drydock](https://github.com/zuBux/drydock) ⭐ 66 | 🐛 2 | 🌐 Python | 📅 2016-05-13 - Drydock provides a flexible way of assessing the security of your Docker daemon configuration and containers using editable audit templates.
* [awacs](https://github.com/socketkit/awacs) ⭐ 51 | 🐛 8 | 🌐 JavaScript | 📅 2023-08-15 - Next-gen behavior analysis server (think Mixpanel, Google Analytics) with built-in encryption.
* [agent-evidence-vectors](https://github.com/probityai/agent-evidence-vectors) ⭐ 36 | 🐛 49 | 🌐 Python | 📅 2026-12-02 - Conformance vectors and a reference Go verifier for in-toto attestations of AI agent execution, plus SCITT/COSE carriage vectors that keep their own checker until the verifier reads them.
* [go-microvm](https://github.com/stacklok/go-microvm) ⭐ 35 | 🐛 10 | 🌐 Go | 📅 2026-11-28 - Go framework for running OCI images as microVMs via libkrun with embedded runtime, rootfs management, and guest networking.
* [locke](https://github.com/sky-cloak/locke) ⭐ 29 | 🐛 2 | 🌐 Java | 📅 2026-11-03 - Keycloak distribution that can run its cache on Redis instead of embedded Infinispan
* [galadriel](https://github.com/HewlettPackard/galadriel) ⚠️ Archived - SPIFFE Federation the easy way.
* [segspec](https://github.com/dormstern/segspec) ⭐ 16 | 🐛 0 | 🌐 Go | 📅 2026-05-06 - Extracts network dependencies from application config files and generates Kubernetes NetworkPolicies with evidence tracing.
* [agent-evidence-admission](https://github.com/probityai/agent-evidence-admission) ⚠️ Archived - Kubernetes admission policies for OPA/Rego, Kyverno, and sigstore policy-controller that admit or refuse a workload on the in-toto agent execution evidence attached to its image.
* [kubernetes-supply-chain-admission](https://github.com/heyvaldemar/kubernetes-supply-chain-admission) ⭐ 1 | 🐛 0 | 🌐 Python | 📅 2026-12-02 - Kyverno admits an image only with a keyless signature, SLSA provenance, an SBOM and a recent scan; native ValidatingAdmissionPolicies refuse other registries, and every pod in the verified namespace while Kyverno is down. Its e2e run refuses 10 planted images and admits the signed one.
* [apparmor](https://gitlab.com/apparmor/apparmor/-/wikis/home) - AppArmor is an effective and easy-to-use Linux application security system.
* [k8guard](https://github.com/k8guard) - An auditing system for Kubernetes.

[↑ Back to top](#table-of-contents)

## Reliability & Chaos Engineering

* [hystrix](https://github.com/Netflix/Hystrix) ⭐ 24,474 | 🐛 58 | 🌐 Java | 📅 2025-12-17 - Hystrix is a latency and fault tolerance library designed to isolate points of access to remote systems, services and 3rd party libraries, stop cascading failure and enable resilience in complex distributed systems where failure is inevitable.
* [sentinel](https://github.com/alibaba/sentinel) ⭐ 23,143 | 🐛 891 | 🌐 Java | 📅 2026-05-27 - A powerful flow control component enabling reliability, resilience and monitoring for microservices.
* [chaosmonkey](https://github.com/Netflix/chaosmonkey) ⭐ 17,288 | 🐛 34 | 🌐 Go | 📅 2025-01-06 - Chaos Monkey is a resiliency tool that helps applications tolerate random instance failures.
* [metersphere](https://github.com/metersphere/metersphere) ⭐ 13,660 | 🐛 3 | 🌐 Java | 📅 2026-11-30 - MeterSphere is an End-to-End open source continuous testing platform.
* [toxiproxy](https://github.com/shopify/toxiproxy) ⭐ 12,567 | 🐛 95 | 🌐 Go | 📅 2026-11-24 - A TCP proxy to simulate network and system conditions for chaos and resiliency testing.
* [chaos-mesh](https://github.com/chaos-mesh/chaos-mesh) ⭐ 8,007 | 🐛 409 | 🌐 Go | 📅 2026-12-01 - A Chaos Engineering Platform for Kubernetes.
* [chaosblade](https://github.com/chaosblade-io/chaosblade) ⭐ 6,479 | 🐛 387 | 🌐 Python | 📅 2026-11-24 - An easy to use and powerful chaos engineering experiment toolkit.
* [litmus](https://github.com/litmuschaos/litmus) ⭐ 5,751 | 🐛 447 | 🌐 Go | 📅 2026-12-02 - Litmus helps SREs and developers practice chaos engineering in a Cloud-native way.
* [concurrency-limits](https://github.com/Netflix/concurrency-limits) ⭐ 3,626 | 🐛 59 | 🌐 Java | 📅 2026-10-21 - Java Library that implements and integrates concepts from TCP congestion control to auto-detect concurrency limits to achieve optimal throughput with optimal latency.
* [ratelimit](https://github.com/envoyproxy/ratelimit) ⭐ 2,722 | 🐛 42 | 🌐 Go | 📅 2026-11-25 - Go/gRPC service designed to enable generic rate limit scenarios from different types of applications.
* [kubedoom](https://github.com/storax/kubedoom) ⭐ 2,178 | 🐛 4 | 🌐 C++ | 📅 2024-08-20 - Kill Kubernetes pods by playing Id's DOOM!
* [chaostoolkit](https://github.com/chaostoolkit/chaostoolkit/) ⭐ 2,035 | 🐛 3 | 🌐 Python | 📅 2026-10-05 - An Open API to Chaos Engineering.
* [powerfulseal](https://github.com/powerfulseal/powerfulseal) ⭐ 1,988 | 🐛 55 | 🌐 Python | 📅 2023-11-10- A powerful testing tool for Kubernetes clusters.
* [testkube](https://github.com/kubeshop/testkube) ⭐ 1,684 | 🐛 71 | 🌐 Go | 📅 2026-12-02 - Kubernetes-native framework for test definition and execution.
* [krkn](https://github.com/krkn-chaos/krkn) ⭐ 525 | 🐛 165 | 🌐 Python | 📅 2026-12-01 - Chaos and resiliency testing tool for Kubernetes with a focus on improving performance under failure conditions. A CNCF sandbox project.
* [kubediag](https://github.com/kubediag/kubediag) ⚠️ Archived - Problem diagnosis and operation orchestration for Kubernetes.
* [rider](https://github.com/hango-io/rider) ⭐ 46 | 🐛 5 | 🌐 Lua | 📅 2026-01-04 - SDK for Envoy Lua extensions.

[↑ Back to top](#table-of-contents)

## Dashboards & Portals

* [portainer](https://github.com/portainer/portainer) ⭐ 38,945 | 🐛 778 | 🌐 TypeScript | 📅 2026-12-02 - Simple management UI for Docker.
* [backstage](https://github.com/backstage/backstage) ⭐ 34,967 | 🐛 693 | 🌐 TypeScript | 📅 2026-12-02 - Backstage is an open platform for building developer portals.
* [rancher](https://github.com/rancher/rancher) ⭐ 26,105 | 🐛 3,391 | 🌐 Go | 📅 2026-12-02 - Complete container management platform.
* [kubesphere](https://github.com/kubesphere/kubesphere) ⭐ 17,092 | 🐛 352 | 🌐 Go | 📅 2026-07-15 - Enterprise Container Managent Platform.
* [dashboard](https://github.com/kubernetes/dashboard) ⚠️ Archived - General-purpose web UI for Kubernetes clusters.
* [openshift](https://github.com/openshift/origin) ⭐ 8,691 | 🐛 319 | 🌐 Go | 📅 2026-12-02 - Enterprise Kubernetes for Developers.
* [rainbond](https://github.com/goodrain/rainbond) ⭐ 6,312 | 🐛 66 | 🌐 Go | 📅 2026-12-02 - Serverless PaaS , A new generation of easy-to-use cloud management platforms based on kubernetes.
* [radar](https://github.com/skyhook-io/radar) ⭐ 4,324 | 🐛 131 | 🌐 Go | 📅 2026-12-02 - Modern Kubernetes visibility tool with multi-cluster topology, image filesystem viewer, Helm and GitOps management, and built-in MCP server.
* [wayne](https://github.com/Qihoo360/wayne) ⭐ 3,690 | 🐛 61 | 🌐 TypeScript | 📅 2022-05-31 - Web UI for Kubernetes multi-clusters.
* [kubediagrams](https://github.com/philippemerle/KubeDiagrams) ⭐ 2,740 | 🐛 10 | 🌐 JavaScript | 📅 2026-11-08 - A CLI tool to generate Kubernetes architecture diagrams automatically from Kubernetes manifest files, kustomization files, Helm charts, helmfile descriptors, and actual cluster state.
* [kdash](https://github.com/kdash-rs/kdash) ⭐ 2,559 | 🐛 5 | 🌐 Rust | 📅 2026-12-01 - A simple and fast dashboard for Kubernetes.
* [choerodon](https://github.com/choerodon/choerodon) ⭐ 2,393 | 🐛 6 | 📅 2024-01-13 - The open source PaaS for Kubernetes.
* [kubevious](https://github.com/kubevious/kubevious) ⭐ 1,793 | 🐛 17 | 📅 2026-06-13 - Kubevious - application centric Kubernetes UI and continuous assurance provider.
* [karpor](https://github.com/KusionStack/karpor) ⭐ 1,723 | 🐛 98 | 🌐 Go | 📅 2026-11-26 - Intelligence for Kubernetes. World's most promising Kubernetes Visualization Tool for Developer and Platform Engineering teams.
* [kubermatic](https://github.com/kubermatic/kubermatic) ⭐ 1,342 | 🐛 484 | 🌐 Go | 📅 2026-12-02 - The Central Kubernetes Management Platform For Any Infrastructure.
* [breeze](https://github.com/wise2c-devops/breeze) ⭐ 1,007 | 🐛 2 | 🌐 Jinja | 📅 2025-12-07 - Wise2C ansible playbook for Kubernetes cluster installation.
* [oneinfra](https://github.com/oneinfra/oneinfra) ⭐ 872 | 🐛 18 | 🌐 Go | 📅 2024-12-01 - Kubernetes as a Service.
* [jet-pilot](https://github.com/unxsist/jet-pilot) ⭐ 663 | 🐛 1 | 🌐 TypeScript | 📅 2026-11-26 - Open-source Kubernetes desktop client with multi-cluster views, a resource graph, structured logs and a built-in kubectl terminal.
* [kubernator](https://github.com/smpio/kubernator) ⚠️ Archived - Alternative Kubernetes UI.
* [conjure-up](https://github.com/conjure-up/conjure-up) ⚠️ Archived - Deploying complex solutions, magically.
* [opendcp](https://github.com/weibocom/opendcp) ⭐ 409 | 🐛 3 | 🌐 Go | 📅 2026-08-07 - Docker platform developed by weibo.
* [statusbay](https://github.com/similarweb/statusbay) ⭐ 387 | 🐛 34 | 🌐 Go | 📅 2024-07-02 - Kubernetes deployment visibility like a pro.
* [kubestellar](https://github.com/kubestellar/console) ⭐ 155 | 🐛 94 | 🌐 TypeScript | 📅 2026-12-02 - KubeStellar Console is an AI-powered multi-cluster Kubernetes dashboard with natural language operations, MCP support, and GitOps deployment management.
* [kqeen](https://github.com/Mirantis/kqueen) ⭐ 138 | 🐛 16 | 🌐 Python | 📅 2022-12-08 - Kubernetes queen - cluster manager.
* [kuui](https://github.com/viveksinghggits/kuui) ⭐ 18 | 🐛 4 | 🌐 JavaScript | 📅 2023-02-06 - UI that can be used to edit configmaps/secrets of your kubernetes cluster.
* [nubis](https://github.com/windevase/nubis) ⭐ 7 | 🐛 1 | 🌐 C# | 📅 2026-11-28 - Windows desktop client for Kubernetes, SSH and RDP with per-cluster encrypted kubeconfigs, pod shells and logs, cluster discovery across EKS, GKE, AKS, OKE and TKE, and an approval-gated Claude Code panel.
* [kubespade](https://github.com/kubespade/kubespade) ⭐ 2 | 🐛 0 | 🌐 TypeScript | 📅 2026-12-02 - Free open-source Kubernetes desktop client for Mac, Windows, and Linux with resource browsing, logs, exec, YAML, Helm, and optional MCP AI.
* [k100s](https://github.com/AndrewVos/k100s) ⭐ 0 | 🐛 0 | 🌐 JavaScript | 📅 2026-05-18 - Free, open-source desktop Kubernetes app for browsing pods, streaming logs, and opening pod shells.
* [cloudfoundry](https://github.com/cloudfoundry) - Cloud Foundry is an open source, multi cloud application platform as a service (PaaS) governed by the Cloud Foundry Foundation.

[↑ Back to top](#table-of-contents)

## Tutorials & Learning

* [developer-roadmap](https://github.com/kamranahmedse/developer-roadmap) ⭐ 373,192 | 🐛 3 | 🌐 TypeScript | 📅 2026-12-01 - Interactive roadmaps, guides and other educational content to help developers grow in their careers.
* [kubernetes-the-hard-way](https://github.com/kelseyhightower/kubernetes-the-hard-way) ⭐ 50,920 | 🐛 58 | 📅 2025-04-10 - Bootstrap Kubernetes the hard way on Google Cloud Platform. No scripts.
* [kubernetes-handbook](https://github.com/rootsongjc/kubernetes-handbook) ⭐ 11,656 | 🐛 0 | 🌐 Mermaid | 📅 2026-11-10 - Kubernetes handbook and cloud native application architecture practice guide (written in Chinese).
* [kubernetes-security-best-practice](https://github.com/freach/kubernetes-security-best-practice) ⭐ 2,702 | 🐛 12 | 📅 2019-09-11 - Kubernetes Security - Best Practice Guide.
* [aws-workshop-for-kubernetes](https://github.com/aws-samples/aws-workshop-for-kubernetes) ⚠️ Archived - AWS Workshop for Kubernetes.
* [kube-ladder](https://github.com/caicloud/kube-ladder) ⭐ 2,595 | 🐛 6 | 📅 2022-11-28 - Learning Kubernetes, The Chinese Taoist Way.
* [aws-eks-best-practices](https://github.com/aws/aws-eks-best-practices/) ⭐ 2,164 | 🐛 98 | 🌐 Python | 📅 2026-11-04 - A best practices guide for day 2 operations, including operational excellence, security, reliability, performance efficiency, and cost optimization.
* [kubicorn](https://github.com/kubicorn/kubicorn) ⭐ 1,678 | 🐛 62 | 🌐 Go | 📅 2022-10-05 - Create, manage, snapshot, and scale Kubernetes infrastructure in the public cloud.
* [devops-daily](https://github.com/The-DevOps-Daily/devops-daily) ⭐ 1,241 | 🐛 113 | 🌐 TypeScript | 📅 2026-12-02 - Open-source DevOps learning site with articles, browser terminal simulators for Docker, Kubernetes and Linux, quizzes and flashcards.
* [istio-tutorial](https://github.com/redhat-developer-demos/istio-tutorial) ⭐ 1,201 | 🐛 11 | 🌐 Java | 📅 2024-10-17 - Istio Tutorial for Java Microservices.
* [dapr-quickstarts](https://github.com/dapr/quickstarts) ⭐ 1,118 | 🐛 81 | 🌐 Java | 📅 2026-11-23 - Runnable Dapr examples for workflow, pub/sub, state management, service invocation and other building blocks in several languages.
* [kubeadm-workshop](https://github.com/luxas/kubeadm-workshop) ⭐ 677 | 🐛 29 | 🌐 Makefile | 📅 2020-05-22 - Showcasing a bare-metal multi-platform kubeadm setup with persistent storage and monitoring.
* [kubernetes-on-aws](https://github.com/zalando-incubator/kubernetes-on-aws) ⭐ 635 | 🐛 51 | 🌐 Go | 📅 2026-12-02 - Deploying Kubernetes on AWS with CloudFormation and Ubuntu.
* [istio-ingress-tutorial](https://github.com/kelseyhightower/istio-ingress-tutorial) ⭐ 318 | 🐛 4 | 🌐 Shell | 📅 2018-07-26 - How to run the Istio Ingress Controller on Kubernetes.
* [kubernetes-java-simple](https://github.com/arun-gupta/kubernetes-java-sample) ⭐ 278 | 🐛 9 | 🌐 Java | 📅 2025-10-16 - Kubernetes Hands-on Workshop for Java Developers.
* [istio-service-mesh-workshop](https://github.com/layer5io/istio-service-mesh-workshop) ⭐ 273 | 🐛 1 | 📅 2026-02-07 - Using Istio Workshop.
* [ks](https://github.com/red-gate/ks) ⚠️ Archived - A series of Kubernetes walk-throughs.
* [istio101](https://github.com/IBM/istio101) ⚠️ Archived - Istio 101 workshop from IBM.
* [envoy-steps](https://github.com/datawire/envoy-steps) ⭐ 74 | 🐛 6 | 🌐 Python | 📅 2020-11-14 - Envoy Step by Step.
* [falco-analyze-audit-log-from-k3s-cluster](https://github.com/developer-guy/falco-analyze-audit-log-from-k3s-cluster) ⭐ 63 | 🐛 1 | 📅 2021-06-02 - Detect intrusions that happened in your Kubernetes cluster through audit logs using Falco.
* [ultimate-devops-guide](https://github.com/mchittineni/ultimate-devops-guide) ⭐ 59 | 🐛 0 | 🌐 Python | 📅 2026-11-23 - DevOps, SRE, Kubernetes, cloud and platform engineering interview questions, each with a short answer, trade-offs, a runnable example and likely follow-ups
* [mosn-tutorial](https://github.com/mosn/mosn-tutorial) ⭐ 20 | 🐛 3 | 🌐 Shell | 📅 2022-07-23 - Tutorial for MOSN and Istio Service Mesh.
* [istio-index-conf2018](https://github.com/todkap/istio-index-conf2018) ⭐ 19 | 🐛 1 | 🌐 Shell | 📅 2018-08-01 - Istio is not just for Microservices: Secure your Kubernetes services using Istio Service Mesh.
* [wyrcan-roadmap](https://github.com/Wyrcan-io/roadmap) ⭐ 18 | 🐛 0 | 🌐 HTML | 📅 2026-09-10 - Text-first 12-stage engineering curriculum covering Linux, Docker, AWS, Terraform, Kubernetes, and MLOps.

[↑ Back to top](#table-of-contents)

## Contribute

This website is hosted on GitHub Pages within [rootsongjc/awesome-cloud-native](https://github.com/rootsongjc/awesome-cloud-native) repository.

Please take a quick gander at the **[contribution guidelines](https://github.com/rootsongjc/awesome-cloud-native/blob/main/CONTRIBUTING.md)** first. Thanks to all **[contributors](https://github.com/rootsongjc/awesome-cloud-native/graphs/contributors)**, you rock 🤟!

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2026-12-02._
