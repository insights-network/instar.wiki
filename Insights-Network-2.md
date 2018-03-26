# Introduction

Insights Network 2 is the second of three successive token-registry smart contracts


# User Guide

## Constructor Parameters

None

## Call Sequence

1. Deploy contract

2. Call `activate()` with the _deactivated_ `Insights Network 1` contract address

1. Call `importBalance()` or `importBalanceBatch()` to import locked account balances from `Insights Network 1`

1. Call `relock()` to change account balance unlock times

1. Call `relockPart()` to give parts of account balances new unlock times

1. Call `mint()` or `mintBatch()` to mint _unlocked_ tokens for accounts (unit: attotokens)

1. Call `mintLockPeriod()` or `mintLockPeriodBatch()` to mint tokens for accounts and lock them for given periods (unit: attotokens)

1. Call `mintUnlockTime()` or `mintUnlockTimeBatch()` to mint tokens for accounts and lock them until given times (unit: attotokens)

1. Call `finishMinting()` when minting is complete

1. Await deployment of `Insights Network 3`

1. Call `pause()` to halt token-owner operations

1. Await import of all accounts by the successor contract

1. Call `selfDestruct()` with the `Insights Network 3` contract address


# Functional Specification

* The contract implements the [ERC-20 Token Standard](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-20.md)

* The token name is "Insights Network"

* The token symbol is "INSTAR"

* Tokens are processed as an integral number of attotokens (1 token = 10^18 attotokens)

* Tokens are capped at 300 million

* The contract has an owner (who deployed the contract)

* The contract has publicly visible predecessor and successor contract addresses which may be undefined

* Token processing is disabled upon deployment

* The owner enables token processing by supplying the address of the deactivated predecessor contract

* The owner can mint and issue a positive number of tokens at least 10 times to any Ethereum account 

* The owner can import the token balance and lock period of any account from the predecessor contract

* Minted tokens are unlocked by default or else locked for the period specified by the owner

* Locked tokens cannot be transferred to another account

* The owner is able to modify the unlock time of any minted token balance

* The owner is able to modify the unlock time of a portion of any minted token balance

* The owner can disable token processing by the owner (minting, locking, etc)

* The owner can disable token processing by _token_ owners (approval, transfer, etc)

* The owner can transfer contract ownership to another account

* After token processing is disabled the owner can destroy the smart contract by supplying the address of the successor contract

* Events are generated when:
    * token balances are imported
    * tokens are minted
    * token processing is disabled
    * ownership is transferred
    * token-owner operations are paused
    * token-owner operations are resumed