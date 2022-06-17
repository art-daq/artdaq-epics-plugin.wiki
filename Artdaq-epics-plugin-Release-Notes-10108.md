# *artdaq_epics_plugin* Release Notes 1.01.08

## Introduction

This version of *artdaq_epics_plugin* uses the artdaq-utilities
interface qualifier a_u\_intf_v1.

## Features

-   Support \#16614: Document all methods and public members of
    artdaq-epics-plugin

## Bug Fixes

-   none

## Operational Changes

-   Metrics of type unsigned long will now be represented by a
    dbr_ulong_t, a 32-bit unsigned integer.

## Known Issues

-   none

## Product Dependencies

-   *artdaq_utilities* v1_02_03+
-   epics v3_15_5
