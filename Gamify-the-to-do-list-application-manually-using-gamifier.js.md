1. To gamify the to-do-list application, you need to create a game and configure its game elements using gamification manager first. In this evaluation, the game of to-do-list application is already created and configured  based on this [[scenario |Scenario of To-do-list Game]]. Feel free to modify the game elements configuration of your group.

2. You can select your group's game in [gamification manager](http://gaudi.informatik.rwth-aachen.de:8073/spaces/gamificationmanager) and look at the configured game elements. Below are the game name for each group:

    * For group 1: todolistone
    * For group 2: todolisttwo
    * For group 3: todolistthree
    * For group 4: todolistfour
3. Clone the repository of the to-do-list application

    * For group 1: https://github.com/CAE-Dev/frontendComponent-ToDoListOne-Manual
    * For group 2: https://github.com/CAE-Dev/frontendComponent-ToDoListTwo-Manual
    * For group 3: https://github.com/CAE-Dev/frontendComponent-ToDoListThree-Manual
    * For group 4: https://github.com/CAE-Dev/frontendComponent-ToDoListFour-Manual

4. Clone [Gamifierjs](https://github.com/CAE-Gamified/Gamifierjs) repository
5. Copy *gamification* folder in Gamifierjs repository to your application folder
6. Include Gamifierjs files in widget.xml before \</head\> tag:

   ```
      <script type="text/javascript" src="{URL path}/gamification/aop.pack.js"></script>
      <script type="text/javascript" src="{URL path}/gamification/gamifier.js"></script>
      <script type="text/javascript" src="{URL path}/gamification/oidc-widget.js"></script>
   ```
7. Create new global variables in your to-do-list JavaScript application file that specify game ID and end point URL of Gamification Visualization Service (http://gaudi.informatik.rwth-aachen.de:8086/) in your application js file :

   ```
      var gameId = '<GAME_ID>', epURL = '<END_POINT_URL>';
   ```
   For example:
   ```
      var gameId = 'todolistapp', epURL = 'http://gaudi.informatik.rwth-aachen.de:8086/';
   ```
8. Call trigger action wherever you need in your code with this line :

   ```
      Gamifier.triggerAction('<actionId>');
   ```
   For example:
   ```
      Gamifier.triggerAction('addAction');
   ```
9. Deploy the gamified to-do-list application.
   * Push back to GitHub
   * (If not exist yet) Create a new space in (http://gaudi.informatik.rwth-aachen.de:8073/spaces/) with the name : 
      * For group 1: todolistmanualone
      * For group 2: todolistmanualtwo
      * For group 3: todolistmanualthree
      * For group 4: todolistmanualfour    
   * (If not exist yet) Add the gamified to-do-list application to the new space
10. (If not exist yet) Add Gamification visualization widget (https://rwth-acis.github.io/Gamification-Visualization-Frontend/widget.xml) to the space that contains the gamified to-do-list application.
11. Try the gamified to-do-list application
12. Go back to [home] (https://github.com/CAE-Gamified/Evaluation_Gamification_Framework/wiki) and continue to the next step