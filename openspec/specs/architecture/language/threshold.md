# Threshold

## Overview

A threshold says which of an [establishment event](establishment-event.md)'s keys have to sign: a number of them, or clauses of weights, one weight per key, each clause met when the weights of its keys that signed add up to at least 1. An event sets 2: the current threshold over its own keys, and the next threshold over the keys whose [digests](next-key-digest.md) it lists, which the next rotation has to meet as well. The [witness](witness.md) threshold is a number of [receipts](receipt.md).

**Example:** Under the weights `["1/2","1/2","1"]` over the phone's, the laptop's and the paper's key, the phone and the laptop meet the threshold together, the paper meets it alone, and the phone alone does not.
