This guide provides a step-by-step description of how to implement a [recommended continuous delivery pipeline](https://success.outsystems.com/Documentation/How-to_Guides/DevOps/How_to_build_an_OutSystems_continuous_delivery_pipeline) for OutSystems applications by leveraging the [LifeTime Deployment API](https://success.outsystems.com/Documentation/11/Reference/OutSystems_APIs/LifeTime_Deployment_API_v2) along with [Jenkins](https://jenkins.io/), an open-source automation server.

## Prerequisites

Please confirm that you have the following prerequisites before following the steps described in this guide:

### Jenkins Plugins

Ensure that you have the following Jenkins plugins installed:

| Plugin Name                                      | Version used for this guide |
| ------------------------------------------------ | ------- |
| [Blue Ocean](https://plugins.jenkins.io/blueocean) | 1.17.0 |
| [JUnit](https://plugins.jenkins.io/junit) | 1.28 |
| [Lockable Resources](https://plugins.jenkins.io/lockable-resources/) | 2.7 |
| [Pyenv Pipeline](https://plugins.jenkins.io/pyenv-pipeline) | 2.1.1 |
| [Pipeline Utility Steps](https://plugins.jenkins.io/pipeline-utility-steps/) | 2.15.2 |
| [Workspace Cleanup Plugin](https://plugins.jenkins.io/ws-cleanup/) | 0.45 |

You can install these plugins through the [Jenkins Plugin Manager](https://jenkins.io/doc/book/managing/plugins/).

### Other Requirements

In addition to the Jenkins plugins, you must also meet the following requirements:

#### Jenkins Remote Access API

Make sure that LifeTime is able to make calls to the [Jenkins Remote Access API](https://www.jenkins.io/doc/book/using/remote-access-api/).

#### Jenkins Agent

You should have at least one [Jenkins agent](https://www.jenkins.io/doc/book/using/using-agents/) with:

* Python 3 installed

* Access to PyPI.org

* HTTPS connectivity with LifeTime

* HTTPS connectivity with the front-end servers that are going to run test suites

> **Note:**
>
> Ensure that you also install the `pip` package installer in your agent.<br/>
> Additionally, for Windows OS agents, make sure to activate the option "Add Python to PATH" in the installation wizard.

## Step-by-step configuration guide

### 1. Register LifeTime Authentication Token as Jenkins Credential

You need to [create a LifeTime service account and generate an authentication token](https://success.outsystems.com/documentation/11/reference/outsystems_apis/lifetime_api_v2/rest_api_authentication/) to authenticate all requests to the Deployment API.

This token can then be configured as a Jenkins credential, allowing it to be reused throughout your pipelines via the corresponding credential ID, while keeping it secure and accessible only by authorized users.

From the Jenkins Dashboard, go to **Credentials**, select **System** and **Global credentials (unrestricted)** (or you can opt to store the credential in a different domain).

Select **Add Credentials** and provide the following configuration values:

* **Kind:** _Secret text_
* **Scope:** _Global_
* **Secret:** _&lt;your LifeTime authentication token&gt;_
* **ID:** _LifeTimeServiceAccountToken_
* **Description:** _Authentication token required for invoking LifeTime Deployment API._

![Add Credentials](images/jenkins-add-credentials.png)

### 2. Publish OutSystems Forge Components

#### 2.1 Publish Properties Services in all environments (Optional)

Properties Services allows you to get and set Site Properties, Timers, REST References, and SOAP Reverences from the pipelines.

To install the Properties Services, download the [Properties Services](https://www.outsystems.com/forge/component-overview/3966/properties-services) and publish it on every environment that you'd like to have this functionality using Service Center. Alternatively, you can install the component directly from the Service Studio interface.

![properties-services](https://user-images.githubusercontent.com/50829192/198004116-85b53dd6-321b-4f11-9b24-b9cf6db67d81.png)


#### 2.2 Publish Properties Management in the LifeTime environment (Optional)

Properties Management provides the APIs to externally use the Properties Services component.

To install the Properties Management, download the [Properties Management](https://www.outsystems.com/forge/component-overview/947/properties-management) and publish it on the LifeTime environment using Service Center. Alternatively, you can install the component directly from the Service Studio interface.

![properties-management](https://user-images.githubusercontent.com/50829192/198004164-dbca5da4-0751-4a2a-8a85-d77cb58dcc50.png)

#### 2.3 Publish CI/CD probe in the Regression environment

To retrieve environment-specific information that is required when running the continuous delivery pipeline, the [CI/CD Probe](https://www.outsystems.com/forge/component-overview/6528/ci-cd-probe) Forge component must be installed on the Regression environment of your deployment pipeline.

To install the CI/CD probe, download the [CI/CD Probe matching your Platform Server version](https://www.outsystems.com/forge/component-versions/6528) and publish it on the Regression environment using Service Center. Alternatively, you can install the component directly from the Service Studio interface.

![cicd-probe](https://user-images.githubusercontent.com/50829192/198004209-7b498134-b634-46c5-a1c1-db8328b608a0.png)

> **Note**
>
> For the time being, the CI/CD Probe is only used for discovering the endpoints of existing BDD test scenarios in the target environment. Additional functionality may be added to the CI/CD Probe in future iterations.

### 3. Create Jenkins Pipeline using template definition file

To orchestrate the flow of activities for the continuous delivery pipeline you’ll need to create a Jenkins pipeline. The easiest way to do this is by providing a [Jenkinsfile](https://jenkins.io/doc/book/pipeline/jenkinsfile/) text file containing the pipeline definition.

A template Jenkinsfile for the OutSystems continuous delivery pipeline [is provided here](https://github.com/OutSystems/outsystems-pipeline/tree/master/examples/jenkins).

Create your own copy of the supplied Jenkinsfile template and make sure that the following pipeline **environment variables** are properly set inside the newly created Jenkinsfile:

| Name | Value | Example value |
|------|-------|---------------|
| LifeTimeHostname | &lt;Hostname of LifeTime environment&gt; | lifetime.example.com |
| LifeTimeAPIVersion | &lt;Version of LifeTime Deployment API to use&gt; | 2 |
| DevelopmentEnvironmentLabel | &lt;Name of Development environment as defined on LifeTime&gt; | Development |
| RegressionEnvironmentLabel | &lt;Name of Regression environment as defined on LifeTime&gt; | Regression |
| AcceptanceEnvironmentLabel | &lt;Name of Acceptance environment as defined on LifeTime&gt; | Acceptance |
| PreProductionEnvironmentLabel | &lt;Name of Pre-Production environment as defined on LifeTime&gt; | Pre-Production |
| ProductionEnvironmentLabel | &lt;Name of Production environment as defined on LifeTime&gt; | Production |
| AuthorizationToken| &lt;ID of Jenkins credential that stores the LifeTime authentication token&gt; | - |
| CICDProbeEnvironmentURL | &lt;URL of environment where CI/CD probe is deployed&gt; | `https://regression-env.acmecorp.com/` |
| BDDFrameworkEnvironmentURL | &lt;URL of environment where BDD tests will run automatically&gt; | `https://regression-env.acmecorp.com/` |


It is highly advisable to store your custom Jenkinsfile using a version control system such as Git, as this ensures that you are able to keep track of any changes made to your pipeline definition going forward. Additionally, any other supporting artifacts that you may need to run your continuous delivery pipeline can also be stored in a single location alongside the Jenkinsfile, and synced to the pipeline workspace folder on every run.

From the Jenkins Dashboard, go to **New Item**, select **Pipeline** and name it _&lt;YourApp&gt;-CD-Pipeline_.

![Jenkins Pipeline](images/jenkins-pipeline.png)

> **Note**
>
> To better organize your Jenkins dashboard you can opt to create the Jenkins pipeline inside an existing **Folder**.

In the **Pipeline** section, select option **Pipeline script from SCM** in the **Definition** field and provide the following configuration values:

* **SCM:** _&lt;Source control management system that hosts the Jenkinsfile pipeline definition&gt;_
* **Repository URL:** _&lt;URL of the Jenkinsfile in the source control management system&gt;_
* **Credentials:** _&lt;Credentials used by Jenkins to fetch content from the source control management system&gt;_

The Jenkins pipeline created using the provided pipeline definition file contains 6 sequential stages, each one performing one or more actions as described in the following table:

| Stage | Actions performed |
|-------|-------------------|
| **Install Python Dependencies** | Install required Python dependencies for running pipeline activities. |
| **Get and Deploy Latest Tags** | Fetch the latest versions (tags) in DEV for the configured Applications and deploy them to REG environment. |
| **Run Regression** | Generate Python script for running BDD test scenarios using unittest module.<br/><br/>Run unit test suite and publish test results report. |
| **Accept Changes** | Deploy the latest versions (tags) for the configured applications (excluding test apps) from REG to ACC environment.<br/><br/>Wait for input from an authorized user to accept changes and proceed until production. |
| **Deploy Dry-Run** | Deploy the latest versions (tags) for the configured applications from ACC to PRE environment. |
| **Deploy Production** | If the dry-run is successful, immediately trigger the deployment to PRD of the latest versions (tags) for the configured applications. |

> **Note**
>
> Most of the workload throughout the pipeline is performed by calling a set of functions from the [outsystems-pipeline](https://pypi.org/project/outsystems-pipeline/) Python package, distributed by OutSystems on the Python Package Index (PyPI) repository.

The following picture shows a successful pipeline run using the Blue Ocean plugin:

![Successful pipeline run](images/jenkins-blue-ocean-success.png)

By leveraging the test-execution REST API, the Jenkins pipeline is able to [run tests written with the BDD Framework](https://www.outsystems.com/blog/posts/automate-bddframework-testing/) in the list of configured test applications. The outcome of this action is presented as a JUnit test report that seamlessly integrates with the Jenkins UI, as shown in the following picture:

![Test report](images/jenkins-test-report-success.png)

Whenever the **Run Regression** fails, the ongoing pipeline run is marked as unstable and all subsequent stages are skipped, thus preventing a release candidate version to proceed further down the pipeline. The pipeline test report displays which tests failed and why, for easier troubleshooting of the regression errors.

![Pipeline run with failed regression](images/jenkins-blue-ocean-fail.png)

![Test report with failed regression test](images/jenkins-test-report-fail.png)

Whenever the pipeline reaches the **Accept Changes** stage, Jenkins [halts the pipeline execution](https://jenkins.io/doc/pipeline/steps/pipeline-input-step/) until an authorized user makes the decision to either accept or reject the release candidate version and proceed until production without further human intervention.

![Pipeline run waiting for the decision of an authorized user](images/jenkins-blue-ocean-halt.png)

![Jenkins UI waiting for input of an authorized user](images/jenkins-approval-input.png)

This step in the pipeline definition serves as the "push-button" device mentioned in the Introduction section, where all the necessary actions for successfully deploying to production a release candidate that has gone through the deployment pipeline are carried out by pushing a button.

### 4. Trigger pipeline execution remotely

Triggering subsequent pipeline runs can be made directly from the Jenkins UI, as needed. This approach, however, is not desirable as it would require provisioning a Jenkins user account for each person that is allowed to trigger the pipeline - in the worst-case scenario, a Jenkins account per developer.

On the other hand, the purpose of the deployment pipeline is to reduce the amount of manual work required throughout the pipeline’s flow of activities.

To address this issue, the [Trigger Pipeline](https://www.outsystems.com/forge/component-overview/5670/trigger-pipeline) LifeTime plugin available on the OutSystems Forge automatically detects when new versions (tags) are available for a configured subset of LifeTime applications and triggers an associated Jenkins pipeline by leveraging the Jenkins REST API.

#### 4.1 Install the Trigger Pipeline LifeTime plugin
To install the Trigger Pipeline plugin, download the [Trigger Pipeline plugin matching your Platform Server version](https://www.outsystems.com/forge/component-versions/5670) and publish it to your LifeTime environment using Service Center. Alternatively, you can install the component directly from the Service Studio interface.

![Trigger Pipeline on OutSystems Forge](images/forge-trigger-pipeline.png)

#### 4.2 Configure the Trigger Pipeline LifeTime plugin

Configure the Trigger plugin module in your Lifetime Service Center using the following steps.

#### 4.2.1 Integrations configuration

Access the integrations tab and configure the following REST APIs:

* **LifeTimeAPI:** _`https://your-lifetime-example.com/lifetimeapi/rest/v2`_
* **PropertiesAPI:** _`https://your-lifetime-example.com/PropertiesAPI/rest/v1`_

#### 4.2.2  Site Properties configuration

Access the Site Properties tab and configure the following properties:

* **Feature_UseTriggerManifest:** _True_
* **ServiceAccountToken:** &lt;your LifeTime authentication token&gt;

> **Note:**<br/>
>
> If you wish to tag changes on the fly when triggering the pipeline, the Service Account must have at least Change & Deploy permissions on the target environment.<br/>

#### 4.3 Configure the plugin Default Server Settings

After the plugin is successfully published in the LifeTime environment, select **Configure Triggers** from the plugin landing page in LifeTime and configure the following parameters:

* **Source Environment:** _&lt;Select your OutSystems Development environment&gt;_
* **Pipeline Server Type:** _Jenkins_
* **Pipeline Server Address:** _&lt;Your Jenkins instance base URL&gt;_
* **Pipeline Server Credentials:** _&lt;Username and API token for Jenkins user account with enough permissions for running pipeline jobs&gt;_

![Trigger Pipeline configuration](images/trigger-pipeline-config-jenkins.png)

One or more pipeline triggers can be configured by providing the following data:

* **Pipeline:** _&lt;Unique name that identifies the pipeline in Jenkins (including folders)&gt;_
* **Applications:** _&lt;List of LifeTime applications that will trigger the CI/CD pipeline, identifying which ones are Test applications&gt;_

![Configure applications that trigger the CI/CD pipeline](images/trigger-pipeline-details.png)

After the Trigger Pipeline plugin is properly configured, the dashboard screen will show the list of pipeline triggers, along with the current versions in Development of the LifeTime applications defined for each pipeline scope.  

Once there are new application versions available for triggering a pipeline, a button is shown that allows running the pipeline on-demand without the need to log in to Jenkins.

![List of pipelines that can be triggered on-demand](images/trigger-pipeline.png)

Alternatively, pipelines can be triggered automatically through the **CheckNewVersionsForPipeline** timer that periodically checks if there are new application versions in Development within the scope of each configured pipeline.

To enable this timer, go to the Service Center console of your LifeTime environment and configure a desirable schedule. The minimum configurable interval is 5 minutes.

![Configure timer CheckNewVersionsForPipeline](images/trigger-pipeline-timer.png)

> **Note**
>
> A pipeline cannot be triggered while there are still **pending** changes (within the pipeline scope) that have not yet been tagged in LifeTime. The reason for this is to avoid running the pipeline while the changeset is still open and the commit stage has not yet been finalized.
