# StakerLightFactory
[Git Source](https://github.com/jigsaw-finance/jigsaw-strategies-v1/blob/2e237ce26fa4922a1f3e94a8df6be9dd01fa179c/src/staker/StakerLightFactory.sol)

**Inherits:**
[IStakerLightFactory](/src/staker/interfaces/IStakerLightFactory.sol/interface.IStakerLightFactory.md), Ownable2Step

*This contract is used to create new instances of StakerLight contract for strategies using the clone factory  pattern.*


## State Variables
### referenceImplementation
Address of the reference implementation of the StakerLight contract.


```solidity
address public referenceImplementation;
```


## Functions
### constructor

Creates a new StakerLightFactory contract.


```solidity
constructor(address _initialOwner, address _referenceImplementation) Ownable(_initialOwner);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_initialOwner`|`address`|The initial owner of the contract.|
|`_referenceImplementation`|`address`|The StakerLight reference implementation for used for cloning.|


### setStakerLightReferenceImplementation

Sets the reference implementation address for the StakerLight contract.


```solidity
function setStakerLightReferenceImplementation(
    address _referenceImplementation
) external override onlyOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_referenceImplementation`|`address`|Address of the new reference implementation contract.|


### createStakerLight

Creates a new StakerLight contract by cloning the reference implementation.


```solidity
function createStakerLight(
    address _initialOwner,
    address _holdingManager,
    address _rewardToken,
    address _strategy,
    uint256 _rewardsDuration
) external override returns (address newStakerLightAddress);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_initialOwner`|`address`|The initial owner of the StakerLight contract|
|`_holdingManager`|`address`|The address of the contract that contains the Holding manager contract.|
|`_rewardToken`|`address`|The address of the reward token|
|`_strategy`|`address`|The address of the strategy contract|
|`_rewardsDuration`|`uint256`|The duration of the rewards period, in seconds|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`newStakerLightAddress`|`address`|Address of the newly created StakerLight contract.|


### renounceOwnership

*Renounce ownership override to avoid losing contract's ownership.*


```solidity
function renounceOwnership() public pure virtual override;
```

