# StakerLight
[Git Source](https://github.com/jigsaw-finance/jigsaw-strategies-v1/blob/2e237ce26fa4922a1f3e94a8df6be9dd01fa179c/src/staker/StakerLight.sol)

**Inherits:**
[IStakerLight](/src/staker/interfaces/IStakerLight.sol/interface.IStakerLight.md), Ownable2StepUpgradeable, ReentrancyGuardUpgradeable

**Author:**
Hovooo (@hovooo)

StakerLight is a contract responsible for distributing Jigsaw rewards to Jigsaw strategy investors.

This contract accepts Jigsaw Strategy's receipt tokens as `tokenIn` and distributes rewards accordingly.

It is not intended for direct use; interaction should be done through the corresponding `Staker` contract.

*This contract is called light due to the fact that it does not actually transfer the receipt tokens from the
user and is only used for accounting.*

*This contract inherits functionalities from `Ownable2StepUpgradeable` and `ReentrancyGuardUpgradeable`.*


## State Variables
### holdingManager
Address of the HoldingManager Contract.


```solidity
IHoldingManager public holdingManager;
```


### rewardToken
Address of the reward token.


```solidity
address public override rewardToken;
```


### strategy
Address of the corresponding strategy.


```solidity
address public override strategy;
```


### periodFinish
Timestamp indicating when the current reward distribution ends.


```solidity
uint256 public override periodFinish = 0;
```


### rewardRate
Rate of rewards per second.


```solidity
uint256 public override rewardRate = 0;
```


### rewardsDuration
Duration of current reward period.


```solidity
uint256 public override rewardsDuration;
```


### lastUpdateTime
Timestamp of the last update time.


```solidity
uint256 public override lastUpdateTime;
```


### rewardPerTokenStored
Stored rewards per token.


```solidity
uint256 public override rewardPerTokenStored;
```


### userRewardPerTokenPaid
Mapping of user addresses to the amount of rewards already paid to them.


```solidity
mapping(address user => uint256 amountPaid) public override userRewardPerTokenPaid;
```


### rewards
Mapping of user addresses to their accrued rewards.


```solidity
mapping(address user => uint256 amountAccrued) public override rewards;
```


### TOTAL_SUPPLY_LIMIT
Total supply limit of the staking token.


```solidity
uint256 public constant TOTAL_SUPPLY_LIMIT = 1e34;
```


### _totalSupply

```solidity
uint256 private _totalSupply;
```


### _balances

```solidity
mapping(address user => uint256 amount) private _balances;
```


## Functions
### updateReward

Modifier to update the reward for a specified account.


```solidity
modifier updateReward(
    address account
);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`account`|`address`|The account for which the reward needs to be updated.|


### validAddress

Modifier to check if the provided address is valid.


```solidity
modifier validAddress(
    address _address
);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_address`|`address`|to be checked for validity.|


### validAmount

Modifier to check if the provided amount is valid.


```solidity
modifier validAmount(
    uint256 _amount
);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_amount`|`uint256`|to be checked for validity.|


### onlyStrategy

Modifier to restrict a function to be called only by the `strategy` contract.

Reverts the transaction if the caller is not the `strategy`.


```solidity
modifier onlyStrategy();
```

### onlyInvestor

Modifier to restrict a function to be called only by the Holding's owner.

Reverts the transaction if the msg.sender is not the owner of the Holding.


```solidity
modifier onlyInvestor(
    address _holding
);
```

### constructor


```solidity
constructor();
```

### initialize

Initializer for the Staker Light contract.


```solidity
function initialize(
    address _initialOwner,
    address _holdingManager,
    address _rewardToken,
    address _strategy,
    uint256 _rewardsDuration
)
    public
    initializer
    validAddress(_holdingManager)
    validAddress(_rewardToken)
    validAddress(_strategy)
    validAmount(_rewardsDuration);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_initialOwner`|`address`|The initial owner of the contract.|
|`_holdingManager`|`address`|The address of the contract that contains the Holding manager contract.|
|`_rewardToken`|`address`|The address of the reward token.|
|`_strategy`|`address`|The address of the strategy contract.|
|`_rewardsDuration`|`uint256`|The duration of the rewards period, in seconds.|


### deposit

Performs a deposit operation for `_user`.

*Updates participants' rewards.*


```solidity
function deposit(
    address _user,
    uint256 _amount
) external override nonReentrant onlyStrategy updateReward(_user) validAmount(_amount);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_user`|`address`|to deposit for.|
|`_amount`|`uint256`|to deposit.|


### withdraw

Withdraws investment from staking.

*Updates participants' rewards.*


```solidity
function withdraw(
    address _user,
    uint256 _amount
) external override nonReentrant onlyStrategy updateReward(_user) validAmount(_amount);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_user`|`address`|to withdraw for.|
|`_amount`|`uint256`|to withdraw.|


### claimRewards

Claims the rewards for the caller.

*This function allows the caller to claim their earned rewards.*


```solidity
function claimRewards(
    address _holding,
    address _to
) external override nonReentrant onlyInvestor(_holding) updateReward(_holding);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_holding`|`address`|to claim rewards for.|
|`_to`|`address`|address to which rewards will be sent.|


### setRewardsDuration

Sets the duration of each reward period.


```solidity
function setRewardsDuration(
    uint256 _rewardsDuration
) external override onlyOwner validAmount(_rewardsDuration);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_rewardsDuration`|`uint256`|The new rewards duration.|


### addRewards

Adds more rewards to the contract.

*Prior approval is required for this contract to transfer rewards from `owner`'s address.*


```solidity
function addRewards(
    uint256 _amount
) external override onlyOwner validAmount(_amount) updateReward(address(0));
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_amount`|`uint256`|The amount of new rewards.|


### recoverERC20

This function allows the contract owner to recover ERC20 tokens that might have been
accidentally or otherwise left within the contract. It requires the caller to have the
`onlyOwner` modifier, ensuring that only the owner of the contract can invoke it.


```solidity
function recoverERC20(address tokenAddress, uint256 tokenAmount) external override onlyOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenAddress`|`address`|The contract address of the ERC20 token to be recovered.|
|`tokenAmount`|`uint256`|The amount of the specified ERC20 token to be transferred to the owner.|


### renounceOwnership

Renounce ownership override to prevent accidental loss of contract ownership.

*This function ensures that the contract's ownership cannot be lost unintentionally.*


```solidity
function renounceOwnership() public pure override;
```

### totalSupply

Returns the total supply of the staking token.


```solidity
function totalSupply() external view override returns (uint256);
```

### balanceOf

Returns the total invested amount for an account.


```solidity
function balanceOf(
    address _account
) external view override returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_account`|`address`|The participant's address.|


### lastTimeRewardApplicable

Returns the last time rewards were applicable.


```solidity
function lastTimeRewardApplicable() public view override returns (uint256);
```

### rewardPerToken

Returns rewards per token.


```solidity
function rewardPerToken() public view override returns (uint256);
```

### earned

Returns accrued rewards for an account.


```solidity
function earned(
    address _account
) public view override returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_account`|`address`|The participant's address.|


### getRewardForDuration

Returns the reward amount for a specific time range.


```solidity
function getRewardForDuration() external view override returns (uint256);
```

