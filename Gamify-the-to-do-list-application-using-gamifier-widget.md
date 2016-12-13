
1. Go to CAE Frontend Component Generator Space and log in using Learning layers account (Make a new account if you don't have one).

   * CAE frontend component generator space:

     * For group 1: [CAE Frontend Component Generator Eval Space One](http://gaudi.informatik.rwth-aachen.de:8073/spaces/caefrontendcomponentevalone)
     * For group 2: [CAE Frontend Component Generator Eval Space Two](http://gaudi.informatik.rwth-aachen.de:8073/spaces/caefrontendcomponentevaltwo)
     * For group 3: [CAE Frontend Component Generator Eval Space Three](http://gaudi.informatik.rwth-aachen.de:8073/spaces/caefrontendcomponentevalthree)
     * For group 4: [CAE Frontend Component Generator Eval Space Four](http://gaudi.informatik.rwth-aachen.de:8073/spaces/caefrontendcomponentevalfour)

2. Load an application model using *Frontend component persistence widget* or create a new application model and store it (Please don't click the store button in *Frontend component persistence widget*, otherwise the refined code in repository will be replaced by the new code).

   * Game name:
         * For group 1: ToDoListOne, Version: 0.1
         * For group 2: ToDoListTwo, Version: 0.1
         * For group 3: ToDoListThree, Version: 0.1
         * For group 4: ToDoListFour, Version: 0.1
3. Go to gamifier widget and follow the steps in the widget
   1. Design
      <p align="center">
      <img src="https://github.com/rwth-acis/Gamification-Framework/blob/master/docs/image/gamifierstep.PNG" width="400">
      </p>
      1. (If not created or configured) [Configure the game elements](https://github.com/rwth-acis/Gamification-Framework/wiki/Configure-the-Game-Elements) in [gamification manager](http://gaudi.informatik.rwth-aachen.de:8073/spaces/gamificationmanager). To gamify the to-do-list application, you need to create a game and configure its game elements using gamification manager first. In this evaluation, the game of to-do-list application is already created and configured based on this [[scenario |Scenario of To-do-list Game]]. Feel free to modify the game elements configuration of your group. Below are the game name for each group:

        * For group 1: todolistone
        * For group 2: todolisttwo
        * For group 3: todolistthree
        * For group 4: todolistfour

      2. Load data (application model and actions of gamification)
   2. Integrate
      <p align="center">
      <img src="https://github.com/rwth-acis/Gamification-Framework/blob/master/docs/image/gamifierstep2.PNG" width="400">
      </p>
      * Match HTML element's event captured from application model and action of gamification
   3. Play
      <p align="center">
      <img src="https://github.com/rwth-acis/Gamification-Framework/blob/master/docs/image/gamifierstep3.PNG" width="400">
      </p>
      1. Check *Generate space* checkbox if you want to create a new space contains *gamification visualization widget* and the *gamified application widget*
      2. Define new gamified version repository and space name
         * For group 1: todolistaopone
         * For group 2: todolistaoptwo
         * For group 3: todolistaopthree
         * For group 4: todolistaopfour
      3. Deploy!
      4. Go to the new space or create a new space (If not generated) and add *gamification visualization widget* and the *gamified application widget*
4. Try the gamified to-do-list application
