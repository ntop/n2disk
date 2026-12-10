---
title: "Versions"
description: "The n2disk software comes in three versions: n2disk 1G, n2disk 10G and n2disk 100G,"
outline: [2, 3]
---
# Versions {#versions}

The n2disk software comes in three versions: n2disk 1G, n2disk 10G and n2disk 100G,
depending on the ingress traffic rate that need to be processed (note: there is no
constraint on the link speed or number of links).

## n2disk 1G (1 Gbit/s) {#n2disk-1g-1-gbit-s}

This is the entry-level version, enough for rates up to 1 Gigabit.

## n2disk 10G (10 Gbit/s) {#n2disk-10g-10-gbit-s}

This version includes support for ZC and multithreaded traffic processing, with an internal
architecture able to load-balance pcap processing and indexing on multiple threads. This
version can handle rates up to 10 Gigabit.

## n2disk 100G (100+ Gbit/s) {#n2disk-100g-100-gbit-s}

This is the high-end version, with the same multithreaded zero-copy architecture as
n2disk 10G, able to handle rates up to 100 Gigabit.

## Models Comparison Table {#models-comparison-table}

**Features by Model**

| Version | Binary | Max Dump Speed | Max Instances | L7 Filtering | Linux | Unix / OSX |
|---|---|---|---|---|---|---|
| n2disk 1G | n2disk1g | 1 Gigabit | 1 | Supported (requires FT) | Native PF_RING support. | Basic libpcap-based packet capture.<br>Available on Request |
| n2disk 10G | n2disk | 10 Gigabit | 1 | Supported (FT included) | Multithreaded zero-copy packet capture. | Not available. |
| n2disk 100G | n2disk | 100 Gigabit | 2 | Supported (FT included) | Multithreaded zero-copy packet capture. | Not available. |
