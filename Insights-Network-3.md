# Introduction

Insights Network 3 is the third of three successive token-registry smart contracts

# User Guide

## Constructor Parameters

None

## Call Sequence

1. Deploy contract

1. Call `activate()` with the _deactivated_ (finished minting and paused) `Insights Network 2` contract address

1. Call `importBalance()` or `importBalanceBatch()` to import locked account balances from `Insights Network 2`

1. Call `mint()` or `mintBatch()` to mint _unlocked_ tokens for accounts (unit: attotokens)

1. Call `mintLockPeriod()` or `mintLockPeriodBatch()` to mint tokens for accounts and lock them for given periods (unit: attotokens)

1. Call `mintUnlockTime()` or `mintUnlockTimeBatch()` to mint tokens for accounts and lock them until given times (unit: attotokens)

1. Call `finishMinting()` when minting is complete


# Functional Specification

* The contract implements functional specification for [Insights Network 2](https://github.com/INSNetwork/ethsmartcontracts/wiki/Insights-Network-2), excluding token unlock-time modification

* The contract does _not_ permit the modification of a minted token balance or portion thereof

* _DEPRECATED:_ The owner can designate a crowdsale contract which is given the same rights as the contract owner