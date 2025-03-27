# Welcome to the ClimateNet_Homework_5 wiki!

In this Wiki, we will explore how to run **two different websites** on a single server using **Gunicorn** and **Nginx**.  
This will include step-by-step instructions on how to set up and configure these tools.and what other improvements can be added to make it more functional.

## What You Will Learn:
- Setting up Gunicorn to run your Python Flask applications
- Configuring Nginx to serve multiple websites on the same server
- Ensuring smooth interaction between Flask, Gunicorn, and Nginx

Feel free to explore the following sections to get started:

- **Gunicorn**

1. [Setting Up Gunicorn for Two Applications](https://github.com/Arman997/ClimateNet_Homework_5/wiki/Gunicorn#how-to-create-a-gunicorn-configuration-file-for-running-two-different-sites-on-the-same-server)
2. [Parsing Configuration File Lines: An Example](https://github.com/Arman997/ClimateNet_Homework_5/wiki/Gunicorn#parsing-configuration-file-lines)
3. [Improvements and Additions: What Can Be Enhanced?](https://github.com/Arman997/ClimateNet_Homework_5/wiki/Gunicorn#what-can-be-improved-and-added)

- **Nginx**
1. [Setting Up Nginx](https://github.com/Arman997/ClimateNet_Homework_5/wiki/Nginx#setting-up-nginx)
2. [Make sure that the ports in this Nginx configuration file are different from those in the first `.conf` file.](https://github.com/Arman997/ClimateNet_Homework_5/wiki/Nginx#make-sure-that-the-ports-in-this-nginx-configuration-file-are-different-from-those-in-the-first-conf-file)
3. [What else can be added?](https://github.com/Arman997/ClimateNet_Homework_5/wiki/Nginx#what-else-can-be-added)
4. [Commands with systemctl for working with services:](https://github.com/Arman997/ClimateNet_Homework_5/wiki/Nginx#commands-with-systemctl-for-working-with-services)

## Project Overview
This project consists of two different web applications hosted on a single server.  
We use **Flask** for the backend, **Gunicorn** as the WSGI server, and **Nginx** as the reverse proxy.

Let's walk through how to configure everything to run smoothly.