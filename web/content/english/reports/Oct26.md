---
title: "Monthly Progress report - October 2026"
meta_title: ""
description: ""
date: 2026-10-27T09:30:00Z
image: "/images/blogs/october.png"
categories: ["Monthly Report"]
author: "Abhiram Tilak"
draft: false
---


# Student Web Administrators Monthly Report — October 2026

## Team Members

- Abhiram Tilak (Tech Lead)
- Evan Bijoy (Web + Design Developer)
- Ojas Kataria (System Administrator)
- Rithik Reddy Palla (Web Administrator)
- Ashwin Aravind (Web Administrator - Wordpress and PHP)
- Avani Mandlik (System Administrator)

## Clubs Council Website

### Gallery and Banner Upload

Earlier we had to manually add Gallery images and Banner images and then compress
and fix the aspect ratio ourselves.
 
But now Clubs Council wants more freedom to upload and remove Gallery images and change banner images.

![gallery](/images/reports/Oct26/gallery.png)

![carousel](/images/reports/Oct26/carousel.png)

![corousel-upload](/images/reports/Oct26/corousel-upload.png)

### Minor Changes

- Fastapi had a CVE had to patch the version immediately for all subgraphs

![fastapi](/images/reports/Oct26/fastapi.png)

## IIIT Main Website

- Updates are delayed in iiit main site so it took almost a day to fix it.
It was fixed by clearing the cache of iiit wordpress.

![iiit-updates](/images/reports/Oct26/iiit-updates.png)

## Infrastructure Related

### IIIT Main site php upgrade

Due to the phpshell vulnerability we have update iiit main site, iiit dev and iiit-sec-test php versions to
the latest. Urgent action taken on 22nd October.

![phpshell](/images/reports/Oct26/phpshell.png)

We are currently upgrading php versions and wordpress version of the following repos

- pdm.iiit.ac.in
- pgadmissions.iiit.ac.in
- ugadmissions.iiit.ac.in
- fac-webpages.iiit.ac.in

![upgrades](/images/reports/Oct26/upgrades.png)

### Legacy Unmaintained repo Updates

We currently have so many repos (private intranet only sites) like clc.iiit.ac.in, cultural.iiit.ac.in,
slc-tech.iiit.ac.in, slc-docs.iiit.ac.in, portals.iiit.ac.in, etc.

These ones need updating atleast once an year, but they haven't been updated in very long.

We have updated some of them and currently in the process of almost completeing the package updates for the others.
We plan on keeping an excel sheet to keep track of updates for all websites.

### Moving away from Github to Code.iiit

![github-outages](/images/reports/Oct26/github_outages.png)

Goal is to migrate away from github given how much downtime github has had

- Migration of all codebases of Clubs-Council-IIITH gitlab repos to code.iiit.ac.in.
- Make a github account with webadmin email, so that we can generate a migration secret.

TODO:
- Setup CI and Dependabot like we have in github.

## Ongoing Work

- IIIT Main site nginx refactor (might have progress upto meet)
- Updating rest of the packages in repositories like slc-docs.iiit.ac.in, courier.iiit.ac.in, etc.
- We are trying to make a reliable commit comparing GUI, which will tell us the current commit list in 
all the different servers where code lies. Pushing to production is now easy:
  - Problem is now we have production (clubs.iiit.ac.in), staging (dev-clubs.iiit.ac.in), code on github, code on code.iiit.ac.in
  - Managing 4 versions of the same codebase can be confusing, thus we plan on designing a UI which will keep track of upto what commiiit each of these servers is having. 

- Plan on discussing merger of pdm.iiit.ac.in, pgadmissions.iiit.ac.in and removal of fac-webpages.iiit.ac.in
