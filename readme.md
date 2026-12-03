# GitHub Build & Publish

A workflow template for building Angular applications and 
publishing the resulting static files into a separate Git branch.

## Overview

Whenever changes are pushed to the master branch, 
the workflow automatically builds the Angular application 
and publishes the resulting artefacts.

## Features

- Automated builds
- Publishes build artefacts to a separate branch
- Uses GitHub Actions
- Keeps source code and deployment files separate

## Requirements

- An Angular project
- A GitHub repository
- A **publish** branch

## Configuration

- The correct Angular build output directory configured in the BUILD_OUTPUT 
environment variable in build.yml

## Installation

**Option 1 - GitHub UI**

Create a new GitHub Workflow:
1. **Home → Repositories** 
2. Select your repository 
3. Select master branch 
4. Navigate to **Actions** 
5. Select **New Workflow** 
6. Select **set up a workflow yourself**
 
Copy the contents of build.yml into your workflow yaml file.

(These navigations correct as at 2026-12-03)

**Option 2 - Local installation**

1. Copy the .github folder into the root of your project and commit/push it.

## Usage

Any changes to your master branch should trigger the workflow.

This includes any changes to the workflow yaml itself.