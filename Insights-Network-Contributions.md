# Introduction

[Announcing Insights Network Contribution and Tiers](https://medium.com/@InsightsNetwork/announcing-insights-network-contribution-and-tiers-2e3aeeb55ce0)


# User Guide

## Constructor Parameters

* `_name`: Contribution tier name

* `_cap`: Contribution tier cap in wei (attoEther)

* `_contributionMinimum`: Smallest permitted contribution in wei (attoEther)

* `_contributionMaximum`: Total contribution limit in wei (attoEther)

* `_gasPriceMaximum`: Highest permitted gas price for contribution transactions

## Call Sequence

1. Deploy contract

1. Call `register()` and/or `registerMultiple()` to register individual and/or multiple users respectively

1. Call `enable(true)` to start accepting contributions

1. Wait for cap to be reached

1. Call `enable(false)` to stop accepting contributions

1. Call `transfer()` to withdraw balance

1. Await cessation of contract activity (_i.e._ failed contribution transactions)

1. Call `selfDestruct()`


# Functional Specification

* Each contribution tier has a contract

* Each contract has an owner (who deployed the contract)

* Each contract has a descriptive name, e.g. "Tier 1"

* Acceptance of Ether by the contract is disabled upon deployment

* The contract owner can enable or disable the acceptance of Ether

* No Ether is accepted beyond the owner-specified total cap, e.g. 3000 ETH

* No Ether is accepted if the transaction gas price exceeds the owner-specified limit, e.g. 50 gwei

* The contract owner can approve or disapprove accounts by address

* An approved account may send Ether to the smart contract

* A disapproved account is frozen; any refunds will be performed manually

* The total Ether sent by an account is recorded

* The minimum Ether contribution by an account is 0.25 ETH

* The total Ether contribution by an account may not exceed 50 ETH

* The owner can transfer Ether from the contract to another account

* The owner can transfer contract ownership to another account

* The owner can destroy the contract

* Events are generated when:
    * an account approval status is changed
    * an account successfully sends Ether to the tier
    * the owner transfers Ether from of the contract
    * ownership is transferred

# Technical Notes

* 0.25 ETH <= (_the first amount sent_) <= 50 ETH

* We should be able to read events using the Etherscan API

* Following tier closure, a script will obtain a list of contributing accounts from the events log and feed the balances to the Insights Network token contract