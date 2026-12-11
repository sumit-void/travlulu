# Security Policy

## Overview

Travlulu is a client-side-only web application. It makes no API calls to any backend server. All data is stored locally in the browser's localStorage.

## Data Storage

- **Visited places** and **wishlist** are stored in `localStorage` under keys `t4v` and `t4w`
- No personal data is collected or transmitted
- No cookies are used
- No analytics or tracking scripts are included

## Third-Party Resources

The app loads the following external resources:
- **Tailwind CSS** from `cdn.tailwindcss.com`
- **Google Fonts** from `fonts.googleapis.com`
- **Google Maps Embed** from `maps.google.com` (only when viewing a place detail)

## Reporting a Vulnerability

If you find a security issue, please open an issue on the repository or contact the maintainer directly.
