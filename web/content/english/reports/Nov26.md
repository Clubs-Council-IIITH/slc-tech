---
title: "Monthly Progress report - November 2026"
meta_title: ""
description: ""
date: 2026-12-07T09:30:00Z
image: "/images/blogs/november.png"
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

### SLO Request: Event Report compulsary 2 photos

- SLO Requested us to make event report compulsarily have atleast 2 images uploaded to them. 
- This required us to have two separate fields in the database and frontend

![doubleimage](/images/reports/Nov26/doubleimage.png)

#### SLO Request: Merge "Mode" and 

So we reduced the number of fields in event report. One example is removing Event Mode and merging it into Location.

![event-report-old](/images/reports/Nov26/event-report-old.png)

![event-report-location](/images/reports/Nov26/event-report-location.png)

#### Inventory Management: Add reminder button

If certain transactions are left pending, you can send reminder to SLO/CC/Club if stuck somewhere in approvals.

![reminder](/images/reports/Nov26/reminder.png)

![remindercc](/images/reports/Nov26/remindercc.png)

#### Inventory Management: Add POC for transactions like events

Earlier we didn't have POC for transactions like we do for events. We added this assuming POC is the one
who will be physically visiting and borrowing the item.

![kd](/images/reports/Nov26/pocphone.png)

#### Inventory Management: Allow search by Club name instead of Club id

Earlier the search functionality used to only work with search using Club Name as well as Club's email.
This is only example of club we did that for other fields too.

![email](/images/reports/Nov26/email.png)

![namesearch](/images/reports/Nov26/namesearch.png)

## Internal Tool for Syncing Production, Staging and Dev

This tool allows us to see before pushing any changes, which commit all the repos are in to sync.

![tool](/images/reports/Nov26/tool.png)

## Infrastructure 

On 18th November, there was an acute nginx vulnerability which allowed root access when using http2.
Fixed it by upgrading the hotfix for all Rockylinux and for Ubuntu servers removed the http2 mode.

![nginx](/images/reports/Nov26/nginx.png)

## IIIT Main site

### Investigate Slow loading of Alumni Giving page

![slow](/images/reports/Nov26/slow.png)

Ashwin investigated that:
- There were a few scripts the website was searching  for in the server that was missing, he removed mentions to them in the functions.php file. 
- Added lazy loading to all the images in the site and replaced the component like redirecting in mainsite to nginx conf redirecting.
- Jp Sir said it was still taking 10 seconds but I couldn't replicate it in any network. So he had asked him about it. 
- There was another issue with the php configuration they had which he fixed

Finally Keerthana seemed to be ok with current speed of loading

### Make list of Outgoing external websites/domains from iiit site

When writing the big email about "Decluttering wordpress website", along with Research center list
I required a list of outgoing websites to understand which ones can be integrated into iiit main site.

For that I have asked ashwin to fetch them. Out of these recently I have picked a few to redesign.

![chat](/images/reports/Nov26/chat.png)

![image](/images/reports/Nov26/image.png)

### Harsha was unable to add current openings under Project

Ashwin has gone through the current openings page, and provided the instructions to Harsha

![instructions](/images/reports/Nov26/instructions.png)

- Instructions i have shown is the whatsapp message that Ashwin sent to Harsha.

![table1](/images/reports/Nov26/table1.png) 

## Ongoing Work

- Add unittest for all backend in clubs council website.
- code.iiit.ac.in has automatic package checker setup, we need to integrate it to our repositories.
- Thinking about having redesign library opam website as a recruitment task.
- Integrating admission and fac-webpages into iiit.ac.in.
- We will make a standard template for research centers for their websites.
