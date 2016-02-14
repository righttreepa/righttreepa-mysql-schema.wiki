-- phpMyAdmin SQL Dump
-- version 4.5.2
-- http://www.phpmyadmin.net
--
-- Host: localhost
-- Generation Time: Feb 14, 2016 at 02:47 AM
-- Server version: 10.1.9-MariaDB
-- PHP Version: 7.0.0

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET time_zone = "+00:00";


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;

--
-- Database: `RightTreeApp`
--
CREATE DATABASE IF NOT EXISTS `RightTreeApp` DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;
USE `RightTreeApp`;

-- --------------------------------------------------------

--
-- Table structure for table `Admin`
--

CREATE TABLE `Admin` (
  `AdminID` int(11) NOT NULL,
  `AdminUserName` varchar(45) DEFAULT NULL,
  `AdminPassword` varchar(45) DEFAULT NULL,
  `AdminDisplayName` varchar(100) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Table structure for table `Tree`
--

CREATE TABLE `Tree` (
  `TreeID` int(11) NOT NULL,
  `AdminID` int(11) DEFAULT NULL,
  `TreeTitle` varchar(45) DEFAULT NULL,
  `TreeDescription` varchar(1000) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Table structure for table `TreeImage`
--

CREATE TABLE `TreeImage` (
  `TreeImageID` int(11) NOT NULL,
  `TreeID` int(11) DEFAULT NULL,
  `TreeImageURL` varchar(225) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Table structure for table `TreeSubCat`
--

CREATE TABLE `TreeSubCat` (
  `TreeSubCatID` int(11) NOT NULL,
  `TreeID` int(11) DEFAULT NULL,
  `TreeID_SubCat` int(11) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Table structure for table `User`
--

CREATE TABLE `User` (
  `UserID` int(11) NOT NULL,
  `GoogleID` varchar(45) DEFAULT NULL,
  `DeviceID` varchar(45) DEFAULT NULL,
  `DisplayName` varchar(100) DEFAULT NULL,
  `UserImageURL` varchar(255) DEFAULT NULL,
  `UserCoverPhotoURL` varchar(255) DEFAULT NULL,
  `AppGCMToken` varchar(255) DEFAULT NULL,
  `UserEmail` varchar(255) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Table structure for table `UserTree`
--

CREATE TABLE `UserTree` (
  `UserTreeID` int(11) NOT NULL,
  `UserID` int(11) DEFAULT NULL,
  `TreeSubCatID` int(11) DEFAULT NULL,
  `UserTreeImageID` int(11) DEFAULT NULL,
  `AdminID` int(11) DEFAULT NULL,
  `Approved` char(0) DEFAULT NULL,
  `UserTreeTitle` varchar(45) DEFAULT NULL,
  `UserTreeDescription` varchar(255) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Table structure for table `UserTreeImage`
--

CREATE TABLE `UserTreeImage` (
  `UserTreeImageID` int(11) NOT NULL,
  `UserTreeID` int(11) DEFAULT NULL,
  `UserTreeImageURL` varchar(255) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Table structure for table `UserTreeLocation`
--

CREATE TABLE `UserTreeLocation` (
  `UserTreeLocationID` int(11) NOT NULL,
  `UserTreeID` int(11) DEFAULT NULL,
  `Lat` decimal(9,7) DEFAULT NULL,
  `Lng` decimal(10,7) DEFAULT NULL,
  `FormattedAddress` varchar(255) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Indexes for dumped tables
--

--
-- Indexes for table `Admin`
--
ALTER TABLE `Admin`
  ADD PRIMARY KEY (`AdminID`);

--
-- Indexes for table `Tree`
--
ALTER TABLE `Tree`
  ADD PRIMARY KEY (`TreeID`),
  ADD KEY `fk_Tree_Admin_AdminID_idx` (`AdminID`);

--
-- Indexes for table `TreeImage`
--
ALTER TABLE `TreeImage`
  ADD PRIMARY KEY (`TreeImageID`),
  ADD KEY `fk_TreeImage_Tree_TreeImageID_idx` (`TreeID`);

--
-- Indexes for table `TreeSubCat`
--
ALTER TABLE `TreeSubCat`
  ADD PRIMARY KEY (`TreeSubCatID`),
  ADD KEY `fk_TreeSubCat_Tree_TreeID_idx` (`TreeID`);

--
-- Indexes for table `User`
--
ALTER TABLE `User`
  ADD PRIMARY KEY (`UserID`);

--
-- Indexes for table `UserTree`
--
ALTER TABLE `UserTree`
  ADD PRIMARY KEY (`UserTreeID`),
  ADD KEY `fk_UserTree_User_UserID_idx` (`UserID`),
  ADD KEY `fk_UserTree_Admin_AdminID_idx` (`AdminID`),
  ADD KEY `fk_UserTree_TreeSubCat_idx` (`TreeSubCatID`);

--
-- Indexes for table `UserTreeImage`
--
ALTER TABLE `UserTreeImage`
  ADD PRIMARY KEY (`UserTreeImageID`),
  ADD KEY `fk_UserTreeImage_UserTree_UserTreeID_idx` (`UserTreeID`);

--
-- Indexes for table `UserTreeLocation`
--
ALTER TABLE `UserTreeLocation`
  ADD PRIMARY KEY (`UserTreeLocationID`),
  ADD KEY `fk_UserTreeLocation_UserTree_UserTreeID_idx` (`UserTreeID`);

--
-- AUTO_INCREMENT for dumped tables
--

--
-- AUTO_INCREMENT for table `Admin`
--
ALTER TABLE `Admin`
  MODIFY `AdminID` int(11) NOT NULL AUTO_INCREMENT;
--
-- AUTO_INCREMENT for table `Tree`
--
ALTER TABLE `Tree`
  MODIFY `TreeID` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=2;
--
-- AUTO_INCREMENT for table `TreeImage`
--
ALTER TABLE `TreeImage`
  MODIFY `TreeImageID` int(11) NOT NULL AUTO_INCREMENT;
--
-- AUTO_INCREMENT for table `TreeSubCat`
--
ALTER TABLE `TreeSubCat`
  MODIFY `TreeSubCatID` int(11) NOT NULL AUTO_INCREMENT;
--
-- AUTO_INCREMENT for table `User`
--
ALTER TABLE `User`
  MODIFY `UserID` int(11) NOT NULL AUTO_INCREMENT;
--
-- AUTO_INCREMENT for table `UserTree`
--
ALTER TABLE `UserTree`
  MODIFY `UserTreeID` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=2;
--
-- AUTO_INCREMENT for table `UserTreeImage`
--
ALTER TABLE `UserTreeImage`
  MODIFY `UserTreeImageID` int(11) NOT NULL AUTO_INCREMENT;
--
-- AUTO_INCREMENT for table `UserTreeLocation`
--
ALTER TABLE `UserTreeLocation`
  MODIFY `UserTreeLocationID` int(11) NOT NULL AUTO_INCREMENT;
--
-- Constraints for dumped tables
--

--
-- Constraints for table `Tree`
--
ALTER TABLE `Tree`
  ADD CONSTRAINT `fk_Tree_Admin_AdminID` FOREIGN KEY (`AdminID`) REFERENCES `Admin` (`AdminID`) ON DELETE NO ACTION ON UPDATE NO ACTION;

--
-- Constraints for table `TreeImage`
--
ALTER TABLE `TreeImage`
  ADD CONSTRAINT `fk_TreeImage_Tree_TreeID` FOREIGN KEY (`TreeID`) REFERENCES `Tree` (`TreeID`) ON DELETE NO ACTION ON UPDATE NO ACTION;

--
-- Constraints for table `TreeSubCat`
--
ALTER TABLE `TreeSubCat`
  ADD CONSTRAINT `fk_TreeSubCat_Tree_TreeID` FOREIGN KEY (`TreeID`) REFERENCES `Tree` (`TreeID`) ON DELETE NO ACTION ON UPDATE NO ACTION;

--
-- Constraints for table `UserTree`
--
ALTER TABLE `UserTree`
  ADD CONSTRAINT `fk_UserTree_Admin_AdminID` FOREIGN KEY (`AdminID`) REFERENCES `Admin` (`AdminID`) ON DELETE NO ACTION ON UPDATE NO ACTION,
  ADD CONSTRAINT `fk_UserTree_TreeSubCat` FOREIGN KEY (`TreeSubCatID`) REFERENCES `TreeSubCat` (`TreeSubCatID`) ON DELETE NO ACTION ON UPDATE NO ACTION,
  ADD CONSTRAINT `fk_UserTree_User_UserID` FOREIGN KEY (`UserID`) REFERENCES `User` (`UserID`) ON DELETE NO ACTION ON UPDATE NO ACTION;

--
-- Constraints for table `UserTreeImage`
--
ALTER TABLE `UserTreeImage`
  ADD CONSTRAINT `fk_UserTreeImage_UserTree_UserTreeID` FOREIGN KEY (`UserTreeID`) REFERENCES `UserTree` (`UserTreeID`) ON DELETE NO ACTION ON UPDATE NO ACTION;

--
-- Constraints for table `UserTreeLocation`
--
ALTER TABLE `UserTreeLocation`
  ADD CONSTRAINT `fk_UserTreeLocation_UserTree_UserTreeID` FOREIGN KEY (`UserTreeID`) REFERENCES `UserTree` (`UserTreeID`) ON DELETE NO ACTION ON UPDATE NO ACTION;

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
