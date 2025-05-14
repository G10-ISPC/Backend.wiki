CREATE DATABASE  IF NOT EXISTS `abm_ispc` /*!40100 DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci */ /*!80016 DEFAULT ENCRYPTION='N' */;
USE `abm_ispc`;
-- MySQL dump 10.13  Distrib 8.0.40, for Win64 (x86_64)
--
-- Host: localhost    Database: abm_ispc
-- ------------------------------------------------------
-- Server version	8.0.40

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
-- Table structure for table `auth_group`
--

DROP TABLE IF EXISTS `auth_group`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `auth_group` (
  `id` int NOT NULL AUTO_INCREMENT,
  `name` varchar(150) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `name` (`name`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `auth_group`
--

LOCK TABLES `auth_group` WRITE;
/*!40000 ALTER TABLE `auth_group` DISABLE KEYS */;
/*!40000 ALTER TABLE `auth_group` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `auth_group_permissions`
--

DROP TABLE IF EXISTS `auth_group_permissions`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `auth_group_permissions` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `group_id` int NOT NULL,
  `permission_id` int NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `auth_group_permissions_group_id_permission_id_0cd325b0_uniq` (`group_id`,`permission_id`),
  KEY `auth_group_permissio_permission_id_84c5c92e_fk_auth_perm` (`permission_id`),
  CONSTRAINT `auth_group_permissio_permission_id_84c5c92e_fk_auth_perm` FOREIGN KEY (`permission_id`) REFERENCES `auth_permission` (`id`),
  CONSTRAINT `auth_group_permissions_group_id_b120cbf9_fk_auth_group_id` FOREIGN KEY (`group_id`) REFERENCES `auth_group` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `auth_group_permissions`
--

LOCK TABLES `auth_group_permissions` WRITE;
/*!40000 ALTER TABLE `auth_group_permissions` DISABLE KEYS */;
/*!40000 ALTER TABLE `auth_group_permissions` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `auth_permission`
--

DROP TABLE IF EXISTS `auth_permission`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `auth_permission` (
  `id` int NOT NULL AUTO_INCREMENT,
  `name` varchar(255) NOT NULL,
  `content_type_id` int NOT NULL,
  `codename` varchar(100) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `auth_permission_content_type_id_codename_01ab375a_uniq` (`content_type_id`,`codename`),
  CONSTRAINT `auth_permission_content_type_id_2f476e4b_fk_django_co` FOREIGN KEY (`content_type_id`) REFERENCES `django_content_type` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=65 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `auth_permission`
--

LOCK TABLES `auth_permission` WRITE;
/*!40000 ALTER TABLE `auth_permission` DISABLE KEYS */;
INSERT INTO `auth_permission` VALUES (1,'Can add log entry',1,'add_logentry'),(2,'Can change log entry',1,'change_logentry'),(3,'Can delete log entry',1,'delete_logentry'),(4,'Can view log entry',1,'view_logentry'),(5,'Can add permission',2,'add_permission'),(6,'Can change permission',2,'change_permission'),(7,'Can delete permission',2,'delete_permission'),(8,'Can view permission',2,'view_permission'),(9,'Can add group',3,'add_group'),(10,'Can change group',3,'change_group'),(11,'Can delete group',3,'delete_group'),(12,'Can view group',3,'view_group'),(13,'Can add content type',4,'add_contenttype'),(14,'Can change content type',4,'change_contenttype'),(15,'Can delete content type',4,'delete_contenttype'),(16,'Can view content type',4,'view_contenttype'),(17,'Can add session',5,'add_session'),(18,'Can change session',5,'change_session'),(19,'Can delete session',5,'delete_session'),(20,'Can view session',5,'view_session'),(21,'Can add Token',6,'add_token'),(22,'Can change Token',6,'change_token'),(23,'Can delete Token',6,'delete_token'),(24,'Can view Token',6,'view_token'),(25,'Can add Token',7,'add_tokenproxy'),(26,'Can change Token',7,'change_tokenproxy'),(27,'Can delete Token',7,'delete_tokenproxy'),(28,'Can view Token',7,'view_tokenproxy'),(29,'Can add usuario',8,'add_customuser'),(30,'Can change usuario',8,'change_customuser'),(31,'Can delete usuario',8,'delete_customuser'),(32,'Can view usuario',8,'view_customuser'),(33,'Can add Compra',9,'add_compra'),(34,'Can change Compra',9,'change_compra'),(35,'Can delete Compra',9,'delete_compra'),(36,'Can view Compra',9,'view_compra'),(37,'Can add Direccion',10,'add_direccion'),(38,'Can change Direccion',10,'change_direccion'),(39,'Can delete Direccion',10,'delete_direccion'),(40,'Can view Direccion',10,'view_direccion'),(41,'Can add Permiso',11,'add_permiso'),(42,'Can change Permiso',11,'change_permiso'),(43,'Can delete Permiso',11,'delete_permiso'),(44,'Can view Permiso',11,'view_permiso'),(45,'Can add Producto',12,'add_producto'),(46,'Can change Producto',12,'change_producto'),(47,'Can delete Producto',12,'delete_producto'),(48,'Can view Producto',12,'view_producto'),(49,'Can add Rol',13,'add_rol'),(50,'Can change Rol',13,'change_rol'),(51,'Can delete Rol',13,'delete_rol'),(52,'Can view Rol',13,'view_rol'),(53,'Can add Rol_Permiso',14,'add_rol_permiso'),(54,'Can change Rol_Permiso',14,'change_rol_permiso'),(55,'Can delete Rol_Permiso',14,'delete_rol_permiso'),(56,'Can view Rol_Permiso',14,'view_rol_permiso'),(57,'Can add Pedido',15,'add_pedido'),(58,'Can change Pedido',15,'change_pedido'),(59,'Can delete Pedido',15,'delete_pedido'),(60,'Can view Pedido',15,'view_pedido'),(61,'Can add Detalle',16,'add_detalle'),(62,'Can change Detalle',16,'change_detalle'),(63,'Can delete Detalle',16,'delete_detalle'),(64,'Can view Detalle',16,'view_detalle');
/*!40000 ALTER TABLE `auth_permission` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `authtoken_token`
--

DROP TABLE IF EXISTS `authtoken_token`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `authtoken_token` (
  `key` varchar(40) NOT NULL,
  `created` datetime(6) NOT NULL,
  `user_id` bigint NOT NULL,
  PRIMARY KEY (`key`),
  UNIQUE KEY `user_id` (`user_id`),
  CONSTRAINT `authtoken_token_user_id_35299eff_fk_usuario_id` FOREIGN KEY (`user_id`) REFERENCES `usuario` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `authtoken_token`
--

LOCK TABLES `authtoken_token` WRITE;
/*!40000 ALTER TABLE `authtoken_token` DISABLE KEYS */;
INSERT INTO `authtoken_token` VALUES ('5ed5cad21d93723aa3121e84cdf0d4b808f45cc9','2025-05-14 19:41:57.015624',2),('7c306c7767b84b129280646e33e4f75a22892c6c','2025-05-14 19:45:36.242878',4),('e6fa0aa6f04da90e0559604f2d438f6803f479ab','2025-05-14 19:43:28.600928',3);
/*!40000 ALTER TABLE `authtoken_token` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `compra`
--

DROP TABLE IF EXISTS `compra`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `compra` (
  `id_compra` int NOT NULL AUTO_INCREMENT,
  `fecha` datetime(6) NOT NULL,
  `descripcion` longtext NOT NULL,
  `precio_total` decimal(10,2) NOT NULL,
  `user_id` bigint NOT NULL,
  `cancelable_hasta` datetime(6) DEFAULT NULL,
  `estado` varchar(50) NOT NULL,
  PRIMARY KEY (`id_compra`),
  KEY `compra_user_id_04314f70_fk_usuario_id` (`user_id`),
  CONSTRAINT `compra_user_id_04314f70_fk_usuario_id` FOREIGN KEY (`user_id`) REFERENCES `usuario` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=4 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `compra`
--

LOCK TABLES `compra` WRITE;
/*!40000 ALTER TABLE `compra` DISABLE KEYS */;
INSERT INTO `compra` VALUES (1,'2025-05-14 19:53:22.017921','2 Cheddar Bomb',11000.00,2,'2025-05-14 19:54:22.017921','cancelado'),(2,'2025-05-14 19:54:58.468862','3 Ricco Bacon',14700.00,2,'2025-05-14 19:55:58.468862','En Preparación'),(3,'2025-05-14 19:56:03.801843','4 Spicy Ricco',20000.00,2,'2025-05-14 19:57:03.800839','En Preparación');
/*!40000 ALTER TABLE `compra` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `detalle`
--

DROP TABLE IF EXISTS `detalle`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `detalle` (
  `id_detalle` int NOT NULL AUTO_INCREMENT,
  `cantidad` int NOT NULL,
  `precio_calculado` decimal(10,2) NOT NULL,
  `compra_id` int NOT NULL,
  `producto_id` int NOT NULL,
  PRIMARY KEY (`id_detalle`),
  KEY `detalle_compra_id_552bc696_fk_compra_id_compra` (`compra_id`),
  KEY `detalle_producto_id_6b1e1f62_fk_producto_id_producto` (`producto_id`),
  CONSTRAINT `detalle_compra_id_552bc696_fk_compra_id_compra` FOREIGN KEY (`compra_id`) REFERENCES `compra` (`id_compra`),
  CONSTRAINT `detalle_producto_id_6b1e1f62_fk_producto_id_producto` FOREIGN KEY (`producto_id`) REFERENCES `producto` (`id_producto`)
) ENGINE=InnoDB AUTO_INCREMENT=4 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `detalle`
--

LOCK TABLES `detalle` WRITE;
/*!40000 ALTER TABLE `detalle` DISABLE KEYS */;
INSERT INTO `detalle` VALUES (1,2,11000.00,1,2),(2,3,14700.00,2,3),(3,4,20000.00,3,4);
/*!40000 ALTER TABLE `detalle` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `direccion`
--

DROP TABLE IF EXISTS `direccion`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `direccion` (
  `id_direccion` int NOT NULL AUTO_INCREMENT,
  `calle` varchar(100) NOT NULL,
  `numero` decimal(10,2) NOT NULL,
  PRIMARY KEY (`id_direccion`)
) ENGINE=InnoDB AUTO_INCREMENT=2 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `direccion`
--

LOCK TABLES `direccion` WRITE;
/*!40000 ALTER TABLE `direccion` DISABLE KEYS */;
INSERT INTO `direccion` VALUES (1,'Velez',54.00);
/*!40000 ALTER TABLE `direccion` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `django_admin_log`
--

DROP TABLE IF EXISTS `django_admin_log`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `django_admin_log` (
  `id` int NOT NULL AUTO_INCREMENT,
  `action_time` datetime(6) NOT NULL,
  `object_id` longtext,
  `object_repr` varchar(200) NOT NULL,
  `action_flag` smallint unsigned NOT NULL,
  `change_message` longtext NOT NULL,
  `content_type_id` int DEFAULT NULL,
  `user_id` bigint NOT NULL,
  PRIMARY KEY (`id`),
  KEY `django_admin_log_content_type_id_c4bce8eb_fk_django_co` (`content_type_id`),
  KEY `django_admin_log_user_id_c564eba6_fk_usuario_id` (`user_id`),
  CONSTRAINT `django_admin_log_content_type_id_c4bce8eb_fk_django_co` FOREIGN KEY (`content_type_id`) REFERENCES `django_content_type` (`id`),
  CONSTRAINT `django_admin_log_user_id_c564eba6_fk_usuario_id` FOREIGN KEY (`user_id`) REFERENCES `usuario` (`id`),
  CONSTRAINT `django_admin_log_chk_1` CHECK ((`action_flag` >= 0))
) ENGINE=InnoDB AUTO_INCREMENT=5 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `django_admin_log`
--

LOCK TABLES `django_admin_log` WRITE;
/*!40000 ALTER TABLE `django_admin_log` DISABLE KEYS */;
INSERT INTO `django_admin_log` VALUES (1,'2025-05-14 19:47:58.078083','5','admin@gmail.com',1,'[{\"added\": {}}]',8,1),(2,'2025-05-14 19:49:03.402107','1','Velez, 54',1,'[{\"added\": {}}]',10,1),(3,'2025-05-14 19:49:15.343971','1','Administrador',1,'[{\"added\": {}}]',13,1),(4,'2025-05-14 19:49:39.772623','5','admin@gmail.com',2,'[{\"changed\": {\"fields\": [\"First name\", \"Last name\", \"Telefono\", \"Direccion\", \"Rol\", \"Staff status\"]}}]',8,1);
/*!40000 ALTER TABLE `django_admin_log` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `django_content_type`
--

DROP TABLE IF EXISTS `django_content_type`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `django_content_type` (
  `id` int NOT NULL AUTO_INCREMENT,
  `app_label` varchar(100) NOT NULL,
  `model` varchar(100) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `django_content_type_app_label_model_76bd3d3b_uniq` (`app_label`,`model`)
) ENGINE=InnoDB AUTO_INCREMENT=17 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `django_content_type`
--

LOCK TABLES `django_content_type` WRITE;
/*!40000 ALTER TABLE `django_content_type` DISABLE KEYS */;
INSERT INTO `django_content_type` VALUES (1,'admin','logentry'),(3,'auth','group'),(2,'auth','permission'),(6,'authtoken','token'),(7,'authtoken','tokenproxy'),(4,'contenttypes','contenttype'),(9,'ricco_app','compra'),(8,'ricco_app','customuser'),(16,'ricco_app','detalle'),(10,'ricco_app','direccion'),(15,'ricco_app','pedido'),(11,'ricco_app','permiso'),(12,'ricco_app','producto'),(13,'ricco_app','rol'),(14,'ricco_app','rol_permiso'),(5,'sessions','session');
/*!40000 ALTER TABLE `django_content_type` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `django_migrations`
--

DROP TABLE IF EXISTS `django_migrations`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `django_migrations` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `app` varchar(255) NOT NULL,
  `name` varchar(255) NOT NULL,
  `applied` datetime(6) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=25 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `django_migrations`
--

LOCK TABLES `django_migrations` WRITE;
/*!40000 ALTER TABLE `django_migrations` DISABLE KEYS */;
INSERT INTO `django_migrations` VALUES (1,'contenttypes','0001_initial','2025-05-14 19:17:56.376448'),(2,'contenttypes','0002_remove_content_type_name','2025-05-14 19:17:56.456223'),(3,'auth','0001_initial','2025-05-14 19:17:56.710077'),(4,'auth','0002_alter_permission_name_max_length','2025-05-14 19:17:56.776804'),(5,'auth','0003_alter_user_email_max_length','2025-05-14 19:17:56.782822'),(6,'auth','0004_alter_user_username_opts','2025-05-14 19:17:56.788843'),(7,'auth','0005_alter_user_last_login_null','2025-05-14 19:17:56.795868'),(8,'auth','0006_require_contenttypes_0002','2025-05-14 19:17:56.799882'),(9,'auth','0007_alter_validators_add_error_messages','2025-05-14 19:17:56.808910'),(10,'auth','0008_alter_user_username_max_length','2025-05-14 19:17:56.817941'),(11,'auth','0009_alter_user_last_name_max_length','2025-05-14 19:17:56.823961'),(12,'auth','0010_alter_group_name_max_length','2025-05-14 19:17:56.839012'),(13,'auth','0011_update_proxy_permissions','2025-05-14 19:17:56.846033'),(14,'auth','0012_alter_user_first_name_max_length','2025-05-14 19:17:56.852052'),(15,'ricco_app','0001_initial','2025-05-14 19:17:57.962831'),(16,'admin','0001_initial','2025-05-14 19:17:58.114848'),(17,'admin','0002_logentry_remove_auto_add','2025-05-14 19:17:58.124883'),(18,'admin','0003_logentry_add_action_flag_choices','2025-05-14 19:17:58.135918'),(19,'authtoken','0001_initial','2025-05-14 19:17:58.262845'),(20,'authtoken','0002_auto_20160226_1747','2025-05-14 19:17:58.300973'),(21,'authtoken','0003_tokenproxy','2025-05-14 19:17:58.304984'),(22,'authtoken','0004_alter_tokenproxy_options','2025-05-14 19:17:58.312008'),(23,'ricco_app','0002_compra_cancelable_hasta_compra_estado_and_more','2025-05-14 19:17:58.502143'),(24,'sessions','0001_initial','2025-05-14 19:17:58.554824');
/*!40000 ALTER TABLE `django_migrations` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `django_session`
--

DROP TABLE IF EXISTS `django_session`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `django_session` (
  `session_key` varchar(40) NOT NULL,
  `session_data` longtext NOT NULL,
  `expire_date` datetime(6) NOT NULL,
  PRIMARY KEY (`session_key`),
  KEY `django_session_expire_date_a5c62663` (`expire_date`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `django_session`
--

LOCK TABLES `django_session` WRITE;
/*!40000 ALTER TABLE `django_session` DISABLE KEYS */;
INSERT INTO `django_session` VALUES ('6v8kkdjjgxzdqvy9szug69uneu0qget1','.eJxVjMEOwiAQRP-FsyEUKF08eu83kF2WStVAUtqT8d9tkx70Npn3Zt4i4LbmsLW0hJnFVfTi8tsRxmcqB-AHlnuVsZZ1mUkeijxpk2Pl9Lqd7t9Bxpb3NbLrvVPgAKyfWGvUHSlNg3HMNtoYzZ5gYuUAu4EwGXDRJzTGEGgtPl_W5jen:1uFIaK:EPfGBh554T6asza1mD65c-m8SPdf21O1WzFr6zY1Xmg','2025-05-28 20:20:12.817571'),('lxq1etjkfr7c4kd6mrlhz9r4j8owodj0','.eJxVjMsOwiAQRf-FtSEOb1y69xvIAINUDSSlXRn_3TbpQrf3nHPfLOC61LAOmsOU2YUBO_1uEdOT2g7yA9u989TbMk-R7wo_6OC3nul1Pdy_g4qjbrVT0VlwDotNdMZslPfCQpSlaKfBOEHRSyQERcaQErAVSZssC5msPft8AdlJN8I:1uFHfv:DIe1woBgkAZq79WZUO022t3jafddj-70CWs7MZvxyiA','2025-05-28 19:21:55.653308');
/*!40000 ALTER TABLE `django_session` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `pedido`
--

DROP TABLE IF EXISTS `pedido`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `pedido` (
  `id_pedido` int NOT NULL AUTO_INCREMENT,
  `fecha_pedido` datetime(6) NOT NULL,
  `estado` varchar(50) NOT NULL,
  `user_id` bigint DEFAULT NULL,
  `cancelable_hasta` datetime(6) DEFAULT NULL,
  PRIMARY KEY (`id_pedido`),
  KEY `pedido_user_id_84bd65e8_fk_usuario_id` (`user_id`),
  CONSTRAINT `pedido_user_id_84bd65e8_fk_usuario_id` FOREIGN KEY (`user_id`) REFERENCES `usuario` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `pedido`
--

LOCK TABLES `pedido` WRITE;
/*!40000 ALTER TABLE `pedido` DISABLE KEYS */;
/*!40000 ALTER TABLE `pedido` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `permiso`
--

DROP TABLE IF EXISTS `permiso`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `permiso` (
  `id_permiso` int NOT NULL AUTO_INCREMENT,
  `nombre_permiso` varchar(100) NOT NULL,
  `descripcion` varchar(1000) NOT NULL,
  PRIMARY KEY (`id_permiso`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `permiso`
--

LOCK TABLES `permiso` WRITE;
/*!40000 ALTER TABLE `permiso` DISABLE KEYS */;
/*!40000 ALTER TABLE `permiso` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `producto`
--

DROP TABLE IF EXISTS `producto`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `producto` (
  `id_producto` int NOT NULL AUTO_INCREMENT,
  `nombre_producto` varchar(100) NOT NULL,
  `descripcion` longtext NOT NULL,
  `precio` decimal(10,2) NOT NULL,
  `visible` tinyint(1) NOT NULL,
  `main_imagen` varchar(100) DEFAULT NULL,
  PRIMARY KEY (`id_producto`)
) ENGINE=InnoDB AUTO_INCREMENT=9 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `producto`
--

LOCK TABLES `producto` WRITE;
/*!40000 ALTER TABLE `producto` DISABLE KEYS */;
INSERT INTO `producto` VALUES (1,'Ricco Classic','Nuestra clásica hamburguesa con carne 100% vacuna, cheddar, lechuga, tomate y salsa Ricco.',4500.00,1,'products/bur1.jpg'),(2,'Cheddar Bomb','Doble carne, doble cheddar y lluvia de cheddar fundido, todo en pan artesanal.',5500.00,1,'products/bur2.jpg'),(3,'Ricco Bacon','Jugosa hamburguesa con cheddar, panceta crocante y salsa barbacoa casera.',4900.00,1,'products/bur3_hdXQWll.jpg'),(4,'Spicy Ricco','Hamburguesa picante con jalapeños, cheddar, lechuga y mayonesa Ricco hot.',5000.00,1,'products/bur4_cjPovZb.jpg'),(5,'Ricco Veggie','Burger de garbanzos y vegetales, con queso tybo, lechuga, tomate y aderezo Ricco vegano.',5500.00,1,'products/bur5.jpg'),(6,'Blue Ricco','Carne premium con queso azul, cebolla caramelizada y rúcula fresca.',6500.00,1,'products/bur6.jpg'),(7,'BBQ Lovers','Hamburguesa con doble panceta, cheddar, cebolla crispy y abundante barbacoa.',5300.00,1,'products/bur7.jpg'),(8,'Ricco Doble Smash','Dos medallones smash, cheddar, pepinillos y mostaza americana en pan brioche.',5400.00,1,'products/bur8.jpg');
/*!40000 ALTER TABLE `producto` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `rol`
--

DROP TABLE IF EXISTS `rol`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `rol` (
  `id_rol` int NOT NULL AUTO_INCREMENT,
  `nombre_rol` varchar(50) NOT NULL,
  PRIMARY KEY (`id_rol`)
) ENGINE=InnoDB AUTO_INCREMENT=2 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `rol`
--

LOCK TABLES `rol` WRITE;
/*!40000 ALTER TABLE `rol` DISABLE KEYS */;
INSERT INTO `rol` VALUES (1,'Administrador');
/*!40000 ALTER TABLE `rol` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `rol_permiso`
--

DROP TABLE IF EXISTS `rol_permiso`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `rol_permiso` (
  `id_rol_permiso` int NOT NULL AUTO_INCREMENT,
  `permiso_id` int NOT NULL,
  `rol_id` int NOT NULL,
  PRIMARY KEY (`id_rol_permiso`),
  KEY `rol_permiso_permiso_id_45298b7d_fk_permiso_id_permiso` (`permiso_id`),
  KEY `rol_permiso_rol_id_b275ea9d_fk_rol_id_rol` (`rol_id`),
  CONSTRAINT `rol_permiso_permiso_id_45298b7d_fk_permiso_id_permiso` FOREIGN KEY (`permiso_id`) REFERENCES `permiso` (`id_permiso`),
  CONSTRAINT `rol_permiso_rol_id_b275ea9d_fk_rol_id_rol` FOREIGN KEY (`rol_id`) REFERENCES `rol` (`id_rol`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `rol_permiso`
--

LOCK TABLES `rol_permiso` WRITE;
/*!40000 ALTER TABLE `rol_permiso` DISABLE KEYS */;
/*!40000 ALTER TABLE `rol_permiso` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `usuario`
--

DROP TABLE IF EXISTS `usuario`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `usuario` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `password` varchar(128) NOT NULL,
  `last_login` datetime(6) DEFAULT NULL,
  `is_superuser` tinyint(1) NOT NULL,
  `first_name` varchar(150) NOT NULL,
  `last_name` varchar(150) NOT NULL,
  `is_staff` tinyint(1) NOT NULL,
  `is_active` tinyint(1) NOT NULL,
  `date_joined` datetime(6) NOT NULL,
  `username` varchar(150) DEFAULT NULL,
  `email` varchar(150) NOT NULL,
  `telefono` varchar(50) DEFAULT NULL,
  `direccion_id` int DEFAULT NULL,
  `rol_id` int DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `email` (`email`),
  UNIQUE KEY `username` (`username`),
  KEY `usuario_direccion_id_4d2cc5e4_fk_direccion_id_direccion` (`direccion_id`),
  KEY `usuario_rol_id_ac58b608_fk_rol_id_rol` (`rol_id`),
  CONSTRAINT `usuario_direccion_id_4d2cc5e4_fk_direccion_id_direccion` FOREIGN KEY (`direccion_id`) REFERENCES `direccion` (`id_direccion`),
  CONSTRAINT `usuario_rol_id_ac58b608_fk_rol_id_rol` FOREIGN KEY (`rol_id`) REFERENCES `rol` (`id_rol`)
) ENGINE=InnoDB AUTO_INCREMENT=6 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `usuario`
--

LOCK TABLES `usuario` WRITE;
/*!40000 ALTER TABLE `usuario` DISABLE KEYS */;
INSERT INTO `usuario` VALUES (1,'pbkdf2_sha256$600000$2hkGQPkWSUqqKTHZDIUjbW$Xk8kK6sxJsBqoDmIx5XgDZRx5FK0PXT7pg6mkBezznU=','2025-05-14 19:37:34.016858',1,'','',1,1,'2025-05-14 19:20:26.386023',NULL,'lali@gmail.com',NULL,NULL,NULL),(2,'pbkdf2_sha256$600000$5yN8xmpu8M8lSidP5EvHcN$4lNAFw4EiDJ3gyzjgnxzcSiZa7ldINWQnduA1pARVoo=','2025-05-14 19:51:49.307851',0,'Santi','Cruz',0,1,'2025-05-14 19:41:56.670961',NULL,'santi@gmail.com','1234567890',NULL,NULL),(3,'pbkdf2_sha256$600000$BLFGz0VSjsrkW41MdSjD1a$6kFdCnJUaiLM3EujoN+ddQzEmdu4ME/JkwmqkXYtoyQ=',NULL,0,'Lali','Cruz',0,1,'2025-05-14 19:43:28.253760',NULL,'lali@lali.com','1234567890',NULL,NULL),(4,'pbkdf2_sha256$600000$S1JIJ2ER3A7sEjFy0aw7vW$tPvTamZa4rgS/rhCshpsaPZH4R2t9iM9bZImpFaKOhU=',NULL,0,'Carli','Are',0,1,'2025-05-14 19:45:35.923817',NULL,'carli@carli.com','1234567890',NULL,NULL),(5,'pbkdf2_sha256$600000$3P3Yu7bz5BsbHXsxnAcIVU$iFus+sycpcBv3aHXo6p+CCBpRvu2nAoKsJqRvi2Y+uk=','2025-05-14 20:20:12.812555',0,'Laura','Guevara',1,1,'2025-05-14 19:47:57.000000',NULL,'admin@gmail.com','1234567890',1,1);
/*!40000 ALTER TABLE `usuario` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `usuario_groups`
--

DROP TABLE IF EXISTS `usuario_groups`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `usuario_groups` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `customuser_id` bigint NOT NULL,
  `group_id` int NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `usuario_groups_customuser_id_group_id_18e8ca87_uniq` (`customuser_id`,`group_id`),
  KEY `usuario_groups_group_id_c67c8651_fk_auth_group_id` (`group_id`),
  CONSTRAINT `usuario_groups_customuser_id_dae56c50_fk_usuario_id` FOREIGN KEY (`customuser_id`) REFERENCES `usuario` (`id`),
  CONSTRAINT `usuario_groups_group_id_c67c8651_fk_auth_group_id` FOREIGN KEY (`group_id`) REFERENCES `auth_group` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `usuario_groups`
--

LOCK TABLES `usuario_groups` WRITE;
/*!40000 ALTER TABLE `usuario_groups` DISABLE KEYS */;
/*!40000 ALTER TABLE `usuario_groups` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `usuario_user_permissions`
--

DROP TABLE IF EXISTS `usuario_user_permissions`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `usuario_user_permissions` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `customuser_id` bigint NOT NULL,
  `permission_id` int NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `usuario_user_permissions_customuser_id_permission_956f0d16_uniq` (`customuser_id`,`permission_id`),
  KEY `usuario_user_permiss_permission_id_a8893ce7_fk_auth_perm` (`permission_id`),
  CONSTRAINT `usuario_user_permiss_permission_id_a8893ce7_fk_auth_perm` FOREIGN KEY (`permission_id`) REFERENCES `auth_permission` (`id`),
  CONSTRAINT `usuario_user_permissions_customuser_id_f3811ba0_fk_usuario_id` FOREIGN KEY (`customuser_id`) REFERENCES `usuario` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `usuario_user_permissions`
--

LOCK TABLES `usuario_user_permissions` WRITE;
/*!40000 ALTER TABLE `usuario_user_permissions` DISABLE KEYS */;
/*!40000 ALTER TABLE `usuario_user_permissions` ENABLE KEYS */;
UNLOCK TABLES;
/*!40103 SET TIME_ZONE=@OLD_TIME_ZONE */;

/*!40101 SET SQL_MODE=@OLD_SQL_MODE */;
/*!40014 SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS */;
/*!40014 SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS */;
/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
/*!40111 SET SQL_NOTES=@OLD_SQL_NOTES */;

-- Dump completed on 2025-05-14 19:22:24
