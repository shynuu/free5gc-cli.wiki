**UNDER CONSTRUCTION**

This module is used to emulate a gNB and some of the UE functionalities

## Requirements

The gNB module uses NFQUEUE and IPTABLE U32 EXTENSION under the hood. Therefore this module can only run onto Linux machines.

## Configuration

It has 1 configuration file: gnb.yaml which holds all the necessary information to emulate the gNB.

You can reload the module configuration files with the command `gnb# configuration reload`

## 3GPP Procedures implemented

The following 3GPP 5G procedures are currently implemented:

- UE Registration
- UE De-Registration
- PDU Session Establishment
- PDU Session Release