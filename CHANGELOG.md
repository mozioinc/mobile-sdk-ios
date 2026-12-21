# Release Changelog
> All notable changes to this project will be documented in this file.

> The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
 
## 0.5.2 - 2026-12-21

- Internal improvements.
 
## 0.5.1 - 2026-12-17

- fix: improve reservation details and tracking reliability
- Internal improvements.
 
## 0.5.0 - 2026-11-30

- fix: improve error reporting
- feat: `MozioSDK.Configuration.consoleLogLevel` sets the SDK's console log level, `nil` turns it off
- fix: location search suggestions not showing on the iOS 27 simulator
- fix: the payment sheet, Apple Pay and payment mandates show your app's name instead of "Mozio Demo"
 
## 0.4.1 - 2026-11-24

- fix: build errors with 0.4.0
 
## 0.4.0 - 2026-11-24

- fix: use finalChargeablePrice when creating a payment intent 
- fix: improve error reporting and logging
- feat: `MozioSDK.Configuration` takes log handlers, e.g. to forward the SDK's logs and errors to your crash reporting
 
## 0.3.1 - 2025-09-11

- build: use Xcode 16.4
 
## 0.1.1 - 2025-09-04

- chore: no user facing changes
 
## 0.1.0 - 2025-08-28
- feat: add reservation details and live tracking
- fix: ios-read-changelog.sh script
- ci: update Gitversion.yml
- ci: release workflow
- feat: initial commit
 
