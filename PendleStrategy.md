# PendleStrategy
[Git Source](https://github.com/jigsaw-finance/jigsaw-strategies-v1/blob/2e237ce26fa4922a1f3e94a8df6be9dd01fa179c/src/pendle/PendleStrategy.sol)

**Inherits:**
IStrategy, [StrategyBaseUpgradeable](/src/StrategyBaseUpgradeable.sol/abstract.StrategyBaseUpgradeable.md)

**Author:**
Hovooo (@hovooo)

*Strategy used for investments into Pendle strategy.*


## State Variables
### tokenIn
The tokenIn address for the strategy.


```solidity
address public override tokenIn;
```


### tokenOut
The tokenOut address for the strategy.


```solidity
address public override tokenOut;
```


### rewardToken
The Pendle's reward token offered to users.


```solidity
address public override rewardToken;
```


### receiptToken
The receipt token associated with this strategy.


```solidity
IReceiptToken public override receiptToken;
```


### pendleRouter
The Pendle's CreditEnforcer contract.


```solidity
IPAllActionV3 public pendleRouter;
```


### pendleMarket
The Pendle's PegStabilityModule contract.


```solidity
address public pendleMarket;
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

Initializes the Pendle Strategy contract with necessary parameters.

Ensures that critical addresses are non-zero to prevent misconfiguration:
- `_params.managerContainer` must be valid (`"3065"` error code if invalid).
- `_params.pendleRouter` must be valid (`"3036"` error code if invalid).
- `_params.pendleMarket` must be valid (`"3036"` error code if invalid).
- `_params.tokenIn` and `_params.tokenOut` must be valid (`"3000"` error code if invalid).
- `_params.rewardToken` must be valid (`"3036"` error code if invalid).

*Configures core components such as manager, tokens, pools, and reward systems
needed for the strategy to operate.*

*This function is only callable once due to the `initializer` modifier.*


```solidity
function initialize(
    InitializerParams memory _params
) public initializer;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_params`|`InitializerParams`|Struct containing all initialization parameters: - owner: The address of the initial owner of the Strategy contract. - managerContainer: The address of the contract that contains the manager contract. - pendleRouter:  The address of the Pendle's Router contract. - pendleMarket:  The Pendle's Router contract. - stakerFactory: The address of the StakerLightFactory contract. - jigsawRewardToken: The address of the Jigsaw reward token associated with the strategy. - jigsawRewardDuration: The initial duration for the Jigsaw reward distribution. - tokenIn: The address of the LP token used as input for the strategy. - tokenOut: The address of the Pendle receipt token received as output from the strategy. - rewardToken: The address of the Pendle primary reward token.|


### deposit

Deposits funds into the strategy.


```solidity
function deposit(
    address _asset,
    uint256 _amount,
    address _recipient,
    bytes calldata _data
) external override nonReentrant onlyValidAmount(_amount) onlyStrategyManager returns (uint256, uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_asset`|`address`|The token to be invested.|
|`_amount`|`uint256`|The amount of the token to be invested.|
|`_recipient`|`address`|The address on behalf of which the funds are deposited.|
|`_data`|`bytes`||

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The amount of receipt tokens obtained.|
|`<none>`|`uint256`|The amount of the 'tokenIn()' token.|


### withdraw

Withdraws deposited funds from the strategy.

*Some strategies will only allow the tokenIn to be withdrawn.*

*'assetAmount' will be equal to 'tokenInAmount' if '_asset' is the same as the strategy's 'tokenIn()'.*


```solidity
function withdraw(
    uint256 _shares,
    address _recipient,
    address _asset,
    bytes calldata _data
) external override nonReentrant onlyStrategyManager returns (uint256, uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_shares`|`uint256`|The amount of shares to withdraw.|
|`_recipient`|`address`|The address on behalf of which the funds are withdrawn.|
|`_asset`|`address`|The token to be withdrawn.|
|`_data`|`bytes`||

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The amount of the asset obtained from the operation.|
|`<none>`|`uint256`|The amount of the 'tokenIn()' token.|


### claimRewards

Claims rewards from the Pendle Pool.


```solidity
function claimRewards(
    address _recipient,
    bytes calldata
)
    external
    override
    nonReentrant
    onlyStrategyManager
    returns (uint256[] memory claimedAmounts, address[] memory rewardsList);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`claimedAmounts`|`uint256[]`|The amounts of rewards claimed.|
|`rewardsList`|`address[]`|The addresses of the reward tokens.|


### getReceiptTokenAddress

Returns the address of the receipt token.


```solidity
function getReceiptTokenAddress() external view override returns (address);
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

## Structs
### InitializerParams
Struct for the initializer params.


```solidity
struct InitializerParams {
    address owner;
    address managerContainer;
    address pendleRouter;
    address pendleMarket;
    address stakerFactory;
    address jigsawRewardToken;
    uint256 jigsawRewardDuration;
    address tokenIn;
    address tokenOut;
    address rewardToken;
}
```

### DepositParams
Struct containing parameters for a deposit operation.


```solidity
struct DepositParams {
    uint256 minLpOut;
    ApproxParams guessPtReceivedFromSy;
    TokenInput input;
    LimitOrderData limit;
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
    TokenOutput output;
    LimitOrderData limit;
}
```

