# DineroStrategy
[Git Source](https://github.com/jigsaw-finance/jigsaw-strategies-v1/blob/2e237ce26fa4922a1f3e94a8df6be9dd01fa179c/src/dinero/DineroStrategy.sol)

**Inherits:**
IStrategy, [StrategyBaseUpgradeable](/src/StrategyBaseUpgradeable.sol/abstract.StrategyBaseUpgradeable.md)

**Author:**
Hovooo (@hovooo)

*Strategy used for Dinero protocol's autoPxEth.*


## State Variables
### tokenIn
The WETH token is utilized as the input token, which is later unwrapped to ETH and re-wrapped to
facilitate Dinero investments.


```solidity
address public override tokenIn;
```


### tokenOut
The PirexEth receipt token address.


```solidity
address public override tokenOut;
```


### rewardToken
The reward token offered to users.


```solidity
address public override rewardToken;
```


### receiptToken
The receipt token associated with this strategy.


```solidity
IReceiptToken public override receiptToken;
```


### pirexEth
The PirexEth contract.


```solidity
IPirexEth public pirexEth;
```


### autoPirexEth
The PirexEth contract.


```solidity
IAutoPxEth public autoPirexEth;
```


### jigsawStaker
The Jigsaw Rewards Controller contract.


```solidity
IStakerLight public jigsawStaker;
```


### sharesDecimals
The number of decimals of the strategy's shares.


```solidity
uint256 public override sharesDecimals;
```


### recipients
A mapping that stores participant details by address.


```solidity
mapping(address recipient => IStrategy.RecipientInfo info) public override recipients;
```


## Functions
### constructor


```solidity
constructor();
```

### initialize

Initializes the Dinero Strategy contract with necessary parameters.

Ensures that critical addresses are non-zero to prevent misconfiguration:
- `_params.managerContainer` must be valid (`"3065"` error code if invalid).
- `_params.pirexEth` must be valid (`"3036"` error code if invalid).
- `_params.autoPirexEth` must be valid (`"3036"` error code if invalid).
- `_params.rewardsController` must be valid (`"3036"` error code if invalid).
- `_params.tokenIn` and `_params.tokenOut` must be valid (`"3000"` error code if invalid).

*Configures core components such as manager, tokens, pools needed for the strategy to operate.*

*This function is only callable once due to the `initializer` modifier.*


```solidity
function initialize(
    InitializerParams memory _params
) public initializer;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_params`|`InitializerParams`|Struct containing all initialization parameters: - owner: The address of the initial owner of the Strategy contract. - managerContainer: The address of the contract that contains the manager contract. - stakerFactory: The address of the StakerLightFactory contract. - pirexEth: The address of the PirexEth. - autoPirexEth: The address of the AutoPirexEth. - jigsawRewardToken: The address of the Jigsaw reward token associated with the strategy. - jigsawRewardDuration: The initial duration for the Jigsaw reward distribution. - tokenIn: The address of the LP token used as input for the strategy. - tokenOut: The address of the PirexEth receipt token (pxEth).|


### deposit

Deposits funds into the strategy.


```solidity
function deposit(
    address _asset,
    uint256 _amount,
    address _recipient,
    bytes calldata
) external override nonReentrant onlyValidAmount(_amount) onlyStrategyManager returns (uint256, uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_asset`|`address`|The token to be invested.|
|`_amount`|`uint256`|The amount of the token to be invested.|
|`_recipient`|`address`|The address on behalf of which the funds are deposited.|
|`<none>`|`bytes`||

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The amount of receipt tokens obtained.|
|`<none>`|`uint256`|The amount of the 'tokenIn()' token.|


### withdraw

Withdraws deposited funds from the strategy.


```solidity
function withdraw(
    uint256 _shares,
    address _recipient,
    address _asset,
    bytes calldata
) external override nonReentrant onlyStrategyManager returns (uint256, uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_shares`|`uint256`|The amount of shares to withdraw.|
|`_recipient`|`address`|The address on behalf of which the funds are withdrawn.|
|`_asset`|`address`|The token to be withdrawn.|
|`<none>`|`bytes`||

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The amount of the asset obtained from the operation.|
|`<none>`|`uint256`|The amount of the 'tokenIn()' token.|


### claimRewards

Claims rewards from the PirexEth.


```solidity
function claimRewards(address, bytes calldata) external pure override returns (uint256[] memory, address[] memory);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256[]`|The amounts of rewards claimed.|
|`<none>`|`address[]`|The addresses of the reward tokens.|


### getReceiptTokenAddress

Returns the address of the receipt token.


```solidity
function getReceiptTokenAddress() external view override returns (address);
```

### receive

Allows the contract to accept incoming Ether transfers.

Emits:
- `Received` event to log the sender's address and the amount received.

*This function is executed when the contract receives Ether with no data in the transaction.*


```solidity
receive() external payable;
```

## Events
### FeeTaken
Emitted when a performance fee is taken.


```solidity
event FeeTaken(address indexed token, address indexed feeAddress, uint256 amount);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`token`|`address`|The token from which the fee is taken.|
|`feeAddress`|`address`|The address that receives the fee.|
|`amount`|`uint256`|The amount of the fee.|

### Received
Event indicating that the contract received Ether.


```solidity
event Received(address indexed from, uint256 amount);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`from`|`address`|The address that sent the Ether.|
|`amount`|`uint256`|The amount of Ether received (in wei).|

## Errors
### OperationNotSupported

```solidity
error OperationNotSupported();
```

### InvalidEthSender

```solidity
error InvalidEthSender(address sender);
```

## Structs
### InitializerParams
Struct for the initializer params.


```solidity
struct InitializerParams {
    address owner;
    address managerContainer;
    address stakerFactory;
    address pirexEth;
    address autoPirexEth;
    address jigsawRewardToken;
    uint256 jigsawRewardDuration;
    address tokenIn;
    address tokenOut;
}
```

### WithdrawParams
Struct containing parameters for a withdrawal operation.


```solidity
struct WithdrawParams {
    uint256 shareRatio;
    uint256 investment;
    uint256 balanceBefore;
    uint256 balanceAfter;
    uint256 balanceDiff;
    uint256 performanceFee;
}
```

