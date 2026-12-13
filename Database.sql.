-- MySQL dump 10.13  Distrib 8.0.45, for Win64 (x86_64)
--
-- Host: localhost    Database: university_labs
-- ------------------------------------------------------
-- Server version	8.0.46

/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!50503 SET NAMES utf8 */;
/*!40103 SET @OLD_TIME_ZONE=@@TIME_ZONE */;
/*!40103 SET TIME_ZONE='+00:00' */;
/*!40014 SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0 */;
/*!40014 SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0 */;
/*!40101 SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='NO_AUTO_VALUE_ON_ZERO' */;
/*!40111 SET @OLD_SQL_NOTES=@@SQL_NOTES, SQL_NOTES=0 */;

--
-- Table structure for table `enrollments`
--

DROP TABLE IF EXISTS `enrollments`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `enrollments` (
  `student_id` int NOT NULL,
  `schedule_id` int NOT NULL,
  `enrolled_at` timestamp NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`student_id`,`schedule_id`),
  KEY `schedule_id` (`schedule_id`),
  CONSTRAINT `enrollments_ibfk_1` FOREIGN KEY (`student_id`) REFERENCES `students` (`student_id`) ON DELETE CASCADE,
  CONSTRAINT `enrollments_ibfk_2` FOREIGN KEY (`schedule_id`) REFERENCES `teacher_courses` (`schedule_id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `enrollments`
--

LOCK TABLES `enrollments` WRITE;
/*!40000 ALTER TABLE `enrollments` DISABLE KEYS */;
INSERT INTO `enrollments` VALUES (2022030,2,'2026-11-15 20:55:29'),(2022030,6,'2026-11-15 20:55:29'),(2022030,8,'2026-11-15 20:55:29'),(2022031,3,'2026-11-15 20:55:29'),(2022031,7,'2026-11-15 20:55:29'),(2022031,8,'2026-11-15 20:55:29'),(2022032,2,'2026-11-15 20:55:29'),(2022032,6,'2026-11-15 20:55:29'),(2022032,8,'2026-11-15 20:55:29'),(2022033,5,'2026-11-15 20:55:29'),(2022033,6,'2026-11-15 20:55:29'),(2022033,8,'2026-11-15 20:55:29'),(2023001,1,'2026-11-15 20:55:29'),(2023001,2,'2026-11-15 20:55:29'),(2023001,4,'2026-11-15 20:55:29'),(2023002,1,'2026-11-15 20:55:29'),(2023002,2,'2026-11-15 20:55:29'),(2023002,6,'2026-11-15 20:55:29'),(2023003,1,'2026-11-15 20:55:29'),(2023003,4,'2026-11-15 20:55:29'),(2023003,6,'2026-11-15 20:55:29'),(2023004,2,'2026-11-15 20:55:29'),(2023004,4,'2026-11-15 20:55:29'),(2023004,8,'2026-11-15 20:55:29'),(2024010,1,'2026-11-15 20:55:29'),(2024010,4,'2026-11-15 20:55:29'),(2024010,5,'2026-11-15 20:55:29'),(2024011,1,'2026-11-15 20:55:29'),(2024011,3,'2026-11-15 20:55:29'),(2024011,5,'2026-11-15 20:55:29'),(2024012,4,'2026-11-15 20:55:29'),(2024012,5,'2026-11-15 20:55:29'),(2024012,6,'2026-11-15 20:55:29'),(2024013,1,'2026-11-15 20:55:29'),(2024013,3,'2026-11-15 20:55:29'),(2024013,5,'2026-11-15 20:55:29'),(2024014,1,'2026-11-15 20:55:29'),(2024014,2,'2026-11-15 20:55:29'),(2024014,4,'2026-11-15 20:55:29'),(2024015,1,'2026-11-15 20:55:29'),(2024015,3,'2026-11-15 20:55:29'),(2024015,7,'2026-11-15 20:55:29'),(2025020,3,'2026-11-15 20:55:29'),(2025020,7,'2026-11-15 20:55:29'),(2025021,3,'2026-11-15 20:55:29'),(2025021,7,'2026-11-15 20:55:29'),(2025022,1,'2026-11-15 20:55:29'),(2025022,4,'2026-11-15 20:55:29'),(2025023,1,'2026-11-15 20:55:29'),(2025023,4,'2026-11-15 20:55:29'),(2025024,1,'2026-11-15 20:55:29'),(2025024,5,'2026-11-15 20:55:29'),(2025025,1,'2026-11-15 20:55:29'),(2025025,5,'2026-11-15 20:55:29');
/*!40000 ALTER TABLE `enrollments` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `fault_reports`
--

DROP TABLE IF EXISTS `fault_reports`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `fault_reports` (
  `fault_id` int NOT NULL AUTO_INCREMENT,
  `lab_id` int NOT NULL,
  `device_name` varchar(50) COLLATE utf8mb4_unicode_ci NOT NULL,
  `description` text COLLATE utf8mb4_unicode_ci NOT NULL,
  `fault_type` enum('hardware','software','unknown') COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT 'unknown',
  `reported_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`fault_id`),
  KEY `lab_id` (`lab_id`),
  CONSTRAINT `fault_reports_ibfk_1` FOREIGN KEY (`lab_id`) REFERENCES `labs` (`lab_id`)
) ENGINE=InnoDB AUTO_INCREMENT=9 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `fault_reports`
--

LOCK TABLES `fault_reports` WRITE;
/*!40000 ALTER TABLE `fault_reports` DISABLE KEYS */;
INSERT INTO `fault_reports` VALUES (1,1,'PC-03','Computer will not boot after a power outage','hardware','2026-11-15 20:50:06'),(2,1,'PC-07','Windows shows blue screen after update','software','2026-11-15 20:50:06'),(3,1,'PC-12','Monitor is dead and the PC beeps at startup','hardware','2026-11-15 20:50:06'),(4,2,'PC-01','Keyboard keys not working','hardware','2026-11-15 20:50:06'),(5,2,'PC-09','Program will not open and shows an error message','software','2026-11-15 20:50:06'),(6,3,'PC-05','Computer is very slow and may have a virus','software','2026-11-15 20:50:06'),(7,4,'PC-02','Fan is noisy and the PC overheats','hardware','2026-11-15 20:50:06'),(8,5,'PC-14','MATLAB installation failed','software','2026-11-15 20:50:06');
/*!40000 ALTER TABLE `fault_reports` ENABLE KEYS */;
UNLOCK TABLES;
/*!50003 SET @saved_cs_client      = @@character_set_client */ ;
/*!50003 SET @saved_cs_results     = @@character_set_results */ ;
/*!50003 SET @saved_col_connection = @@collation_connection */ ;
/*!50003 SET character_set_client  = utf8mb4 */ ;
/*!50003 SET character_set_results = utf8mb4 */ ;
/*!50003 SET collation_connection  = utf8mb4_0900_ai_ci */ ;
/*!50003 SET @saved_sql_mode       = @@sql_mode */ ;
/*!50003 SET sql_mode              = 'ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION' */ ;
DELIMITER ;;
/*!50003 CREATE*/ /*!50017 DEFINER=`root`@`localhost`*/ /*!50003 TRIGGER `trg_fault_classify` BEFORE INSERT ON `fault_reports` FOR EACH ROW BEGIN
    IF NEW.fault_type = 'unknown' THEN
        SET NEW.fault_type =
        fn_fault_type(NEW.description);
    END IF;
END */;;
DELIMITER ;
/*!50003 SET sql_mode              = @saved_sql_mode */ ;
/*!50003 SET character_set_client  = @saved_cs_client */ ;
/*!50003 SET character_set_results = @saved_cs_results */ ;
/*!50003 SET collation_connection  = @saved_col_connection */ ;
/*!50003 SET @saved_cs_client      = @@character_set_client */ ;
/*!50003 SET @saved_cs_results     = @@character_set_results */ ;
/*!50003 SET @saved_col_connection = @@collation_connection */ ;
/*!50003 SET character_set_client  = utf8mb4 */ ;
/*!50003 SET character_set_results = utf8mb4 */ ;
/*!50003 SET collation_connection  = utf8mb4_0900_ai_ci */ ;
/*!50003 SET @saved_sql_mode       = @@sql_mode */ ;
/*!50003 SET sql_mode              = 'ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION' */ ;
DELIMITER ;;
/*!50003 CREATE*/ /*!50017 DEFINER=`root`@`localhost`*/ /*!50003 TRIGGER `trg_fault_count` AFTER INSERT ON `fault_reports` FOR EACH ROW BEGIN
    INSERT INTO lab_broken_computers
    (lab_id, broken_count)
    VALUES (NEW.lab_id, 1)
    ON DUPLICATE KEY UPDATE
    broken_count = broken_count + 1;
END */;;
DELIMITER ;
/*!50003 SET sql_mode              = @saved_sql_mode */ ;
/*!50003 SET character_set_client  = @saved_cs_client */ ;
/*!50003 SET character_set_results = @saved_cs_results */ ;
/*!50003 SET collation_connection  = @saved_col_connection */ ;

--
-- Table structure for table `lab_broken_computers`
--

DROP TABLE IF EXISTS `lab_broken_computers`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `lab_broken_computers` (
  `lab_id` int NOT NULL,
  `broken_count` int NOT NULL DEFAULT '0',
  PRIMARY KEY (`lab_id`),
  CONSTRAINT `lab_broken_computers_ibfk_1` FOREIGN KEY (`lab_id`) REFERENCES `labs` (`lab_id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `lab_broken_computers`
--

LOCK TABLES `lab_broken_computers` WRITE;
/*!40000 ALTER TABLE `lab_broken_computers` DISABLE KEYS */;
INSERT INTO `lab_broken_computers` VALUES (1,3),(2,2),(3,1),(4,1),(5,1);
/*!40000 ALTER TABLE `lab_broken_computers` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `labs`
--

DROP TABLE IF EXISTS `labs`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `labs` (
  `lab_id` int NOT NULL AUTO_INCREMENT,
  `lab_number` varchar(20) COLLATE utf8mb4_unicode_ci NOT NULL,
  `study_day` enum('Saturday','Sunday','Monday','Tuesday','Wednesday','Thursday') COLLATE utf8mb4_unicode_ci NOT NULL,
  `schedule_id` int DEFAULT NULL,
  PRIMARY KEY (`lab_id`),
  UNIQUE KEY `lab_number` (`lab_number`),
  KEY `schedule_id` (`schedule_id`),
  CONSTRAINT `labs_ibfk_1` FOREIGN KEY (`schedule_id`) REFERENCES `teacher_courses` (`schedule_id`) ON DELETE SET NULL
) ENGINE=InnoDB AUTO_INCREMENT=7 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `labs`
--

LOCK TABLES `labs` WRITE;
/*!40000 ALTER TABLE `labs` DISABLE KEYS */;
INSERT INTO `labs` VALUES (1,'IT-101','Sunday',1),(2,'IT-102','Monday',2),(3,'IT-103','Tuesday',3),(4,'IT-104','Wednesday',4),(5,'IT-201','Thursday',5),(6,'IT-202','Saturday',6);
/*!40000 ALTER TABLE `labs` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `spare_parts`
--

DROP TABLE IF EXISTS `spare_parts`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `spare_parts` (
  `part_id` int NOT NULL AUTO_INCREMENT,
  `name` varchar(100) COLLATE utf8mb4_unicode_ci NOT NULL,
  `quantity` int NOT NULL DEFAULT '0',
  `is_available` tinyint(1) GENERATED ALWAYS AS ((`quantity` > 0)) STORED,
  PRIMARY KEY (`part_id`),
  CONSTRAINT `chk_qty` CHECK ((`quantity` >= 0))
) ENGINE=InnoDB AUTO_INCREMENT=11 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `spare_parts`
--

LOCK TABLES `spare_parts` WRITE;
/*!40000 ALTER TABLE `spare_parts` DISABLE KEYS */;
INSERT INTO `spare_parts` (`part_id`, `name`, `quantity`) VALUES (1,'Power Supply 500W',6),(2,'RAM 16GB DDR4',8),(3,'SSD 512GB',0),(4,'USB Keyboard',12),(5,'USB Mouse',15),(6,'Motherboard B660',0),(7,'CPU Fan',4),(8,'24-inch Monitor',2),(9,'HDMI Cable',20),(10,'Cat6 Network Cable (m)',50);
/*!40000 ALTER TABLE `spare_parts` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `students`
--

DROP TABLE IF EXISTS `students`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `students` (
  `student_id` int NOT NULL,
  `full_name` varchar(120) COLLATE utf8mb4_unicode_ci NOT NULL,
  `major` varchar(100) COLLATE utf8mb4_unicode_ci NOT NULL,
  `email` varchar(120) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `phone` varchar(20) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `study_year` tinyint DEFAULT NULL,
  PRIMARY KEY (`student_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `students`
--

LOCK TABLES `students` WRITE;
/*!40000 ALTER TABLE `students` DISABLE KEYS */;
INSERT INTO `students` VALUES (2022030,'Fares Adel Al-Momani','Computer Science','f.momani@uni.edu','0791000017',4),(2022031,'Joud Yaser Al-Khawaldeh','Information Systems','j.khawaldeh@uni.edu','0791000018',4),(2022032,'Laith Monther Al-Tarawneh','Computer Science','l.tarawneh@uni.edu','0791000019',4),(2022033,'Maram Anas Al-Saadi','Software Engineering','m.saadi@uni.edu','0791000020',4),(2023001,'Ahmad Khaled Al-Omari','Computer Science','a.alomari@uni.edu','0791000001',3),(2023002,'Sara Mahmoud Al-Haddad','Computer Science','s.haddad@uni.edu','0791000002',3),(2023003,'Yousef Ibrahim Al-Najjar','Computer Science','y.najjar@uni.edu','0791000003',3),(2023004,'Reem Abdullah Al-Qasem','Computer Science','r.qasem@uni.edu','0791000004',3),(2024010,'Omar Yousef Al-Khatib','Software Engineering','o.khatib@uni.edu','0791000005',2),(2024011,'Lina Hasan Al-Masri','Software Engineering','l.masri@uni.edu','0791000006',2),(2024012,'Tareq Samer Al-Zoubi','Software Engineering','t.zoubi@uni.edu','0791000007',2),(2024013,'Dana Fadi Al-Ali','Software Engineering','d.ali@uni.edu','0791000008',2),(2024014,'Karim Nabil Al-Sharif','Computer Science','k.sharif@uni.edu','0791000009',2),(2024015,'Hiba Majed Al-Rubaie','Information Systems','h.rubaie@uni.edu','0791000010',2),(2025020,'Mohammad Ali Al-Saleh','Information Systems','m.saleh@uni.edu','0791000011',1),(2025021,'Rana Sami Al-Dabbas','Information Systems','r.dabbas@uni.edu','0791000012',1),(2025022,'Zaid Waleed Al-Hasan','Computer Science','z.hasan@uni.edu','0791000013',1),(2025023,'Nour Hashem Al-Abbadi','Computer Science','n.abbadi@uni.edu','0791000014',1),(2025024,'Bassam Raed Al-Kilani','Software Engineering','b.kilani@uni.edu','0791000015',1),(2025025,'Aya Khaled Al-Bataineh','Software Engineering','a.bataineh@uni.edu','0791000016',1);
/*!40000 ALTER TABLE `students` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `teacher_courses`
--

DROP TABLE IF EXISTS `teacher_courses`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `teacher_courses` (
  `schedule_id` int NOT NULL AUTO_INCREMENT,
  `instructor_name` varchar(120) COLLATE utf8mb4_unicode_ci NOT NULL,
  `instructor_email` varchar(120) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `instructor_phone` varchar(20) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `academic_rank` varchar(40) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `course_name` varchar(150) COLLATE utf8mb4_unicode_ci NOT NULL,
  `start_time` time NOT NULL,
  `end_time` time NOT NULL,
  PRIMARY KEY (`schedule_id`),
  CONSTRAINT `chk_time` CHECK ((`end_time` > `start_time`))
) ENGINE=InnoDB AUTO_INCREMENT=9 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `teacher_courses`
--

LOCK TABLES `teacher_courses` WRITE;
/*!40000 ALTER TABLE `teacher_courses` DISABLE KEYS */;
INSERT INTO `teacher_courses` VALUES (1,'Dr. Khaled Al-Masri','k.masri@uni.edu','0781000001','Associate Professor','Object-Oriented Programming (CS201)','09:00:00','11:00:00'),(2,'Dr. Hala Al-Najjar','h.najjar@uni.edu','0781000002','Assistant Professor','Computer Networks (CS340)','11:00:00','13:00:00'),(3,'Eng. Wesam Al-Haddad','w.haddad@uni.edu','0781000003','Lecturer','Database Systems (IS220)','10:00:00','12:00:00'),(4,'Dr. Majed Al-Fawouri','m.fawouri@uni.edu','0781000004','Professor','Data Structures (CS210)','08:00:00','10:00:00'),(5,'Dr. Razan Al-Shanaq','r.shanaq@uni.edu','0781000005','Assistant Professor','Software Engineering (SE301)','12:00:00','14:00:00'),(6,'Eng. Ammar Al-Bataineh','a.bataineh@uni.edu','0781000006','Lecturer','Operating Systems (CS330)','13:00:00','15:00:00'),(7,'Dr. Salma Al-Jabour','s.jabour@uni.edu','0781000007','Associate Professor','Systems Analysis and Design (IS310)','09:00:00','11:00:00'),(8,'Dr. Nader Al-Rifai','n.rifai@uni.edu','0781000008','Professor','Information Security (CS450)','14:00:00','16:00:00');
/*!40000 ALTER TABLE `teacher_courses` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Dumping routines for database 'university_labs'
--
/*!50003 DROP FUNCTION IF EXISTS `fn_fault_type` */;
/*!50003 SET @saved_cs_client      = @@character_set_client */ ;
/*!50003 SET @saved_cs_results     = @@character_set_results */ ;
/*!50003 SET @saved_col_connection = @@collation_connection */ ;
/*!50003 SET character_set_client  = utf8mb4 */ ;
/*!50003 SET character_set_results = utf8mb4 */ ;
/*!50003 SET collation_connection  = utf8mb4_0900_ai_ci */ ;
/*!50003 SET @saved_sql_mode       = @@sql_mode */ ;
/*!50003 SET sql_mode              = 'ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION' */ ;
DELIMITER ;;
CREATE DEFINER=`root`@`localhost` FUNCTION `fn_fault_type`(p_text TEXT) RETURNS varchar(10) CHARSET utf8mb4 COLLATE utf8mb4_unicode_ci
    DETERMINISTIC
BEGIN
    IF LOWER(p_text) REGEXP
    'blue screen|bsod|virus|malware|windows|install|update|driver|software|program|application|error message|license|password|login|freeze|crash|slow'
    THEN RETURN 'software';

    ELSEIF LOWER(p_text) REGEXP
    '\\bram\\b|psu|power|fan|screen|monitor|keyboard|mouse|disk|hdd|ssd|motherboard|cable|overheat|burn|broken|beep'
    THEN RETURN 'hardware';
    END IF;

    RETURN 'unknown';
END ;;
DELIMITER ;
/*!50003 SET sql_mode              = @saved_sql_mode */ ;
/*!50003 SET character_set_client  = @saved_cs_client */ ;
/*!50003 SET character_set_results = @saved_cs_results */ ;
/*!50003 SET collation_connection  = @saved_col_connection */ ;
/*!40103 SET TIME_ZONE=@OLD_TIME_ZONE */;

/*!40101 SET SQL_MODE=@OLD_SQL_MODE */;
/*!40014 SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS */;
/*!40014 SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS */;
/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
/*!40111 SET SQL_NOTES=@OLD_SQL_NOTES */;

-- Dump completed on 2026-12-13 16:55:08
