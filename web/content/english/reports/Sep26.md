---
title: "Monthly Progress report - September 2026"
meta_title: ""
description: ""
date: 2026-10-27T09:30:00Z
image: "/images/blogs/september.png"
categories: ["Monthly Report"]
author: "Abhiram Tilak"
draft: false
---


# Student Web Administrators Monthly Report — September 2026

## Team Members

- Abhiram Tilak (Tech Lead)
- Evan Bijoy (Web + Design Developer)
- Ojas Kataria (System Administrator)
- Rithik Reddy Palla (Web Administrator)
- Ashwin Aravind (Web Administrator - Wordpress and PHP)
- Avani Mandlik (System Administrator)

### Clubs Council Website

#### Fetch Club By Categories

Since all club pages have division in type of Club like Technical, Cultural, Affinity, Supervisory Body, Student Body.

![club](./club.png)

Thus having a divsion makes sure we are only querying only one type of club at once. Helps in navigation and speed of fetching.

#### LDAP Server Change Setup

Now that mock ldap server uses username and password, add support for it in the clubs

![ldap-server](/images/reports/Sep26/ldap-server.png)

#### Bug fix: Building docker images crashes the server! Out of Memory

![img.png](/images/reports/Sep26/docker_limit_cpu.png)

Limit the number of CPUs for docker build so that during deployment the website doesn't crash.

Also we updated ram from 6 GB to 8 GB.

#### Minor Changes

- Renew mailing secret with the help of Prakash Nayak.
- Add sh3 to list of Locations for event booking. Since SH3 was opened in Monsoon 2025, we haven't really added it to list of Venues. Now added.

![img.png](/images/reports/Sep26/sh3.png)

- BugFix: Fix datagrid black text in Edit Mode.

![black.png](/images/reports/Sep26/black.png)

- BugFix: SLO pointed out that using YYYY-MM in members table was breaking the datatable when only year is written. Fix is to apply smart adjustments and change input format from browser's standard datepicker to custom string.

- BugFix: Achievements role checking didn't have necessary guardrails to prevent errors

![achievements](/images/reports/Sep26/achievements.png)

## Infrastructure Related

### Upgrade MongoDB Version

After migration of CC site from old Centos Machine to the newest Ubuntu 24.04 in the new base machine. Now mongodb can finally be upgraded
from older version to new version.

![img.png](/images/reports/Sep26/mongo.png)

### Add SSH Tunneling support for MongoDB Compass

Newest version of mongodb support using SSH to access the production database using MongoDB Compass.

![img.png](/images/reports/Sep26/compass.png)

Thus, we can make updates to the production database from mongodb compass.

![img.png](/images/reports/Sep26/prod.png)

**Usage:** It securely helps us to connect to production database and debug issues without having to ssh into the machine and running commands inside the server.

### Mock LDAP Migration

We have been using MOCK version of LDAP so that we can test our clubs council website in personal devices. Earlier we used to use a whitelisted set of IP Addresses
![img.png](/images/reports/Sep26/ldap.png)

The problem is IT Office has changed networking infrastructure to renew new IP address every 12 hours in DHCP. Thus IP Addresses are not reliable.

Now we have switched to using username and password based authentication instead.

![img.png](/images/reports/Sep26/ldap_username.png)

## IIIT Main Site

- Update Staff Page entries

## CQST Website Updates

- Evan has updated all the plugins in wordpress including the base php and wordpress itself.
- All cryptographic salts have been secured.
- Setup new firewall with wordfence.
- Plugins setup to block automated bots.

![cqst](/images/reports/Sep26/cqst.png)


