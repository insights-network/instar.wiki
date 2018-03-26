# Introduction

Insights Network 1 is the first of three successive token-registry smart contracts


# User Guide

## Constructor Parameters

None

## Call Sequence

1. Deploy contract

1. Call `register()` to assign tokens to each account (unit: tokens)

1. Await deployment of `Insights Network 2`

1. Call `makeSuccessor()` to record the successor contract address

1. Call `deactivate()` to end token assignment


# Functional Specification

* The contract minimally implements the [ERC-20 Token Standard](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-20.md)

* `transfer()`, `transferFrom()`, `approve()`, and `allowance()` do nothing but return `false` or `0` as appropriate

* The contract has an owner (who deployed the contract)

* The owner can mint and issue a positive integral number of tokens once per specified Ethereum account 

* Minted tokens are locked for 365 days

* Locked tokens cannot be transferred to another account

* The owner can designate a successor contract

* The owner or the successor contract can deactivate the contract

* Events are generated when:
    * tokens are minted
    * tokens are assigned to an account