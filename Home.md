**_Welcome to the bballCentral wiki!_**

# About BBallSim

This app/service (once properly robust) is a basketball league simulation that would allow one to have a league with teams which they manage as owners and general managers would to build the best team and win championships. It would include simulated games and seasons to that effect.

This project is primarily intended to be a learning opportunity for the developers involved to try and build new technologies and patterns.

# Dependencies and Installations

The BBallSim relies on a set of microservices running in Kubernetes. Currently k8s is hosted on minikube but may possibly be moved to Azure at a later time when the app has reached some maturity.

Below are the dependencies required to run the BBallSim full application with installation instructions as needed.
_Note:_ If the dependency is another SwiftSandboxes repository, look to its README for installation instructions.

* **Minikube with VirtualBox**
  * https://kubernetes.io/docs/tasks/tools/install-minikube/
  * https://www.virtualbox.org/wiki/Downloads

* **Helm** (we use Helm to deploy to k8s)
  * https://helm.sh/docs/intro/install/
  * Check your helm repo using the following command: helm repo list
  * If the repo list is empty, run the following command: helm repo add stable https://kubernetes-charts.storage.googleapis.com/

* **MySql** 
  ###### _Note:_ One MySql DB instance might be used by multiple services. Each service would have its own schema. In a later, more robust scenario, we'd likely move to having multiple MySql databases instead of having services share a database with separate schemas to alleviate load and make independent deployment easier. Nevertheless, this info is currently here because we might share a single database instance for this initial, simplified version of the app.
  * MySql should be installed on the dev's local machine as well as on k8s.
    * **Local dev installation**
      * On mac: `brew install mysql`
    * **k8s Installation**:
      * `helm install bballsql --set mysqlRootPassword=<<askAbballCentralOwner>>,mysqlUser=<<yourUsername>>,mysqlPassword=<<passForYourUser>> stable/mysql`
      * Note that if we decide to move to one mysql instance per app, a new mysql instance could be deployed with the needed schema in place by adding it to the helm install command
        * Example: `helm install simsql --set mysqlRootPassword=<<askAbballCentralOwner>>,mysqlUser=<<yourUsername>>,mysqlPassword=<<passForYourUser>>,mysqlDatabase=commish stable/mysql`
        * See https://github.com/helm/charts/tree/master/stable/mysql
  * _Note:_ After helm install, the following instructions are given for how to connect to the DB directly from the host machine. It is expected that this will be the method developers will use for interacting directly with the DB (as opposed to through a service or etc.) during development.
    ``` 
    To connect to your database directly from outside the K8s cluster:
    MYSQL_HOST=127.0.0.1
    MYSQL_PORT=3306
    # Execute the following command to route the connection:
    kubectl port-forward svc/bballsql-mysql 3306
    mysql -h ${MYSQL_HOST} -P${MYSQL_PORT} -u root -p
    ```

* **Commish service**
  * https://github.com/SwiftSandboxes/commish

