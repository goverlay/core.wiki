# Repos
## Core

The core repo has the backend/core of the project. This consists of a web server and IRC client written in Go.

## Frontend

The frontend repo consists of the base frontend for the settings, as well as the frontend messaging/event queue.

## Plugins

As a form of dog-fooding, all the major features should be implemented via plugins instead of in the core. The plugins in this organization will be part of the default install.

## Installer

This repo doesn't exist but at some point we will need an installer repo to tie all these things together in a distributable package.