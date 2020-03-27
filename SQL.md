### ER
Has only been tested on MariaDB and uses the below structure, queries can be found below the ER-diagram.

![](https://i.imgur.com/mk6XVRb.png)

### Queries
CREATE TABLE `files` (<br>
	`FileId` INT(32) NOT NULL AUTO_INCREMENT,<br>
	`UserName` VARCHAR(100) NULL DEFAULT '0',<br>
	`NodeId` VARCHAR(100) NULL DEFAULT '0',<br>
	`LastModified` VARCHAR(100) NULL DEFAULT '0',<br>
	`Path` VARCHAR(100) NULL DEFAULT '0',<br>
	`Size` BIGINT(64) NULL DEFAULT '0',<br>
	`Filename` VARCHAR(100) NULL DEFAULT '0',<br>
	`NodeProgress` INT(11) NULL DEFAULT '0',<br>
	PRIMARY KEY (`FileId`),<br>
	UNIQUE INDEX `UniqueConstraints` (`UserName`, `NodeId`, `Path`, `Filename`)<br>
)<br>
COLLATE='latin1_swedish_ci'<br>
ENGINE=InnoDB<br>
AUTO_INCREMENT=0<br>
;<br>

CREATE TABLE `users` (<br>
	`UserId` INT(32) NOT NULL AUTO_INCREMENT,<br>
	`UserName` VARCHAR(100) NULL DEFAULT '0',<br>
	`Password` VARCHAR(100) NULL DEFAULT '0',<br>
	PRIMARY KEY (`UserId`),<br>
	UNIQUE INDEX `UniqueUser` (`UserName`)<br>
)<br>
COLLATE='latin1_swedish_ci'<br>
ENGINE=InnoDB<br>
AUTO_INCREMENT=0<br>
;<br>
