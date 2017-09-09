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