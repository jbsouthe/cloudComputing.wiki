# EditRobot2.jsp, NewRobot.jsp, and ViewRobot.jsp

There are three EditRobot.jsp files - EditRobot, EditRobot2, and EditRobot3. Only EditRobot2.jsp is used (Specifically, it is used in CompileServlet.java and UpdateRobotServlet.java).

Similarly, there are two NewRobot.jsp files - NewRobot and NewRobot2. I don't know which one is "preferred", or if they both are used and simply have confusing names. Both files are accessed by other jsp files.

The data is stored at jdbc:mysql://localhost:3306/robocode. It seems pretty unsafe to hard-code the location of our database, and will most likely hinder our system's scalability.

Variable names in this file are pretty terrible (resultset, value1, value2, value3, map, domain_robot_map). value1 is a tenant, value2 is a domain, value3 is a robot, map is a Hashmap between tenants and their domains, domain_robot_map is a Hashmap between domains and their robots, and resultset is the result of the query "SELECT userID, packageID, robotID from robot".

# PlayBattle.jsp

Once again, there are two PlayBattles, PlayBattle.jsp and PlayBattle2.jsp. Here, it appears PlayBattle2.jsp contains HTML which is called by PlayBattle.jsp in the `Play()` function.

There is a bizarre function named `fifty()` which is identical to `isNumberKey()` except that it is used nowhere.