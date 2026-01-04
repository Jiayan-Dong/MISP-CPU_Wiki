# Synchronous cache

## Asynchronous read cache

As we'd like to achieve latency of 1 cycle for fetch and memory stage, we need an asynchronous read port in both i-cache and d-cache, * i.e. data is ready during the same cycle when address is calculated.

![alt text](doc/asynchronous_read_circuit.svg)

With this simple design and asynchronous read cache, we can achieve 1 cycle latency.

![alt text](doc/asynchronous_read_timing.svg)

For example, during instruction fetch stage, PC (addr) is ready at cycle 0. Tag read is asynchronous so we can do tag comparison and data selection at the same. And thus data output is ready at cycle 1, which is 1 cycle latency.

## Synchronous read cache

But in our design, the cache bank is targeted to be synthesis to SRAM, which only support synchronous read, i.e. data is ready the cycle after the address is calculated.

![alt text](doc/synchronous_read_circuit.svg)

If we keep the same circuit design as the asynchronous read cache, we'll have **2** cycles latency for cache hit instead of 1 cycle.

![alt text](doc/synchronous_read_timing.svg)

For example, during instruction fetch stage, PC (addr) is ready at cycle 0. Tag read is **synchronous** so we can not do tag comparison and data select at the same. We get tags at cycle 1, and then complete the tag comparison and data selection at cycle 2. And thus data output is ready at cycle 2, which is 2 cycle latency.

## Current implemented cache

In order to resolve this conflict, we need both the registered version of address and a non-registered version of address. A non-registered version (next_addr) is provided 1 cycle earlier to the cache, so we get 0 cycle latency when the registered version arrive.

![alt text](doc/actual_read_circuit.svg)

An illusion of asynchronous cache is achieve with the help of providing next address 1 cycle earlier.

![alt text](doc/actual_read_timing.svg)

For example, during instruction fetch stage, PC (*addr*) is ready at cycle 0, but we provide *addr_next* 1 cycle earlier at cycle -1. Tag read is **synchronous**, so we get tags at cycle 0, and then complete the tag comparison and data selection at cycle 1. And thus data output is ready at cycle 1, which is 1 cycle latency.