### Describe
初始化数据库脚本，在开发当中根据业务需求和处理逻辑对数据库结构修改和调整，并补充好字段comment。

### Content
```
CREATE DATABASE `DB_SUPEQ_CENTO` DEFAULT CHARACTER SET utf8;

USE `DB_SUPEQ_CENTO`;

/*Table structure for table `b_area` */

CREATE TABLE `b_area` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `area_id` char(32) DEFAULT NULL,
  `a_group_id` char(32) DEFAULT NULL,
  `name` varchar(100) DEFAULT NULL,
  `area_type` tinyint(4) DEFAULT NULL COMMENT '1.POI;2.REGION',
  PRIMARY KEY (`id`),
  UNIQUE KEY `Idx_T_AREA` (`area_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `b_area_group` */

CREATE TABLE `b_area_group` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `a_group_id` varchar(32) DEFAULT NULL,
  `name` varchar(100) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `b_asset` */

CREATE TABLE `b_asset` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `asset_id` char(32) NOT NULL,
  `org_id` char(32) DEFAULT NULL,
  `group_id` char(32) DEFAULT NULL,
  `vin` varchar(30) DEFAULT NULL,
  `agent_id` char(32) DEFAULT NULL,
  `name` varchar(100) DEFAULT NULL,
  `lpn` varchar(20) DEFAULT NULL COMMENT '车牌',
  `icon` int(11) DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `Idx_b_asset_asset_id` (`asset_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `b_asset_setting` */

CREATE TABLE `b_asset_setting` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `asset_id` char(32) DEFAULT NULL,
  `max_temp` float(11,1) DEFAULT NULL,
  `min_temp` float(11,1) DEFAULT NULL,
  `speed_limit` float(16,5) DEFAULT NULL,
  `push` tinyint(4) DEFAULT '1' COMMENT '是否对手机推送push',
  `email` tinyint(4) DEFAULT NULL COMMENT '是否发送告警邮件',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `b_asset_switch` */

CREATE TABLE `b_asset_switch` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `asset_id` char(32) DEFAULT NULL,
  `power_full` tinyint(4) DEFAULT '1',
  `power_low` tinyint(4) DEFAULT '1',
  `move` tinyint(4) DEFAULT '1',
  `stop` tinyint(4) DEFAULT '1',
  `shake` tinyint(4) DEFAULT '1',
  `sos` tinyint(4) DEFAULT '1',
  `region` tinyint(4) DEFAULT '1',
  `poi` tinyint(4) DEFAULT '1',
  `overspeed` tinyint(4) DEFAULT '1',
  `heartbeat_lost` tinyint(4) DEFAULT '1',
  `temperature` tinyint(4) DEFAULT '1',
  `acc_disconnect` tinyint(4) DEFAULT '1',
  `maintain` tinyint(4) DEFAULT '1',
  `offline` tinyint(4) DEFAULT '1',
  `drawn` tinyint(4) DEFAULT '1',
  `emergency` tinyint(4) DEFAULT '1',
  `wait4emergency` tinyint(4) DEFAULT '1',
  `voltage_low` tinyint(4) DEFAULT '1',
  `long_stop` tinyint(4) DEFAULT '1',
  `light_pull_out` tinyint(4) DEFAULT '1',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `b_device` */

CREATE TABLE `b_device` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `dev_id` char(32) NOT NULL,
  `asset_id` char(32) DEFAULT NULL,
  `agent_id` char(32) DEFAULT NULL,
  `org_id` char(32) DEFAULT NULL,
  `is_master` tinyint(4) DEFAULT NULL,
  `name` varchar(100) DEFAULT NULL,
  `sn` varchar(10) DEFAULT NULL,
  `iccid` varchar(20) DEFAULT NULL,
  `activation_code` varchar(50) DEFAULT NULL,
  `model` varchar(20) DEFAULT NULL,
  `add_time` bigint(20) DEFAULT NULL,
  `begin_time` bigint(20) DEFAULT NULL,
  `end_time` bigint(20) DEFAULT NULL,
  `update_time` bigint(20) DEFAULT NULL,
  `stop_time` bigint(20) DEFAULT NULL,
  `offline_time` bigint(20) DEFAULT NULL,
  `position_time` bigint(20) DEFAULT NULL,
  `status` tinyint(4) DEFAULT NULL,
  `charging_status` tinyint(4) DEFAULT NULL,
  `acc_status` tinyint(4) DEFAULT NULL,
  `light_status` tinyint(4) DEFAULT NULL,
  `moving_status` tinyint(4) DEFAULT NULL,
  `login_status` tinyint(4) DEFAULT NULL,
  `service_status` tinyint(4) DEFAULT NULL,
  `product_version` varchar(40) DEFAULT NULL,
  `script_version` varchar(40) DEFAULT NULL,
  `firmware_version` varchar(40) DEFAULT NULL,
  `temp` float(11,1) DEFAULT NULL,
  `pbat` int(11) DEFAULT NULL,
  `voltage` int(11) DEFAULT NULL,
  `gps` int(11) DEFAULT NULL,
  `gsm` int(11) DEFAULT NULL,
  `latitude` int(11) DEFAULT NULL,
  `longitude` int(11) DEFAULT NULL,
  `altitude` int(11) DEFAULT NULL,
  `address` varchar(255) DEFAULT NULL,
  `speed` float(16,5) DEFAULT NULL,
  `course` int(11) DEFAULT NULL,
  `pacc` int(11) DEFAULT NULL,
  `emergency_reason` tinyint(4) DEFAULT NULL,
  `wakeup_reason` tinyint(4) DEFAULT NULL,
  `imsi` varchar(10) DEFAULT NULL,
  `hbi` varchar(10) DEFAULT NULL,
  `mdest` int(11) DEFAULT NULL,
  `wakeup` int(11) DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `idx_b_device` (`dev_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `b_device_switch` */

CREATE TABLE `b_device_switch` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `dev_id` char(32) DEFAULT NULL,
  `reboot` tinyint(4) DEFAULT '0',
  `trace` tinyint(4) DEFAULT '0',
  `light` tinyint(4) DEFAULT '0',
  `wake_up` tinyint(4) DEFAULT '0',
  `wifi_loc` tinyint(4) DEFAULT '0',
  `base_station_loc` tinyint(4) DEFAULT '0',
  `hight_resolution` tinyint(4) DEFAULT '1',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `b_group` */

CREATE TABLE `b_group` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `group_id` char(32) NOT NULL,
  `name` varchar(100) NOT NULL,
  `parent_group_id` char(32) NOT NULL DEFAULT '0',
  `root_group_id` char(32) NOT NULL,
  `level` int(11) NOT NULL,
  `asset_qty` int(11) NOT NULL DEFAULT '0',
  `user_id` char(32) NOT NULL,
  `org_id` char(32) DEFAULT NULL,
  `agent_id` char(32) DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `idx_b_group_gid` (`group_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `b_organization` */

CREATE TABLE `b_organization` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `org_id` char(32) NOT NULL,
  `agent_id` char(32) DEFAULT NULL,
  `name` varchar(100) DEFAULT NULL,
  `mobile` varchar(50) DEFAULT NULL,
  `legal_person` varchar(100) DEFAULT NULL,
  `address` varchar(255) DEFAULT NULL,
  `email` varchar(100) DEFAULT NULL,
  `create_time` bigint(20) DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `Idx_b_organization` (`org_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `b_organization_setting` */

CREATE TABLE `b_organization_setting` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `org_id` char(32) DEFAULT NULL,
  `max_temp` float(11,1) DEFAULT NULL,
  `min_temp` float(11,1) DEFAULT NULL,
  `speed_limit` float(16,5) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `b_team` */

CREATE TABLE `b_team` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `team_id` char(32) NOT NULL,
  `org_id` char(32) NOT NULL,
  `name` varchar(100) NOT NULL,
  `user_id` char(32) DEFAULT NULL,
  `agent_id` char(32) DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `Idx_b_team_team_id` (`team_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `b_user` */

CREATE TABLE `b_user` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `user_id` char(32) NOT NULL,
  `org_id` char(32) DEFAULT NULL,
  `password` varchar(50) DEFAULT NULL,
  `first_name` varchar(100) DEFAULT NULL,
  `last_name` varchar(100) DEFAULT NULL,
  `birthday` varchar(20) DEFAULT NULL,
  `email` varchar(100) DEFAULT NULL,
  `mobile` varchar(50) DEFAULT NULL,
  `title` varchar(20) DEFAULT NULL,
  `address` varchar(255) DEFAULT NULL,
  `city` varchar(100) DEFAULT NULL,
  `province` int(11) DEFAULT NULL,
  `country` int(11) DEFAULT NULL,
  `avatar` varbinary(255) DEFAULT NULL,
  `register_time` bigint(20) DEFAULT NULL,
  `activate_time` bigint(20) DEFAULT NULL,
  `source` tinyint(4) DEFAULT NULL,
  `login` tinyint(4) DEFAULT NULL,
  `status` tinyint(4) DEFAULT NULL,
  `user_type` tinyint(4) DEFAULT '1' COMMENT '1.企业客户;2.个人客户',
  `role` tinyint(4) DEFAULT '1' COMMENT '1.owner;2.member',
  `agent_id` char(32) DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `idx_t_user_uid` (`user_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `b_user_contact` */

CREATE TABLE `b_user_contact` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `user_id` char(32) DEFAULT NULL,
  `contact_type` tinyint(4) DEFAULT NULL COMMENT '1.手机; 2.邮箱',
  `detail` varchar(200) DEFAULT NULL COMMENT '联系详情',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `b_user_login_log` */

CREATE TABLE `b_user_login_log` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
  `user_id` char(32) DEFAULT NULL,
  `timestamp` bigint(20) DEFAULT NULL,
  `client` text,
  `agent_id` char(32) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `b_user_setting` */

CREATE TABLE `b_user_setting` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `user_id` char(32) NOT NULL,
  `unit` tinyint(4) DEFAULT '0',
  `timezone_city` varchar(100) DEFAULT 'Canada/Eastern',
  `date_format` tinyint(4) DEFAULT '1',
  `time_format` tinyint(4) DEFAULT '0',
  `slow_speed` float(16,5) DEFAULT '30.00000',
  `slow_speed_us` float(16,5) DEFAULT '20.00000',
  `speed_violation` float(16,5) DEFAULT '20.00000',
  `speed_violation_us` float(16,5) DEFAULT '10.00000',
  `show_maintenance` tinyint(4) DEFAULT '0',
  `show_worktime` tinyint(4) DEFAULT '0',
  `show_power_on` tinyint(4) DEFAULT '0',
  `show_idle_time` tinyint(4) DEFAULT '0',
  `show_speed_violation` tinyint(4) DEFAULT '0',
  `lock_edit_pro` tinyint(4) DEFAULT '0',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `d_country` */

CREATE TABLE `d_country` (
  `country_id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(255) DEFAULT NULL,
  `iso3` varchar(50) DEFAULT NULL,
  `iso` varchar(50) DEFAULT NULL,
  PRIMARY KEY (`country_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `d_opertion` */

CREATE TABLE `d_opertion` (
  `operation_id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `operation_type` tinyint(4) DEFAULT NULL,
  `name` varchar(100) DEFAULT NULL,
  PRIMARY KEY (`operation_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `d_province` */

CREATE TABLE `d_province` (
  `province_id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(255) DEFAULT NULL,
  `country_id` int(11) DEFAULT NULL,
  `sub_division_iso` varchar(50) DEFAULT NULL,
  `combined_iso_code` varchar(50) DEFAULT NULL,
  PRIMARY KEY (`province_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `d_time_zone` */

CREATE TABLE `d_time_zone` (
  `zone_id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `zone_city` varchar(100) DEFAULT NULL,
  `utc_offset` varchar(50) DEFAULT NULL,
  PRIMARY KEY (`zone_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `r_area_asset` */

CREATE TABLE `r_area_asset` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `area_id` char(32) DEFAULT NULL,
  `asset_id` char(32) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `r_asset_user` */

CREATE TABLE `r_asset_user` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `asset_id` char(32) NOT NULL,
  `user_id` char(32) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `r_team_asset` */

CREATE TABLE `r_team_asset` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `asset_id` varchar(32) DEFAULT NULL,
  `team_id` varchar(32) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `r_team_group` */

CREATE TABLE `r_team_group` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `group_id` char(32) NOT NULL,
  `team_id` char(32) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `r_team_group_opertion` */

CREATE TABLE `r_team_group_opertion` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `operation_id` int(11) DEFAULT NULL,
  `team_id` char(32) DEFAULT NULL,
  `group_id` char(32) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `r_team_operation` */

CREATE TABLE `r_team_operation` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `operation_id` int(11) DEFAULT NULL,
  `team_id` char(32) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `r_team_user` */

CREATE TABLE `r_team_user` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `user_id` char(32) NOT NULL,
  `team_id` int(11) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `r_user_asset_opertion` */

CREATE TABLE `r_user_asset_opertion` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `operation_id` int(11) DEFAULT NULL,
  `asset_id` char(32) DEFAULT NULL,
  `user_id` char(32) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `r_user_opertion` */

CREATE TABLE `r_user_opertion` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `operation_id` int(11) DEFAULT NULL,
  `user_id` char(32) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `r_user_sub` */

CREATE TABLE `r_user_sub` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `owner_id` char(32) NOT NULL,
  `user_id` char(32) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `t_organization_setting` */

CREATE TABLE `t_organization_setting` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `org_id` char(32) NOT NULL,
  `asset_show_type` tinyint(4) DEFAULT '1',
  `speed_limit` float(16,5) DEFAULT NULL,
  `long_stop_min` int(11) DEFAULT '24',
  `long_stop_max` int(11) DEFAULT '72',
  PRIMARY KEY (`id`),
  UNIQUE KEY `Idx_t_organization_setting_org_id` (`org_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

### Structure picture
![struct](https://s3.amazonaws.com/location-Archive/supeq.png)
