# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This repository contains a static offline mirror of the RTK website (www.rtk.ai), created using HTTrack Website Copier. RTK is a Korean company providing "Cold Chain as a Service" solutions.

## Repository Structure

- `/index.html` - HTTrack-generated index page listing available projects
- `/rtk.ai/` - Main mirror directory
  - `/rtk.ai/www.rtk.ai/` - Mirrored content from www.rtk.ai
    - `index.html` - Main RTK homepage (Korean)
    - `/css/` - Custom stylesheets (custom9703.css)
    - `/js/` - JavaScript files from imweb platform
    - `/img/`, `/upload/`, `/thumbnail/` - Static assets
    - `/common/` - Common resources
- `/RTK-Homepage/` - Empty backup/cache directory

## Technical Notes

- The original site was built using **imweb** (Korean website builder platform)
- Most CSS and JS are loaded from external imweb CDN (`vendor-cdn.imweb.me`)
- Local CSS file: `rtk.ai/www.rtk.ai/css/custom9703.css`
- The site uses Korean language (`lang="ko"`)
- HTTrack cache files are in `hts-cache/` directories

## No Build Process

This is a static HTML archive with no build system, package manager, or test framework. Files can be viewed directly in a browser by opening `rtk.ai/index.html` or `rtk.ai/www.rtk.ai/index.html`.
