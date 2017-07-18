## Project View ##

Projects usually maintain the source on a private or a read-only repository. Users always look for a central location where they could find the information on project state i.e. bugs on the current release or new specifications coming in the later releases. Also, it's great if the users could interact with each other or with the developers on a specific bug or specification. These options are available on various tools but interaction between users and developers has some limitations. Also, the notifications on specific areas is really helpful.

I propose a tracking tool that will interact with GitHub to fetch the project details. Users and developers can use this to create new bugs or blueprints, check the status or follow it for any update. Users can also follow other users or developers. Apart from this, they can interact with each other via messaging applications like Slack or IRC Cloud or receive notifications on the same.

**1. Domain Objects(DO) and Users**   
Project, Bug and Blueprint will be 3 potential domain objects for this that will be used by project owner, developers/contributors and users.   

**2. DO-to-DO interaction**   
A bug or a blueprint will be mapped to a project. Also, a bug may be mapped to a blueprint as it occurred with the new specification.   

**3. User-to-DO interaction**   
Project Owner can create a project and assign developers to it. Developers working on the assigned projects can update on the bugs and specifications here. This information will be available to the users to learn about different bugs or specs. Users and developers can create a new bug or blueprint, comment on the existing ones or follow one for updates.   

**4. User-to-user interaction**   
Apart from bug or blueprint, a user can follow a user or developer to receive the notification on any updates made by them. This notification could also be more specific like from a specific developer or a bug on a specific project. The users can also interact with other users or developers over a messaging system, participate in online meetings and get the chat logs at later point in time.