# Trigger Pipeline Connector

Welcome to the documentation for the latest feature of the [LifeTime Pipeline Trigger Plugin](https://www.outsystems.com/forge/component-overview/5670/trigger-pipeline): the **Trigger Pipeline Connector**. This addition empowers you to customize CI/CD pipeline triggers according to your preferred tool, be it GitLab Pipelines, GitHub Actions, GoCD, or any other CI/CD solution.

## 1. Introduction

The **Trigger Pipeline Connector** enhances your CI/CD pipeline triggering options. Regardless of your chosen CI/CD tool, this approach allows you to customize the API calls for triggering your pipelines.

## 2. Customize API

### 2.1 Clone the TriggerPipelineConnector Module

To customize the API call that will be made to your CI/CD tool, clone the TriggerPipelineConnector module and customize the TriggerPipelineServer server action to implement the logic of the API call that will be made to your CI/CD tool.

![image](https://github.com/OutSystems/outsystems-pipeline/assets/50829192/6a7d8411-10d3-4a47-baa6-205c9355777d)


## 3. Configure the Trigger Pipeline LifeTime Plugin
Use the following steps to set up your custom Connector in the Trigger plugin module.

### 3.1 Get the API Key from your custom Connector module
To obtain the API Key, access the Site Properties tab and retrieve the APIKey value.

### 3.2 Configure TriggerPipeline module

#### 3.2.1 Site Properties Configuration

Access the Site Properties tab and set the ConnectorAPIKey with the APIKey value.

#### 3.2.2 Integration configuration

Access the integrations tab and configure the following REST API:

* **ConnectorAPI:** _`https://your-lifetime-example.com/your-custom-pipeline-connector-module/rest/ConnectorAPI`_

## 4. Create Pipeline Triggers using your custom Connector
### 4.1 Configure the plugin Default Server Settings
Select **Configure Triggers** from the plugin landing page in LifeTime and configure the following parameters:

* **Source Environment:** _&lt;Select your OutSystems source environment.&gt;_
* **Pipeline Server Type:** _Other_
* **Pipeline Server Address:** _&lt;Your Pipeline Server instance address.&gt;_
* **Pipeline Server Credentials:** _&lt;Credentials of an account with enough permissions for running pipeline jobs.&gt;_

![image](https://github.com/OutSystems/outsystems-pipeline/assets/50829192/9702d575-48cf-4be8-b156-70a1c533d4e5)


### 4.2 Create a Pipeline Trigger
Pipeline triggers can be configured by providing the following data:

* **Pipeline:** _&lt;Unique name that identifies the pipeline&gt;_
* **Trigger on Schedule:** _&lt;Flag to trigger the pipeline based on a predefined schedule&gt;_
* **Source Environment:** _&lt;Select your OutSystems source environment.&gt;_
* **Environment Labels (optional):** _&lt;Define the label assigned to each OutSystems environment along the deployment path&gt;_
* **Applications:** _&lt;List of LifeTime applications that will trigger the CI/CD pipeline, identifying which ones are Test applications&gt;_

