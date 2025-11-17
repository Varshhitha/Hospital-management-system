# Hospital Management System - Backend Docker Deployment Guide

## Overview
This guide provides step-by-step instructions for building and deploying the Hospital Management System backend using Docker without persistent volumes.

## Prerequisites
- Docker installed and running
- Git installed
- Maven 3.9+ and Java 21

## Docker Build & Deployment

### 1. Build the Docker Image
```bash
docker build -t hospital-backend:latest .
```

### 2. Run Container Without Volume
```bash
docker run -d --name hospital-backend -p 8081:8081 hospital-backend:latest
```

### 3. Verify Deployment
```bash
docker ps
docker logs -f hospital-backend
```

## Dockerfile Structure
- Build Stage: maven:3.9-eclipse-temurin-21
- Runtime Stage: eclipse-temurin:21-jre-alpine
- Port: 8081
- No persistent volumes used

## Git Workflow
```bash
git add .
git commit -m "Deploy hospital backend with Docker"
git push origin main
```
