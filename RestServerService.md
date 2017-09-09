Every function @Consumes({ MediaType.APPLICATION_JSON }), @Produces({ MediaType.APPLICATION_JSON }), and is annotated as a POST request.

    @Path("/login")
    public class RestServerService {
		@Path("/user")
		public Response validateLogin(UserDTO userDTO)
		//accesses LoginDAO

		@Path("/saveRobot")
		public Response saveRobot(RobotDTO robotDTO)
		//accesses SaveRobotDAO

		@Path("/listRobots")
		public Response getRobotList(RobotDTO robotDTO)
		//accesses SaveRobotDAO

		@Path("/getRobocode")
		public Response getRobocode(RobotDTO robotDTO)
		//accesses SaveRobotDAO

		@Path("/updateRobot")
		public Response updateRobot(RobotDTO robotDTO)
		//accesses SaveRobotDAO

		@Path("/registerUser")
		public Response registerUser(UserDTO userDTO)
		//accesses RegistrationDAO

		@Path("/createdomain")
		public Response createdomain(DomainDTO domainDTO)
		//accesses DomainDAO

		@Path("/getRobotforBattle")
		public Response getRobotForBattle(String RobotName)
		//accesses SaveRobotDAO
}