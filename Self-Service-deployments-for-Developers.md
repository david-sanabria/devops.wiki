**Self-Service deployments**

There is an option for Developer to deploy an application or application component to designated environment as self-service using Jenkins automation server.

Before performing a deployment developer should make sure he/she has login credentials as well as permissions required to run specific deployment job.

After successful login deployment job could be initiated with available parameters from specific environment folder on Jenkins server (like “Pre-Integration Environment” or “Integration Environment”).

In most cases deployment job should be initiated by pressing “Build with Parameters” button from the navigation pane on the left.

Deployment process log is available from build job console output. “Console Output” button is located in deployment job navigation pane.

Dashboard view will be updated right after deployment job and should indicate deployed version of application or component 

In case of failure developer will be notified via e-mail or/and slack. Also team members related to the deployment job project will be notified as well. 



***

**Troubleshooting**

Last string of console output will indicate either success or failure of the deployment job.

In case of failed deployment job or unexpected results, deployment job should be re-run with previously working parameters. These could be found from deployment list history by clicking “Parameters” after in specific job navigation pane.

In case if developer could not identify and re-run deployment job successfully, issue should be addressed to DevOps.  
