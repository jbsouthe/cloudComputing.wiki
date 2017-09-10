# Robocode Entities

### Domain

- DomainID (Integer)
- DomainName (String)
- CreatedDate (Date)

### Robots

- Robot_Id (Integer) (Primary Key)
- Robot_Name (String)
- RobotCode (String)
- Package_Id (String)
- User_Id (String)
- Tenant_Id (String)
- filePath (String)
- file (File)
- Robot_Description (String)
- Robot_Ranking (Integer)
- Created_Date (Date)
- Updated_Date (String)

### Users

- UserID (String)
- UserName (String)
- CreatedDate (Date)
- UpdatedDate (Date)
- LastSignOnTime (Date)
- AccountStatus (Bit)

# JSP Files
### EditRobot2.jsp, NewRobot.jsp, and ViewRobot.jsp

There are three EditRobot.jsp files - EditRobot, EditRobot2, and EditRobot3. Only EditRobot2.jsp is used (Specifically, it is used in CompileServlet.java and UpdateRobotServlet.java).

Similarly, there are two NewRobot.jsp files - NewRobot and NewRobot2. I don't know which one is "preferred", or if they both are used and simply have confusing names. Both files are accessed by other jsp files.

The data is stored at jdbc:mysql://localhost:3306/robocode. It seems pretty unsafe to hard-code the location of our database, and will most likely hinder our system's scalability.

Variable names in this file are pretty terrible (resultset, value1, value2, value3, map, domain_robot_map). value1 is a tenant, value2 is a domain, value3 is a robot, map is a Hashmap between tenants and their domains, domain_robot_map is a Hashmap between domains and their robots, and resultset is the result of the query "SELECT userID, packageID, robotID from robot".

### PlayBattle.jsp

Once again, there are two PlayBattles, PlayBattle.jsp and PlayBattle2.jsp. Here, it appears PlayBattle2.jsp contains HTML which is called by PlayBattle.jsp in the `Play()` function.

There is a bizarre function named `fifty()` which is identical to `isNumberKey()` except that it is used nowhere.

# RestServerService

Every function
* @Consumes({ MediaType.APPLICATION_JSON })
* @Produces({ MediaType.APPLICATION_JSON })
* is annotated as a POST request

---

	@Path("/login")
	public class RestServerService {

		@Path("/user")
		//accesses LoginDAO
		public Response validateLogin(UserDTO userDTO)

		@Path("/saveRobot")
		//accesses SaveRobotDAO
		public Response saveRobot(RobotDTO robotDTO)

		@Path("/listRobots")
		//accesses SaveRobotDAO
		public Response getRobotList(RobotDTO robotDTO)

		@Path("/getRobocode")
		//accesses SaveRobotDAO
		public Response getRobocode(RobotDTO robotDTO)

		@Path("/updateRobot")
		//accesses SaveRobotDAO
		public Response updateRobot(RobotDTO robotDTO)

		@Path("/registerUser")
		//accesses RegistrationDAO
		public Response registerUser(UserDTO userDTO)

		@Path("/createdomain")
		//accesses DomainDAO
		public Response createdomain(DomainDTO domainDTO)

		@Path("/getRobotforBattle")
		//accesses SaveRobotDAO
		public Response getRobotForBattle(String RobotName)
}

# Service Directory

To-Do

# Servlet Directory

To-Do

# SaveRobotDAO

Despite the misleading name, this class is a catch-all for functionality regarding storing and retrieving robots.

---

	public class SaveRobotDAO {

		//saves robot to database
		public String saveRobot(RobotDTO robotDTO)

		//returns all robots with same UserId and PackageId as input robot
		public List<RobotDTO> getRobotList(RobotDTO robotDTO)

		//??? I assume this returns a robot's code? Function body is confusing.
		public RobotDTO getRobocode(RobotDTO robotDTO)

		//writes robot's code to file specified by robotDTO.getFilePath()
		public String updateRobot(RobotDTO robotDTO)

		//retrieves robot with specified name from database
		public RobotDTO getRoboCodeforBattle(String robotName)