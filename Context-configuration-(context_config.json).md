## Abstract

Context configuration describes parameters that can be passed to syncd and orchagent (OA) (internally using sairedis library) in multi-syncd, multi-asic environment. Single context is describing a single syncd instance, but context name is more appropriate, since it's describes environment in which syncd is running.

Sample context_config.json can be found here: https://github.com/Azure/sonic-sairedis/blob/master/lib/src/context_config.json

## Introduction

In basic environment we have only 1 OA and only 1 syncd, where syncd is only supporting only 1 switch (ASIC). This is default behavior, and no special configuration is needed for OA or syncd to communicate and be aware in what environment they are running. But since SONiC is growing fast, support to have multiple ASIC support in single syncd is needed, and for future planning, support for multiple syncd as well (line-card with own CPU in chassis scenario).

Current support for multiple ASIC in single syncd and multiple syncd in entire system is already supported in sairedis library, but multi scenario is not fully tested yet, as there was no hardware to support this at a time. There are 3 scenarios that are supported now:
* single OA, single syncd with single ASIC support (default behavior)
* single OA, single syncd with multiple ASIC support (requires context configuration)
* single OA, multiple syncd, each with single or multiple ASIC support (requires context configuration) currently OA don't have that support

Multiple OA are not supported, although if you make everything totally separate and not conflicting, it is possible to make this work. Ping me if you will need to know this.

If syncd needs to support multiple ASICs, or OA that needs to talk to multiple syncd, then context configuration is required, and here is where context_config.json is providing that configuration. Same configuration needs to be used in current environment (OA + syncd) otherwise unpredicted communication errors can happen.

### Multiple switch support (ASIC)

When syncd (actually vendor SAI) supports multiple switch instances, each switch is created using SAI api "create_switch", and to identify each switch uniquely, some unique identifier is needed, to point to exact hardware we want to connect. This is achieved by SAI switch attribute SAI_SWITCH_ATTR_SWITCH_HARDWARE_INFO, which is suggested to be a readable char C string, something that SAI vendor can interpret internally and choose which hardware to connect to create_switch. Only 1 switch can be created using SAI_SWITCH_ATTR_SWITCH_HARDWARE_INFO value, and this value is treated as a KEY, passing the same value 2nd time when there is existing switch in SAI, should result with SAI error.

Syncd and orchagent don't know up front how many switches current SAI supports, and what are hardware info values for them (default scenario, this attribute is empty), and those values are needed for metadata validation in both syncd and orchagent.

