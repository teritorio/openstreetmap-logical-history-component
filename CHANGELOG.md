# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- VMap: MapLibre instance is now initialised once on first visibility and destroyed only on component unmount. Previously, an `isIntersecting: false` IntersectionObserver event during layout stabilisation could destroy the map before objects finished rendering, causing a blank map on initial load. (#279)
