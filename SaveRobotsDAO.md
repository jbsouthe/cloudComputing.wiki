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