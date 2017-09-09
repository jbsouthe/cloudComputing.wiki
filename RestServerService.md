Every function @Consumes({ MediaType.APPLICATION_JSON }), @Produces({ MediaType.APPLICATION_JSON }), and is annotated as a POST request.

    @Path("/login")
    public class RestServerService {
		@Path("/user")
		public Response validateLogin(UserDTO userDTO)

		@Path("/saveRobot")
		public Response saveRobot(RobotDTO robotDTO)

		@Path("/listRobots")
		public Response getRobotList(RobotDTO robotDTO)

		@Path("/getRobocode")
		public Response getRobocode(RobotDTO robotDTO)

		@Path("/updateRobot")
		public Response updateRobot(RobotDTO robotDTO)

		@Path("/registerUser")
		public Response registerUser(UserDTO userDTO)

		@Path("/createdomain")
		public Response createdomain(DomainDTO domainDTO)

		@Path("/getRobotforBattle")
		public Response getRobotForBattle(String RobotName)
}