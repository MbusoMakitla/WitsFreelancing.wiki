**Overview**

Our architectural design for the app is based on a two tier layered architectural style where tier 0 is the persistence layer and tier 1 is the UI layer In the persistence layer, we have the lamp server which contains MySQL, Apache server and PHP. This layer also provides interface to the UI layer In the UI layer we only have an Android app is our user interface

We choose this design because we only have two layers which means that it will be easy to implement(easy development), also scalability influenced our decision as the app wont scale (we know an average number of students that will use this app). For agility, there won't be any new features that we will need to implement regularly. Performance in our system is not critical and test-ability is crucial our software. The above mentioned reasons lead to use the layered architecture out of all the other architectures.

We didnt include a persistence layer as we realized that there wont be a lot of connections occurring at the same time.

**Logical view**

Here is where we see all the modules and how they interact with each other. These are subsystems that work with each other to form the entire system. This view shows us the functionality that the system provides to end users. We used a class diagram to show this view.

![WitsFreelancing (2)](https://user-images.githubusercontent.com/47746167/63251608-5765ef00-c26e-11e9-8498-d6fd12c9345e.png)

Link to full UML diagram: https://drive.google.com/open?id=1UaBl7J4VLAevBbzQ277vRpVD2BTbx1Jq

**Process view**

This depicts how the process happens, it is the flow of logic within our software. The system will be represented as a series of communicating processing that will realise the entire system. This view also deals with the dynamic aspect of the system, explains the system processes and how they communicate. To illustrate this view, we used a UML process view diagram. In our process view, we see that our processes runs through 4 layers which are presentation layer, business layer, persistence layer and the database layer.

![process](https://user-images.githubusercontent.com/47746167/63291318-996d5000-c2c3-11e9-9424-72fc0b1e4dff.png)

**Component view**

We use a component diagram to illustrate our component view:

![componentview](https://user-images.githubusercontent.com/47746167/63250577-40be9880-c26c-11e9-837c-02cd3191ef8b.png)

**Allocation/Deployment View**

This is the view used as the view for deployment. It will be the view that the product owner will be interested in seeing, so they know how the system will be deployed. This will roughly translate to our physical system since it will be exactly how it is going to be implemented. It will also be used to assign work and roles to various stakeholders. We used a deployment diagram to illustrate this view. Our system runs on a two tier layer: Persistence layer and UI layer 

![Deployment](https://user-images.githubusercontent.com/47746167/63250871-e96cf800-c26c-11e9-8c9b-0bad75219cbf.png)

**Use case:**

![65989671-686b6800-e48a-11e9-9427-9b261b4aa6ed (1)](https://user-images.githubusercontent.com/47746167/66817008-4fa78b80-ef3b-11e9-805b-588db7a7a11b.png)

