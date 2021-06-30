## Abstract

Context configuration describes parameters that can be passed to syncd and orchagent (OA) (internally using sairedis library) in multi-syncd, multi-asic environment. Single context is describing a single syncd instance, but context name is more appropriate, since it's describes environment in which syncd is running.

Sample context_config.json can be found here: https://github.com/Azure/sonic-sairedis/blob/master/lib/src/context_config.json

## Introduction

In basic environment we have only 1 OA and only 1 syncd, where syncd is only supporting only 1 switch (ASIC). This is default behavior, and no special configuration is needed for OA or syncd to communicate and be aware in what environment they are running. But since SONiC is growing fast, support to have multiple ASIC support in single syncd is needed, and for future planning, support for multiple syncd as well (line-card with own CPU in chassis scenario).

Current support for multiple ASIC in single syncd and multiple syncd in entire system is already supported in sairedis library, but multi scenario is not fully tested yet, as there was no hardware to support this at a time. There are 3 scenarios that are supported now:
* single OA, single syncd with single ASIC support (default behavior)
* single OA, single syncd with multiple ASIC support (requires context configuration)
* single OA, multiple syncd, each with single or multiple ASIC support (requires context configuration)