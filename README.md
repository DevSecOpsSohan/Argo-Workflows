# Argo Workflow

[![Watch the video](https://img.youtube.com/vi/TZgLkCFQ2tk/0.jpg)](https://www.youtube.com/watch?v=TZgLkCFQ2tk)

## Understanding Workflows and Argo Workflows

### 1. What is a Workflow (in simple terms)?
Think of a **workflow** like a **recipe**:

- When you cook, you don’t just throw everything in at once.  
- You follow steps → cut vegetables → heat oil → fry spices → add veggies → cook rice → serve.  
- Each step happens in order, sometimes in parallel (e.g., while rice is boiling, you can chop vegetables).  

A **workflow** is just this idea applied to tasks in the **software world** → it’s a set of steps that need to be done, in order or in parallel, to complete a process.

---

## 2. What is Argo Workflow?
Now imagine you want your recipe to be cooked automatically by a **robot chef**:

- You write down the recipe clearly (in YAML).  
- You tell the robot: first do step 1, then step 2, if step 3 fails, stop and alert me.  
- The robot chef (Argo Workflows) will follow your recipe exactly every time.  

In the tech world:  
- **Argo Workflows** is a **Kubernetes-native tool** that runs workflows (step-by-step tasks).  
- Each step runs inside a **container** (like a mini isolated environment).  
- Argo makes sure the steps run in the right order, retries if something fails, and gives you a dashboard to track progress.

---

## 3. Why is Argo Workflow Important?
Argo Workflows is important because:

- **Automation** → Removes manual work; once defined, workflows run automatically.  
- **Repeatability** → Same steps run the same way every time, no human error.  
- **Scalability** → Can handle complex pipelines with many steps or parallel jobs.  
- **Visibility** → You can see where your workflow is (running, failed, succeeded).  
- **Cloud Native** → Built for Kubernetes, so it fits perfectly in modern cloud environments.  

### Example use cases:
- Data processing pipelines (ETL jobs).  
- Machine learning training workflows.  
- CI/CD pipelines (build → test → deploy).  

## In Short:
- **Workflow** = A recipe of tasks.  
- **Argo Workflow** = A Kubernetes-native robot that executes your recipe reliably and at scale.  

## Why Use Argo Workflows?
- Open-source and Kubernetes-native.  
- A powerful, lightweight, fast, and flexible workflow engine that is easy to use.  
- The most popular workflow execution engine for Kubernetes, designed specifically for running containerized tasks.  
- Highly scalable — capable of handling even the most demanding workloads, running thousands of workflows per day with thousands of concurrent tasks.  
- Versatile — can be used to orchestrate a wide variety of workflows, such as:  
  - **CI/CD pipelines** (build, test, deploy applications)  
  - **Machine learning workflows** (data preprocessing, model training, evaluation, deployment)  
  - **Data processing pipelines** (ETL, batch jobs, real-time processing)  
  - **Infrastructure automation** (provisioning, backups, scheduled jobs)  

## Other Workflow Orchestration Tools in the Market

While Argo Workflows is widely used for Kubernetes-native environments, there are several other workflow tools available depending on use case:

### 1. Kubernetes-Native Workflow Tools
- **Tekton Pipelines** → CI/CD system for Kubernetes, flexible and cloud-native.  
- **Kubeflow Pipelines** → Focused on machine learning workflows.  
- **Airflow on Kubernetes (via Helm/K8s executor)** → Apache Airflow adapted to run on Kubernetes.  

### 2. General-Purpose Workflow Orchestrators
- **Apache Airflow** → Very popular open-source workflow orchestration tool for data pipelines.  
- **Luigi** (by Spotify) → Python-based tool for batch workflows and ETL.  
- **Prefect** → Modern workflow orchestration, easy to use with Python.  
- **Dagster** → Data-focused workflow orchestration with strong type-safety.  

### 3. Streaming & Data Flow Tools
- **Apache NiFi** → Data ingestion and flow management with drag-and-drop UI.  
- **Apache Beam** → Unified model for batch and stream data processing.  
- **Azkaban** → Workflow manager for Hadoop batch jobs.  

### 4. Enterprise Solutions
- **Control-M** → Enterprise-grade workload automation by BMC.  
- **Oozie** → Workflow scheduler for Hadoop ecosystems (older, less common now).  
- **Conductor** (by Netflix) → Microservices orchestration engine.  

---

## In Short:
- **Use Argo Workflows / Tekton / Kubeflow** → If you’re deeply into Kubernetes.  
- **Use Airflow / Prefect / Dagster** → If your focus is data engineering pipelines.  
- **Use NiFi / Beam** → If you need real-time data streaming & integration.  
- **Use Enterprise tools (Control-M, Conductor)** → For large-scale corporate environments.  

## Prerequisites
Before setting up Argo Workflows, ensure you have the following:
1. **Kubernetes Cluster** → A running Kubernetes cluster (v1.23 or later recommended).  
2. **kubectl** → Command-line tool to interact with your Kubernetes cluster, configured with access to the cluster.  
3. **Helm (Optional)** → A Kubernetes package manager that simplifies installing and managing applications like Argo Workflows.  


## Install Argo Workflows

1. **Create a namespace for Argo Workflows**  

```bash
kubectl create namespace argo
```

2. Add the Argo Helm repository

```shell
helm repo add argo https://argoproj.github.io/argo-helm
```

3. Install Argo Workflows using Helm

```shell
helm install argo-workflow argo/argo-workflows -n argo
```

![Deployed Output](images/helm-deployed-output.png)

## Verify the Installation
![Deployed Output](images/running-pod-output.png)

[Official Github helm repo of Argo CD](https://github.com/argoproj/argo-helm/tree/main)


## Access the Argo Workflows UI

You can access the UI by either setting up an Ingress controller or using port-forwarding. For testing purposes, we’ll use port-forwarding:

```shell
kubectl port-forward service/argo-workflow-argo-workflows-server 2746 -n argo
```

Once port-forwarded, open the UI at:
```shell
http://localhost:2746
```

## Argo Workflow Dashboard:
![Argo Workflow Dashboard](images/initial-argo-workflow-output.png)


## Install Argo CLI

```shell
export ARGO_OS="linux"

# Download the binary
curl -sLO "https://github.com/argoproj/argo-workflows/releases/download/v3.7.2/argo-$ARGO_OS-amd64.gz"

# Unzip
gunzip "argo-$ARGO_OS-amd64.gz"

# Make binary executable
chmod +x "argo-$ARGO_OS-amd64"

# Move binary to path
mv "./argo-$ARGO_OS-amd64" /usr/local/bin/argo

# Test installation
argo version
```

## Verify the Installation
![Deployed Output](images/argo-cli.png)

Reference Link for Argo CLI **[CLICK HERE](https://github.com/argoproj/argo-workflows/releases/)**

## Hello World Workflow

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: hello-world- # Name of this Workflow
  namespace: argo
spec:
  serviceAccountName: argo-workflow-argo-workflows-workflow-controller
  entrypoint: hello-world     # Defines "hello-world" as the "main" template
  templates:
  - name: hello-world         # Defines the "hello-world" template
    container:
      image: busybox
      command: [echo]
      args: ["hello world"]   # This template runs "echo" in the "busybox" image with arguments "hello world"
```

### Submit the argo workflow using below command

```
argo submit -n argo --watch example/hello_world/workflow.yaml
```
![CLI OUTPUT](images/argo-hello-world-workflow.png)

![All Executed Workflow](images/all-execute-workflow.png)

![Argo Workflow DashBoard Output](images/hello-world-argo-workflow-output.png)

## Argo Workflow Architecture

![Argo Workflow Architecture](https://argoproj.github.io/argo-workflows/assets/overview.jpeg)

Argo Workflows is made up of a few key parts that work together:

1. **Workflow Controller**  
   The **brain** of Argo. It takes care of running and managing all workflows inside Kubernetes.

2. **Argo UI**  
   A **web-based dashboard** where you can see workflows running in real time.  
   It also lets you check the status, progress, and results of workflows.

3. **Argo CLI**  
   A **command-line tool** that developers and DevOps engineers use to submit and manage workflows directly from the terminal.

4. **User Namespace**  
   Workflows are usually run in **separate namespaces**.  
   This keeps things **secure and isolated** for different teams or users.

> Both the **Workflow Controller** and the **Argo UI** normally run in a dedicated namespace called **`argo`**.

## Controller Architecture

![Inner Working of Argo Workflow](https://argo-workflows.readthedocs.io/en/release-3.4/assets/workflow-controller-queue.png)

The **Argo Workflow Controller** is the brain that manages workflow execution from start to finish. It ensures that workflows run in the correct sequence and completes successfully.

### Key Components

1. **Pod Informer**  
   - Watches for changes in Pods that are part of workflows.  
   - Listens for events like Pod creation, updates, or completion.  

2. **Workflow CRD Informer**  
   - Observes changes in Argo Workflow resources (CRDs).  
   - Tracks workflow creation, updates, and progress.  

> **Summary:** Pod Informer monitors individual Pods, while Workflow CRD Informer monitors the workflow as a whole.

3. **Workflow Queue**  
   - Consolidates events from Pod Informer and Workflow CRD Informer.  
   - Acts as a buffer, holding workflows until a worker is available to execute them.  

4. **Worker**  
   - Picks workflow items from the Workflow Queue and executes them.  
   - Each worker handles **one workflow at a time**.  
   - Can be created on-demand as needed.  

5. **Processing Workflow Items**  
   - Worker performs the main tasks: creating Pods, updating workflow status, and managing artifacts.  

6. **Create Workflow Pod**  
   - If a workflow template requires a Pod, the worker creates it according to the specifications in the workflow.  

7. **Pod Reconciling**  
   - Ensures the Pod’s actual state matches the desired state defined in the workflow.  
   - After completion, the workflow status is updated accordingly.  

### How It Works Together
- Events from Pods and workflows go to the **Workflow Queue**.  
- **Workers** pick items from the queue, execute tasks, create Pods if needed, and update statuses.  
- This ensures that workflows progress in order, and everything is tracked correctly until completion.

## Argo Workflow Terminologies

1. **Workflow Definition**  
   - **What it is:** The overall set of tasks you want to run in Argo.  
   - **Analogy:** Like a **recipe** that lists all the steps needed to cook a dish.  

2. **Workflow Steps**  
   - **What it is:** Individual tasks inside a workflow that run in order.  
   - **Analogy:** Each **step in the recipe**, like chopping vegetables or boiling water.  

3. **Workflow Dependencies**  
   - **What it is:** Some steps depend on other steps to finish first.  
   - **Analogy:** You **cannot bake the cake** until the batter is mixed; steps must happen in the right order.  

4. **Workflow Templates**  
   - **What it is:** Reusable workflow definitions.  
   - **Analogy:** A **recipe template** that you can use again to cook the same dish without rewriting it.  

5. **Workflow Artifacts**  
   - **What it is:** Files or data generated by workflow steps.  
   - **Analogy:** The **chopped vegetables, baked cake, or cooked sauce** — outputs of your steps that can be used in later steps or saved for future use.


## Basic command Usage:

***Submit ArgoWorkflow using CLI***

```shell
argo submit -n argo example/hello_world/workflow.yaml
```

***Watch the Submit ArgoWorkflow***
```shell
argo --watch  hello-world-9ggk7
```
![](images/argo-hello-world-workflow.png)

***Check Submitted Workflow***
```shell
argo list -n argo
```
![](images/list-workflow.png)

***Check Logs of ArgoWorkflow***
```shell
argo logs hello-world-9ggk7 -n argo
```

***Pause the ArgoWorkflow***
```shell
argo pause hello-world-9ggk7 -n argo
```

***Resume the ArgoWorkflow***
```shell
argo resume hello-world-9ggk7 -n argo
```

***Delete the ArgoWorkflow***
```shell
argo delete hello-world-9ggk7 -n argo
```


## Task Types in Argo Workflows

Argo Workflows support various task templates to suit different operational needs. Below are the primary types:

### 1. Container Template

Used to run a container inside the workflow. Ideal for simple tasks that do not require complex logic or additional code.

### 2. Script Template

Useful for executing Bash or Python scripts within a container. Best suited for short, script-based operations.

### 3. Resource Template

Allows dynamic creation or deletion of Kubernetes resources during workflow execution. Suitable for workflows that interact with Kubernetes objects.

### 4. DAG Template

Defines tasks in a Directed Acyclic Graph (DAG) structure to manage dependencies. Enables parallel execution of independent tasks and supports ordered execution when needed. Ideal for complex workflows.

![DAG Workflow](images/DAG_WORKFLOW.png)

### 5. Step Template

Executes tasks sequentially. The output of one task can be used as the input for the next, forming a chain of dependent operations.

### 6. Suspend Template

Pauses workflow execution until manual approval or human intervention is provided. Useful for workflows requiring external validation or third-party approval.

## Designing Workflows with Different Task Types

Follow these steps to design an effective Argo Workflow:

1. Identify the operations to be performed.
2. Determine whether tasks are dependent or independent.
3. Use **Container Template** for straightforward, isolated tasks.
4. Use **Script Template** for short-lived scripts.
5. Use **Resource Template** when interacting with the Kubernetes API.
6. Use **DAG Template** for complex workflows with parallel or ordered execution.
7. Use **Step Template** for sequential task execution.
8. Use **Suspend Template** when manual intervention or external approval is required.

## Argo Workflow Task - Container Template

Defines container execution parameters including `image`, `arguments`, `env`, `workingDir`, `imagePullPolicy`, and `command`.

***Example***
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: hello-world- # Name prefix for the Workflow
  namespace: argo
spec:
  serviceAccountName: argo-workflow-argo-workflows-workflow-controller
  entrypoint: hello-world # Defines "hello-world" as the main template
  templates:
    - name: hello-world # Template name
      container:
        image: busybox
        command: ["echo"]
        args: ["hello world"] # Runs "echo" with "hello world"
        imagePullPolicy: Always
        env:
          - name: ENV
            value: test
        resources:
          requests:
            cpu: "200m"
            memory: "100Mi"
          limits:
            cpu: "400m"
            memory: "200Mi"
```

```shell
argo submit -n argo  workflow_task/container_template/workflow.yaml
```

***CLI Output***
![](images/container-task-workflow.png)

***DashBoard Output***
![](images/container-task-ui.png)

### Best Practices for Container Templates

1. Use specific Docker image tags to ensure consistent and predictable deployments.
2. Configure Docker volumes to persist data across container restarts.
3. Use environment variables (`env`) to pass non-sensitive configuration values into the container.
4. Define resource `requests` and `limits` to allocate only the necessary CPU and memory.

## Argo Workflow Task - Script Template
Script template in Argo Workflows is useful for executing an inline script. It provides streamlined processing for small-scale data processing, computation, and automation, executed directly inside the Kubernetes cluster. It allows the user to execute a script inside the container as part of a workflow step. It is ideal for executing small bits of tasks.

### Example
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: script-template- # Name prefix for the Workflow
  namespace: argo
spec:
  serviceAccountName: argo-workflow-argo-workflows-workflow-controller
  entrypoint: script-template # Defines "hello-world" as the main template
  templates:
    - name: script-template # Template name
      script:
        image: python:alpine3.6
        command: [python]
        source: |
          import random
          i = random.randint(1, 100)
          print(i)
```

```shell
argo submit -n argo  workflow_task/script_template/workflow.yaml
```

***CLI Output***
![](images/script-task-workflow.png)

***DashBoard Output***
![](images/script-task-ui.png)

### Tips for Effective Script Template
1. Optimize the script: Keep the script lightweight to ensure efficient execution.
2. Error Handling: Include checks to handle errors.
3. Container Image Selection: Use an appropriate image tag for the script.

## Argo Workflow Task - Resource Template
The Resource template is used when a workflow needs to interact with the Kubernetes API — for example, to set up objects such as a Deployment, ConfigMap, etc. It can be used for dynamic resource creation, where we provision Kubernetes resources directly from an Argo Workflow.

***Example***

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: deployment-manager
  namespace: argo
rules:
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["create", "update", "patch", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: deployment-manager-binding
  namespace: argo
subjects:
  - kind: ServiceAccount
    name: argo-workflow-argo-workflows-workflow-controller
    namespace: argo
roleRef:
  kind: Role
  name: deployment-manager
  apiGroup: rbac.authorization.k8s.io
```

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: resource-template- # Name prefix for the Workflow
  namespace: argo
spec:
  serviceAccountName: argo-workflow-argo-workflows-workflow-controller
  entrypoint: create-k8s-template # First template to call
  templates:
    - name: create-k8s-template # Template name
      resource:
        action: create
        manifest: |
          apiVersion: apps/v1
          kind: Deployment
          metadata:
            name: nginx-deployment
            labels:
              app: nginx
          spec:
            replicas: 3
            selector:
              matchLabels:
                app: nginx
            template:
              metadata:
                labels:
                  app: nginx
              spec:
                containers:
                - name: nginx
                  image: nginx:1.14.2
                  ports:
                  - containerPort: 80
```

```shell
argo submit -n argo  workflow_task/resource_template/
```
***CLI Output***
![](images/resource-workflow.png)

***DashBoard Output***
![](images/resource-task-ui.png)

### Best Practices for Resource Templates

1. Design workflows to run multiple times without causing unintended side effects.
2. Apply the principle of least privilege to restrict workflow access.
3. Implement proper checks and error handling for resource creation and deletion.

### Argo Workflow Task – Suspended Template

Use this template when manual intervention is required, such as waiting for a database to become available or when API rate limits have been reached before continuing the workflow.

### Way of Resuming Workflow
1. Argo CLI
2. Argo UI
3. Argo Call: Programmatic or Rest API call.

***Example***
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: suspend-template-
spec:
  serviceAccountName: argo-workflow-argo-workflows-workflow-controller
  entrypoint: suspend
  templates:
  - name: suspend
    steps:
    - - name: first-step
        template: first-step
    - - name: manual-approve
        template: manual-approve
    - - name: delay
        template: delay
    - - name: final-step
        template: final-step

  - name: first-step
    container:
      image: busybox
      command: [echo]
      args: ["hello world"]

  - name: manual-approve
    suspend: {}

  - name: delay
    suspend:
      duration: "20"    # Must be a string. Default unit is seconds. Could also be a Duration, e.g.: "2m", "6h"

  - name: final-step
    container:
      image: busybox
      command: [echo]
      args: ["Workflow Successfully Executed"]
```

```shell
argo submit -n argo workflow_task/suspended_template/workflow.yaml
```

```shell
argo list -n argo
```

![](images/cli-list-suspended.png)


```shell
argo resume -n argo suspend-template-ndk6c
```

![](images/argo-resume.png)


***CLI Output***
![](images/suspended-workflow.png)

***DashBoard Output***
![](images/suspended-task-ui.png)

## Argo Workflow Task – Steps Template

Steps templates are useful when tasks need to be executed sequentially, one after the other. They are especially helpful in data processing pipelines, where each step must complete successfully before the next can begin.


***Example***

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: step-template-
spec:
  serviceAccountName: argo-workflow-argo-workflows-workflow-controller
  entrypoint: step-template
  templates:
  - name: step-template
    steps:
    - - name: first-step
        template: print-message
        arguments:
          parameters: [{name: message, value: "This is First step"}]
    - - name: second-step
        template: print-message
        arguments:
          parameters: [{name: message, value: "This is Second step"}]
    - - name: third-step
        template: print-message
        arguments:
          parameters: [{name: message, value: "This is Third step"}]

  - name: print-message
    inputs:
      parameters:
        - name: message
    script:
      image: busybox
      command: [echo]
      args: ["{{inputs.parameters.message}}"]
```

```shell
argo submit -n argo workflow_task/step_template/workflow.yaml
```

***CLI Output***
![](images/step-template-workflow.png)

***DashBoard Output***
![](images/step-template-task-ui.png)

## Argo Workflow - When Clause

***Example***
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: when-clause-
spec:
  serviceAccountName: argo-workflow-argo-workflows-workflow-controller
  entrypoint: when-clause
  templates:
  - name: when-clause
    steps:
    - - name: determine-path
        template: generate-condition
    - - name: approval
        template: manual-approve
    - - name: Execute-on-condition
        template: conditional-step
        when: "{{steps.determine-path.outputs.result}} == 'execute'"

  - name: generate-condition
    script:
      image: busybox
      command: [sh]
      source: |
        echo "execute"

  - name: manual-approve
    suspend: {}

  - name: conditional-step
    container:
      image: busybox
      command: [echo]
      args: ["Workflow Successfully Executed"]
```

```shell
argo submit -n argo workflow_task/when_clause/workflow.yaml
```

***CLI Output***
![](images/when-clause-workflow.png)

***DashBoard Output***
![](images/when-clause-task-ui.png)

### Argo Workflow – DAG Template (Directed Acyclic Graph)

The DAG template provides a way to orchestrate tasks that depend on each other in complex ways. It supports concurrent task execution, conditional logic, and sophisticated workflows. A DAG consists of a collection of nodes connected by edges, where each edge defines the direction of execution. In Argo Workflows, nodes represent tasks and edges represent dependencies between those tasks.

**Characteristics:**

- *Directed* means each edge has a defined direction.
- *Acyclic Graph* means the workflow does not contain any cycles.

***Example***
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: dag-template-
spec:
  serviceAccountName: argo-workflow-argo-workflows-workflow-controller
  entrypoint: dag-template
  templates:
  - name: dag-template
    dag:
      tasks:
      - name: A
        template: echo
        arguments:
          parameters: [{name: message, value: "Running Task A"}]
      - name: B
        dependencies: [A]
        template: echo
        arguments:
          parameters: [{name: message, value: "Running Task B"}]
      - name: C
        dependencies: [A]
        template: echo
        arguments:
          parameters: [{name: message, value: "Running Task C"}]
      - name: D
        dependencies: [B, C]
        template: echo
        arguments:
          parameters: [{name: message, value: "Running Task D"}]

  - name: echo
    script:
      image: busybox
      command: [sh]
      source: |
        echo "execute"
```

```shell
argo submit -n argo workflow_task/dag_template/workflow.yaml
```

This example demonstrates how to use a DAG (Directed Acyclic Graph) template in Argo Workflows. DAG templates are ideal for orchestrating tasks with complex dependencies, allowing concurrent execution and conditional logic.

***CLI Output***

![CLI DAG Workflow](images/dag-template-workflow.png)

***Dashboard Output***

![Dashboard DAG Task UI](images/dag-template-task-ui.png)

### Reference
For more details, refer to the official documentation:  
[Argo Workflow Concepts](https://argo-workflows.readthedocs.io/en/latest/workflow-concepts/)

## Workflow Data Flow – Parameters

In Argo Workflows, parameters play a crucial role in making templates dynamic by allowing input from outside the task. There are two types of parameters commonly used:

1. **Global Parameters**  
   Defined at the workflow level and accessible by any task within the workflow.

2. **Local Parameters**  
   Defined within individual tasks and accessible only within the scope of that task.

***Global Parameter Workflow***
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: global-parameter-
spec:
  serviceAccountName: argo-workflow-argo-workflows-workflow-controller
  entrypoint: global-parameter
  arguments:
    parameters: [{name: message, value: "This is Global Argument"}]
  templates:
  - name: global-parameter
    steps:
    - - name: first-step
        template: print-message
        arguments:
          parameters: [{name: message, value: "This is First Task Specific Argument"}]
    - - name: second-step
        template: print-message
        arguments:
          parameters:
          - name: message
            value: "{{workflow.parameters.message}}"
    - - name: third-step
        template: print-message
        arguments:
          parameters: [{name: message, value: "This is Third Task Specific Argument"}]

  - name: print-message
    inputs:
      parameters:
        - name: message
    script:
      image: busybox
      command: [echo]
      args: ["{{inputs.parameters.message}}"]
```

***Task Specific Parameter***
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: step-template-
spec:
  serviceAccountName: argo-workflow-argo-workflows-workflow-controller
  entrypoint: step-template
  templates:
  - name: step-template
    steps:
    - - name: first-step
        template: print-message
        arguments:
          parameters: [{name: message, value: "This is First step"}]
    - - name: second-step
        template: print-message
        arguments:
          parameters: [{name: message, value: "This is Second step"}]
    - - name: third-step
        template: print-message
        arguments:
          parameters: [{name: message, value: "This is Third step"}]

  - name: print-message
    inputs:
      parameters:
        - name: message
    script:
      image: busybox
      command: [echo]
      args: ["{{inputs.parameters.message}}"]
```

### Best Practices for Workflow Parameters

1. **Consistent Parameter Naming**  
   Use clear and consistent names for parameters to avoid confusion and improve readability.

2. **Modular Design**  
   Make tasks reusable by designing them to be parameter-driven.

3. **Parameter Validation**  
   Validate parameter values early in the workflow to catch errors quickly and ensure reliability.

## Workflow Dynamic Input Parameters

Input parameters in Argo Workflows provide the capability to dynamically pass values to tasks at runtime. Parameters can be declared in the workflow and assigned values when invoking the workflow, enabling flexible and reusable workflows.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: input-parameter-
spec:
  serviceAccountName: argo-workflow-argo-workflows-workflow-controller
  entrypoint: input-parameter
  arguments:
    parameters: [{name: message, value: "This is Global Argument"}]
  templates:
  - name: input-parameter
    steps:
    - - name: first-step
        template: print-message
        arguments:
          parameters: [{name: message, value: "This is First Task Specific Argument"}]
    - - name: second-step
        template: print-message
        arguments:
          parameters:
          - name: message
            value: "{{workflow.parameters.message}}"
    - - name: third-step
        template: print-message
        arguments:
          parameters: [{name: message, value: "This is Third Task Specific Argument"}]
    - - name: fourth-step
        template: create-file
        arguments:
          parameters: [{name: filename, value: "/tmp/data_file.txt"}]

  - name: print-message
    inputs:
      parameters:
        - name: message
    script:
      image: busybox
      command: [echo]
      args: ["{{inputs.parameters.message}}"]

  - name: create-file
    inputs:
      parameters:
        - name: filename
    script:
      image: busybox
      command: [echo]
      args: ["echo 'Sample content inside the argoworkflow script template' > {{inputs.parameters.filename}} && cat {{inputs.parameters.filename}}"]
```

## Best Practices for Input Parameters

1. **Descriptive Names**  
   Use clear and descriptive names for parameters to ensure they are easily understood by anyone reading the workflow.

2. **Default Values**  
   Define default values for parameters to allow tasks to run smoothly even if no input is explicitly provided.

3. **Validation**  
   Implement validation logic within your tasks to ensure the provided parameters meet the expected format or criteria.

## Workflow Output Parameters

In Argo Workflows, output parameters are defined within a task to capture its output. These outputs can then be used as inputs for subsequent tasks, enabling task-to-task data dependency and coordination.

Output parameters are especially useful when one task relies on the results of another before proceeding. They also help in aggregating results from multiple tasks to define the overall output of a workflow.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: output-parameter-
spec:
  serviceAccountName: argo-workflow-argo-workflows-workflow-controller
  entrypoint: output-parameter
  arguments:
    parameters:
      - name: message
        value: "This is Global Argument"
  templates:
    - name: output-parameter
      steps:
        - - name: create-file
            template: create-file
            arguments:
              parameters:
                - name: filename
                  value: "/tmp/data_file.txt"
        - - name: print-content
            template: print-content
            arguments:
              parameters:
                - name: file-content
                  value: "{{steps.create-file.outputs.parameters.created-file}}"

    - name: create-file
      inputs:
        parameters:
          - name: filename
      script:
        image: alpine
        command: [sh, -c]
        args:
          - touch {{inputs.parameters.filename}} && echo 'Dummy content' > {{inputs.parameters.filename}}
      outputs:
        parameters:
          - name: created-file
            valueFrom:
              path: /tmp/data_file.txt


    - name: print-content
      inputs:
        parameters:
          - name: file-content
      script:
        image: busybox
        command: [sh, -c]
        args:
          - echo "{{inputs.parameters.file-content}}"
```

```shell
argo submit parameter/output_parameter/workflow.yaml -n argo
```


## Argo Workflow Templates

In a nutshell, an Argo Workflow Template is like a function that can be reused across multiple workflows to perform similar tasks.

### Characteristics of Argo Workflow Templates:

- **Reusability:** Workflow templates can be reused anywhere they are needed, avoiding duplication.
- **Maintainability:** Changes made to a workflow template automatically propagate to all workflows that reference it.
- **Simplicity:** They simplify the creation of complex workflows, making workflow definitions cleaner and easier to understand.

***Workflow Template***
```yaml
# WorkflowTemplate Definition
apiVersion: argoproj.io/v1alpha1
kind: WorkflowTemplate
metadata:
  name: workflow-template-submittable  # Name of the reusable WorkflowTemplate
spec:
  templates:
    - name: print-message              # Template within the WorkflowTemplate that defines a task
      inputs:                          # Declares input parameters required by this template
        parameters:
          - name: message              # Parameter to be passed dynamically during execution
      container:
        image: busybox                 # Lightweight container image used to run the task
        command: [echo]                # Command to run in the container
        args: ["{{inputs.parameters.message}}"]  # Uses the input parameter to print the message
```

### Command to register the Argo Workflow Template

```shell
argo  template create -n argo workflow_template/basic_workflowtemplate/workflowtemplate.yaml
```
***CLI Output***
![](images/basic-workflow-template.png)


### Command to Update the Argo Workflow Template

```shell
argo  template update -n argo workflow_template/basic_workflowtemplate/workflowtemplate.yaml
```

***DashBoard Output***
![](images/basic-workflow-dashboard-overview-template.png)
![](images/basic-workflow-dashboard-specific-template.png)


### Argo Workflow Template & Workflow Execution

Once the **WorkflowTemplate** is created, we can define a **Workflow** that:

- References the WorkflowTemplate by name.
- Specifies which template (step) inside the WorkflowTemplate to use.
- Passes any required parameters dynamically.

This enables **template reusability** and simplifies **Workflow management**.

***Workflow***
```yaml
# Workflow Definition
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: hello-world-wf-global-arg-  # Generates a unique workflow name with this prefix
spec:
  entrypoint: print-message                 # Entry point of the workflow (first template to execute)
  serviceAccountName: argo-workflow-argo-workflows-workflow-controller  # Kubernetes Service Account with permissions to run workflows
  arguments:
    parameters:
      - name: message
        value: "Hello world - Argo Workflow template"  # Global parameter value passed into the workflow
  templates:
    - name: print-message                   # Defines a step-based template named "print-message"
      steps:
        - - name: print-message             # Name of the step within this template
            templateRef:                    # Reference to an external WorkflowTemplate
              name: workflow-template-submittable   # Name of the WorkflowTemplate to reuse
              template: print-message              # Template within the WorkflowTemplate to execute
            arguments:                             # Passes parameters to the referenced template
              parameters:
                - name: message
                  value: "{{workflow.parameters.message}}"  # Passes the global workflow parameter to the template
```

```shell
argo submit -n argo workflow_template/basic_workflow/workflow.yaml
```

***CLI OUTPUT***
![Image](images/workflow-using-workflowtemplate-cli.png)

***DashBoard Output***
![Image](images/workflow-using-workflowtemplate-dashboard.png)

## Argo Workflow Template – Parameterized

A **parameterized WorkflowTemplate** is a reusable template that accepts input parameters, allowing dynamic values to be passed in at runtime to customize the execution of tasks.

***Workflow-Template***

```yaml
# WorkflowTemplate Definition
apiVersion: argoproj.io/v1alpha1
kind: WorkflowTemplate
metadata:
  name: workflow-template-parameter  # Name of the reusable WorkflowTemplate
spec:
  templates:
    - name: print-message              # Template within the WorkflowTemplate that defines a task
      inputs:                          # Declares input parameters required by this template
        parameters:
          - name: message              # Parameter to be passed dynamically during execution
      container:
        image: busybox                 # Lightweight container image used to run the task
        command: [echo]                # Command to run in the container
        args: ["{{inputs.parameters.message}}"]  # Uses the input parameter to print the message
```

```shell
argo template create workflow_template/parameter_template/workflowTemplate.yaml -n argo
```

***Workflow***

```yaml
# Workflow Definition
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: parameter-arg-  # Generates a unique workflow name with this prefix
spec:
  entrypoint: print-message                 # Entry point of the workflow (first template to execute)
  serviceAccountName: argo-workflow-argo-workflows-workflow-controller  # Kubernetes Service Account with permissions to run workflows
  arguments:
    parameters:
      - name: message
        value: "Hello world - Argo Workflow template"  # Global parameter value passed into the workflow
  templates:
    - name: print-message                   # Defines a step-based template named "print-message"
      steps:
        - - name: print-message             # Name of the step within this template
            templateRef:                    # Reference to an external WorkflowTemplate
              name: workflow-template-parameter   # Name of the WorkflowTemplate to reuse
              template: print-message              # Template within the WorkflowTemplate to execute
            arguments:                             # Passes parameters to the referenced template
              parameters:
                - name: message
                  value: "{{workflow.parameters.message}}"  # Passes the global workflow parameter to the template
```

```shell
argo submit -n argo workflow_template/parameter_template/workflow.yaml
```

***Output***
![Image](images/parameter-workflow-template-workflow-cli.png)

***DashBoard Output***
![Image](images/parameter-workflow-template-workflow-dashboard.png)

## Parameterized List Argo Workflow - Template

```yaml
apiVersion: argoproj.io/v1alpha1
kind: WorkflowTemplate
metadata:
  name: data-processing-template
spec:
  templates:
  - name: process-data
    inputs:
      parameters:
      - name: files
    steps:
    - - name: process-file
        template: process-file
        arguments:
          parameters:
          - name: file
            value: "{{item}}"
        withParam: "{{inputs.parameters.files}}"

  - name: process-file
    inputs:
      parameters:
      - name: file
    container:
      image: alpine:latest
      command: [echo, "Processing file: {{inputs.parameters.file}}"]
```

### Create the Argo Workflow Template

```shell
argo template create workflow_template/workflow_template_list/workflowtemplate.yaml -n argo
```

### Update the Argo Workflow Template

```shell
argo template update workflow_template/workflow_template_list/workflowtemplate.yaml -n argo
```

***Argo Template Output***
![Parameter Template List](images/argoworkflow-template-parameterized.png)

***Argo Workflow***

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: data-processing-workflow-
spec:
  entrypoint: process-data
  serviceAccountName: argo-workflow-argo-workflows-workflow-controller
  arguments:
    parameters:
    - name: files
      value: '["file1.txt", "file2.txt", "file3.txt"]'
  templates:
    - name: process-data
      steps:
        - - name: data-processing
            templateRef:
              name: data-processing-template
              template: process-data
            arguments:                             # Passes parameters to the referenced template
              parameters:
                - name: files
                  value: "{{workflow.parameters.files}}"  # Passes the global workflow parameter to the template
```

```shell
argo submit workflow_template/workflow_template_list/workflow.yaml -n argo
```

***CLI Output***
![](images/parametrized-workflow-template-cli-list.png)

***DashBoard Output***
![](images/parametrized-workflow-template-list.png)

### Argo Workflow Reference Document

For detailed information on Argo Workflow templates and their usage, visit the official documentation:

[Argo Workflow Templates Documentation](https://argo-workflows.readthedocs.io/en/latest/workflow-templates/)

## Argo Cluster Workflow Template
Argo Cluster Workflow Template is a cluster-wide template that maintains consistency by making the template available cluster-wide. The main benefit of a Cluster Workflow Template is accessibility — i.e., it can be accessed from anywhere, and generic workflow templates used by different projects or teams can be created as Cluster Workflow Templates.

***Cluster WorkflowTemplate***
```yaml
apiVersion: argoproj.io/v1alpha1
kind: ClusterWorkflowTemplate
metadata:
  name: cluster-workflow-template-print-message
spec:
  templates:
  - name: print-message
    inputs:
      parameters:
      - name: message
    container:
      image: busybox
      command: [echo]
      args: ["{{inputs.parameters.message}}"]
```

### Create Cluster Workflow Template

```shell
argo cluster-template create ClusterWorkflowTemplate/basic/ClusterWorkflowTemplate.yaml
```

***Output***
![cluster-wide-template](images/cluster-wide-basic-template.png)

***DashBoard Output***
![list-cluster-wide-template](images/dashboard-cluster-wide-basic-template.png)

### List Cluster Template

```shell
argo cluster-template list
```

***Output***
![list-cluster-wide-template](images/list-cluster-wide-basic-template.png)


***Workflow: Cluster Wide Template***

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: workflow-template-hello-world-
spec:
  entrypoint: hello-world
  serviceAccountName: argo-workflow-argo-workflows-workflow-controller
  templates:
  - name: hello-world
    steps:                              # You should only reference external "templates" in a "steps" or "dag" "template".
      - - name: call-print-message
          templateRef:                  # You can reference a "template" from another "WorkflowTemplate or ClusterWorkflowTemplate" using this field
            name: cluster-workflow-template-print-message   # This is the name of the "WorkflowTemplate or ClusterWorkflowTemplate" CRD that contains the "template" you want
            template: print-message     # This is the name of the "template" you want to reference
            clusterScope: true          # This field indicates this templateRef is pointing ClusterWorkflowTemplate
          arguments:                    # You can pass in arguments as normal
            parameters:
            - name: message
              value: "hello world"
```

```shell
argo submit -n argo ClusterWorkflowTemplate/basic/workflow.yaml
```

***Output***
![cluster-wide-template](images/cluster-wide-basic-workflow.png)

***DashBoard Output***
![list-cluster-wide-template](images/dashboard-cluster-wide-basic-workflow.png)

## Argo Cluster Workflow Template - Parameterized

***Argo Cluster Workflow Template***

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ClusterWorkflowTemplate
metadata:
  name: cluster-workflow-template-print-message
spec:
  templates:
  - name: print-message
    inputs:
      parameters:
      - name: message
    container:
      image: busybox
      command: [echo]
      args: ["{{inputs.parameters.message}}"]
```


```shell
argo cluster-template create ClusterWorkflowTemplate/parameter_cluster_wide/ClusterWorkflowTemplate.yaml
```

```shell
argo submit -n argo ClusterWorkflowTemplate/parameter_cluster_wide/workflow.yaml 
```

***CLI Output***
![CLI Output](images/cluster-parameter-workflow-template-cli-list.png)

***DashBoard Output***
![Parameter DashBoard](images/cluster-parameter-workflow-template-list.png)


## Argo Workflow Cron

CronWorkflows are workflows that run on a schedule. They are designed to wrap a workflowSpec and to mimic the options of Kubernetes CronJobs. In essence, CronWorkflow = Workflow + some specific cron options.


***Example***

```yaml
apiVersion: argoproj.io/v1alpha1
kind: CronWorkflow
metadata:
  name: test-cron-wf
spec:
  schedules:
    - "* * * * *"
  concurrencyPolicy: "Replace"
  startingDeadlineSeconds: 0
  workflowSpec:
    entrypoint: date
    templates:
    - name: date
      container:
        image: alpine:3.6
        command: [sh, -c]
        args: ["date; sleep 90"]
```

```shell
argo cron create CronWorkflow/CronWorkflow.yaml -n argo 
```

***Output***
![Cron CLI](images/cron-cli.png)

***DashBoard Output***
![Cron CLI](images/dashboard-cron-cli.png)

## Argo Workflows – Artifacts

In Argo Workflows, it is common for workflow steps to **produce or consume artifacts**. Typically, the **output artifact of one step** is used as the **input artifact for another**.

Key details about artifact handling in Argo:

- Artifacts are **packaged as tarballs and compressed using gzip** by default.
- Argo supports **any S3-compatible storage** system for artifact management, including **AWS S3**, **Google Cloud Storage (GCS)**, and **MinIO**.
- The default artifact repository is configured via a **ConfigMap** named `artifact-repositories`, which must include the `workflows.argoproj.io/default-artifact-repository` annotation in the same namespace as the workflow.


![Artifiact Repository](images/artifiact_repository.png)

### Reference
For more details, refer to the official documentation:  
[Argo Workflow Artifacts Repository](https://argo-workflows.readthedocs.io/en/latest/configure-artifact-repository/)

## Argo Workflows – Key-Only Artifacts

In Argo Workflows, a **key-only artifact** refers to passing just the **reference (key or name)** of an artifact between workflow steps, instead of transferring the entire artifact data.

This approach is used to:

- Improve performance by **reducing data transfer overhead**.
- Allow steps to **share artifact references** without duplicating large files.
- Let downstream steps **fetch the artifact only when needed**, using the key as a pointer.

This method is especially useful in workflows involving large datasets or when optimizing for speed and resource efficiency.

---

## Using MinIO with Argo Workflows

**MinIO** is an S3-compatible object storage solution that integrates seamlessly with Argo Workflows to manage artifacts. When using MinIO, you can:

- **Store artifacts** produced by workflow steps, such as logs, intermediate files, or datasets.
- **Retrieve artifacts** required by workflow steps, including input files, scripts, or configuration data.
- **Enable advanced workflows** that involve passing artifacts between steps or caching results for reuse in future executions.

## Argo Workflow Patterns

### Argo Workflow EmptyDir Pattern

The **EmptyDir Workflow pattern** leverages Kubernetes `emptyDir` volumes to share data between multiple tasks within a single template in Argo Workflows.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: empty-dir-
spec:
  entrypoint: main
  templates:
    - name: main
      container:
        image: argoproj/argosay:v2
        command: [sh, -c]
        args: ["cowsay hello world | tee /mnt/out/hello_world.txt"]
        volumeMounts:
          - name: out
            mountPath: /mnt/out
      volumes:
        - name: out
          emptyDir: {}
      outputs:
        parameters:
          - name: message
            valueFrom:
              path: /mnt/out/hello_world.txt
```

## Argo Workflow Backfill Pattern

### Cron Backfill

**Cron Backfill** allows you to rerun scheduled cron workflows for past dates. This is useful when you need to process or reprocess data from previous days.

### Use Cases

- Running historical jobs to fill in missing data.
- Reprocessing data for specific past dates due to errors or updated logic.
- Catching up on jobs that failed or were missed on previous scheduled runs.

```yaml
# This is an example of back-filling day for a daily cron workflow.
# See ../docs/cron-backfill.md
apiVersion: argoproj.io/v1alpha1
kind: WorkflowTemplate
metadata:
  name: job
spec:
  entrypoint: main
  arguments:
    parameters:
      - name: date
        # use "yesterday" is a magic value to tell the script it needs to determine the day to run
        value: yesterday
  templates:
    - name: main
      inputs:
        parameters:
          - name: date
      script:
        image: busybox
        command:
          - sh
        source: |
          date="{{inputs.parameters.date}}"
          if [ $date = yesterday ]; then
            date=$(date -d yesterday +%Y-%m-%d)
          fi
          echo "run for $date"
---
apiVersion: argoproj.io/v1alpha1
kind: CronWorkflow
metadata:
  name: daily-job
spec:
  # run daily at 2am
  schedules:
    - "0 2 * * *"
  workflowSpec:
    workflowTemplateRef:
      name: job
---
# This version will create jobs as fast as it can - not waiting for
# each to complete. Use this when you really need each workflow separate.
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  name: backfill-v1
spec:
  entrypoint: main
  # the backfill must use a service account which can create workflows
  # you should not - despite this example - use "argo-server"
  serviceAccountName: argo-server
  templates:
    - name: main
      steps:
        - - name: day
            template: create-job
            arguments:
              parameters:
                - name: date
                  value: "{{item}}"
            withSequence:
              # run for the 19th to the 21st
              start: "19"
              end: "21"
              format: "2020-05-%02X"
    # this template creates each workflow
    - name: create-job
      inputs:
        parameters:
          - name: date
      resource:
        action: apply
        manifest: |
          apiVersion: argoproj.io/v1alpha1
          kind: Workflow
          metadata:
            # using a name based on the date prevents re-creating resources,
            # making this more robust
            name: job-{{inputs.parameters.date}}
          spec:
            entrypoint: main
            templates:
              - name: main
                steps:
                  - - name: start-job
                      arguments:
                        parameters:
                          - name: date
                            value: "{{inputs.parameters.date}}"
                      templateRef:
                        name: job
                        template: main
---
# This version creates each job as part of the workflow, and limits concurrent jobs using
# `spec.parallelism`
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  name: backfill-v2
spec:
  entrypoint: main
  # limit to one job at a time
  parallelism: 1
  templates:
    - name: main
      steps:
        - - name: create-job
            templateRef:
              name: job
              template: main
            arguments:
              parameters:
                - name: date
                  value: "{{item}}"
            withSequence:
              # run for the 19th to the 21st
              start: "19"
              end: "21"
              format: "2020-05-%02X"
```

### Argo Workflow of Workflows Pattern

The **Workflow of Workflows** pattern in Argo allows you to run multiple workflows within a single parent workflow. This pattern enables the parent workflow to orchestrate several child workflows that execute sequentially.

***Workflowtemplate***

```yaml
apiVersion: argoproj.io/v1alpha1
kind: WorkflowTemplate
metadata:
  name: workflow-template-submittable
spec:
  entrypoint: print-message
  arguments:
    parameters:
      - name: message
        value: hello world
  templates:
    - name: print-message
      inputs:
        parameters:
          - name: message
      container:
        image: busybox
        command: [echo]
        args: ["{{inputs.parameters.message}}"]
```

```shell
argo template create Workflow-pattern/workflow-of-workflow/workflowtemplate.yaml -n argo
```

***DashBoard Output***
![DashBoard Output](images/workflow-of-workflow-workflowtemplate.png)

***Workflow***

```yaml
# This template demonstrates a workflow of workflows.
# Workflow triggers one or more workflows and manages them.
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: workflow-of-workflows-
spec:
  serviceAccountName: argo-workflow-argo-workflows-workflow-controller
  entrypoint: main
  templates:
    - name: main
      steps:
        - - name: workflow1
            template: resource-without-argument
            arguments:
              parameters:
              - name: workflowtemplate
                value: "workflow-template-submittable"
        - - name: workflow2
            template: resource-with-argument
            arguments:
              parameters:
              - name: workflowtemplate
                value: "workflow-template-submittable"
              - name: message
                value: "Welcome Argo"

    - name: resource-without-argument
      inputs:
        parameters:
          - name: workflowtemplate
      resource:
        action: create
        manifest: |
          apiVersion: argoproj.io/v1alpha1
          kind: Workflow
          metadata:
            generateName: workflow-of-workflows-1-
          spec:
            serviceAccountName: argo-workflow-argo-workflows-workflow-controller
            entrypoint: print-message
            workflowTemplateRef:
              name: {{inputs.parameters.workflowtemplate}}
        successCondition: status.phase == Succeeded
        failureCondition: status.phase in (Failed, Error)

    - name: resource-with-argument
      inputs:
        parameters:
          - name: workflowtemplate
          - name: message
      resource:
        action: create
        manifest: |
          apiVersion: argoproj.io/v1alpha1
          kind: Workflow
          metadata:
            generateName: workflow-of-workflows-2-
          spec:
            serviceAccountName: argo-workflow-argo-workflows-workflow-controller
            entrypoint: print-message
            arguments:
              parameters:
              - name: message
                value: {{inputs.parameters.message}}
            workflowTemplateRef:
              name: {{inputs.parameters.workflowtemplate}}
        successCondition: status.phase == Succeeded
        failureCondition: status.phase in (Failed, Error)
```

```shell
argo submit Workflow-pattern/workflow-of-workflow/workflow.yaml -n argo
```

***DashBoard Output***
![Workflow of Workflow Overview](images/Workflow-of-workflow-overview.png)
![Workflow Overview 1](images/Workflow-of-workflow-1.png)
![Workflow Overview 2](images/Workflow-of-workflow-2.png)


## Workflow Control Features

### Argo Workflow Timeout Control

Argo Workflow provides timeout controls to limit the execution time for both entire workflows and individual tasks. This feature helps automatically stop tasks that may be stuck or running indefinitely due to bugs, preventing resource wastage and reducing operational overhead.

- Use `activeDeadlineSeconds` to set a time limit for the **entire workflow**.
- Use `timeoutSeconds` to specify a timeout for **individual tasks** within the workflow.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: workflow-template-hello-world-
spec:
  entrypoint: hello-world
  serviceAccountName: argo-workflow-argo-workflows-workflow-controller
  activeDeadlineSeconds: 120 # Workflow-wide timeout
  templates:
  - name: hello-world
    timeoutSeconds: 60 # Template level timeout
    steps:                              # You should only reference external "templates" in a "steps" or "dag" "template".
      - - name: call-print-message
          templateRef:                  # You can reference a "template" from another "WorkflowTemplate or ClusterWorkflowTemplate" using this field
            name: cluster-workflow-template-print-message   # This is the name of the "WorkflowTemplate or ClusterWorkflowTemplate" CRD that contains the "template" you want
            template: print-message     # This is the name of the "template" you want to reference
            clusterScope: true          # This field indicates this templateRef is pointing ClusterWorkflowTemplate
          arguments:                    # You can pass in arguments as normal
            parameters:
            - name: message
              value: "hello world"
```

### Argo Workflow Retry Control

Retry control is another powerful feature in Argo Workflows that helps rerun a workflow without any human intervention if the workflow fails due to network issues or resources that are unavailable during runtime. Using retry, we can specify how many times a workflow should rerun itself to make it successful.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: workflow-template-hello-world-
spec:
  entrypoint: hello-world
  serviceAccountName: argo-workflow-argo-workflows-workflow-controller
  activeDeadlineSeconds: 120 # Workflow-wide timeout
  templates:
  - name: hello-world
    timeoutSeconds: 60 # Template level timeout
    retryStrategy:
      limit: 10     #Retry limit to re-run the workflow in case of any failure
    steps:                              # You should only reference external "templates" in a "steps" or "dag" "template".
      - - name: call-print-message
          templateRef:                  # You can reference a "template" from another "WorkflowTemplate or ClusterWorkflowTemplate" using this field
            name: cluster-workflow-template-print-message   # This is the name of the "WorkflowTemplate or ClusterWorkflowTemplate" CRD that contains the "template" you want
            template: print-message     # This is the name of the "template" you want to reference
            clusterScope: true          # This field indicates this templateRef is pointing ClusterWorkflowTemplate
          arguments:                    # You can pass in arguments as normal
            parameters:
            - name: message
              value: "hello world"
```
### Argo Workflow Exit Handler

An **Exit Handler** in Argo Workflows is used to define tasks that should run when the workflow exits, regardless of success or failure. It allows you to specify cleanup or notification steps that execute at the end of the workflow.

You can configure an exit handler to run a specific task upon workflow completion.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: exit-handlers-
spec:
  entrypoint: intentional-fail
  onExit: exit-handler                  # invoke exit-handler template at end of the workflow
  templates:
  # primary workflow template
  - name: intentional-fail
    container:
      image: alpine:latest
      command: [sh, -c]
      args: ["echo intentional failure; exit 1"]

  # Exit handler templates
  # After the completion of the entrypoint template, the status of the
  # workflow is made available in the global variable {{workflow.status}}.
  # {{workflow.status}} will be one of: Succeeded, Failed, Error
  - name: exit-handler
    steps:
    - - name: notify
        template: send-email
      - name: celebrate
        template: celebrate
        when: "{{workflow.status}} == Succeeded"
      - name: cry
        template: cry
        when: "{{workflow.status}} != Succeeded"
  - name: send-email
    container:
      image: alpine:latest
      command: [sh, -c]
      args: ["echo send e-mail: {{workflow.name}} {{workflow.status}} {{workflow.duration}}"]
  - name: celebrate
    container:
      image: alpine:latest
      command: [sh, -c]
      args: ["echo hooray!"]
  - name: cry
    container:
      image: alpine:latest
      command: [sh, -c]
      args: ["echo boohoo!"]
```

```shell
argo submit Handler/exithandler.yaml
```

***DashBoard Output***
![Exit Handler](images/exit-handler.png)
![Success Exit Handler](images/success-exit-handler.png)


### Argo Workflow Priority Control

When multiple workflows are running concurrently in Argo Workflows, you can control the order of execution by assigning priorities. Workflow priority allows you to specify which workflows should be scheduled and executed before others, helping to manage resource allocation and ensure critical workflows run first.

You can define the priority of a workflow using the `priority` field in the workflow specification.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: priority-example-
spec:
  priority: 10  # Higher value means higher priority
  entrypoint: whalesay
  templates:
    - name: whalesay
      container:
        image: docker/whalesay
        command: [cowsay]
        args: ["Hello from high priority workflow!"]
```

```shell
argo submit Handler/priority.yaml
```

***Reference - Argo Workflow Features***

For more details, refer to the official documentation:  
[Argo Workflow Features](https://argo-workflows.readthedocs.io/en/latest/retries/)

## Argo Workflows – Advanced Features

![Argo Event Architecture](https://argoproj.github.io/argo-events/assets/argo-events-architecture.png)

Main components of Argo Events are:

1. Event Source
2. Sensor
3. Eventbus
4. Trigger

**Event Sources** in Argo define where and how to listen for external events. They are custom resources that configure connections to event producers and specify the type of events to receive. Argo supports a wide range of event sources, including:

- AMQP
- AWS SNS
- AWS SQS
- Azure Event Hubs
- Azure Queue Storage
- Bitbucket / Bitbucket Server
- Calendar
- Emitter
- File-Based Events
- GCP Pub/Sub
- Generic EventSource
- GitHub / GitLab
- HDFS
- Kubernetes Resources
- Kafka
- MinIO
- NATS
- NetApp StorageGrid
- MQTT
- NSQ
- Pulsar
- Redis
- Slack
- Stripe
- Webhooks

---

**Sensors** are another type of custom resource that listen for events emitted by Event Sources. When an event occurs, sensors trigger actions such as starting Argo Workflows or other processes.

---

***EventBus***
The EventBus acts as the transport layer of Argo-Events by connecting the EventSources and Sensors.EventSources publish the events while the Sensors subscribe to the events to execute triggers.

There are three implementations of the EventBus:

1. [NATS](https://docs.nats.io/legacy/stan/intro) (deprecated)
2. [Jetstream](https://docs.nats.io/nats-concepts/jetstream)
3. [Kafka](https://kafka.apache.org/)

***Trigger***
A Trigger is the resource/workload executed by the sensor once the event dependencies are resolved.

![Argo Event Triggers](images/argo-events-triggers.png)

### Argo Workflow Event Binding

**Event Binding** in Argo Workflow connects one or more events from sensors to specific workflows. This allows workflows to be automatically triggered based on external events, enabling event-driven automation and integration.

### Reference - Argo Events

For more details, refer to the official documentation:  
[Argo Event](https://argoproj.github.io/argo-events/concepts/architecture/)
