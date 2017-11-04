# Scoring

Scoring occurs in `/home/admin/cloudComputing/RobocodeV1/WebContent/RoboCode-Applet/fwdforce_com/appweb/src/robocode/peer/robot/RobotStatistics.java`

Previously, there were 6 factors contributing to the score: Survival, LastSurvivorBonus, BulletDamage, BulletKill, RammingDamage, and RammingKill. I removed all factors except BulletKill and RammingKill.