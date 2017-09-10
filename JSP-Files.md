# EditRobot2.jsp and NewRobot.jsp

There are three EditRobot.jsp files - EditRobot, EditRobot2, and EditRobot3.

Only EditRobot2.jsp is used (Specifically, it is used in CompileServlet.java and UpdateRobotServlet.java).

The data is stored at jdbc:mysql://localhost:3306/robocode. It seems pretty unsafe to hard-code the location of our database, and will most likely hinder our system's scalability.

Variable names in this file are pretty terrible (value1, value2, and value3). value1 is a tenant, value2 is a domain, and value3 is a robot.