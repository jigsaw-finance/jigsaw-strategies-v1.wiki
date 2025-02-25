# ReservoirSavingStrategy
[Git Source](https://github.com/jigsaw-finance/jigsaw-strategies-v1/blob/2e237ce26fa4922a1f3e94a8df6be9dd01fa179c/src/reservoir/ReservoirSavingStrategy.sol)

**Inherits:**
IStrategy, [StrategyBaseUpgradeable](/src/StrategyBaseUpgradeable.sol/abstract.StrategyBaseUpgradeable.md)

**Author:**
Hovooo (@hovooo)

*Strategy used for srUSD minting.*


## State Variables
### tokenIn
The tokenIn address for the strategy.


```solidity
address public override tokenIn;
```


### tokenOut
The tokenOut address (srUSD) for the strategy.


```solidity
address public override tokenOut;
```


### rewardToken
The Reservoir's reward token offered to users.


```solidity
address public override rewardToken;
```


### receiptToken
The receipt token associated with this strategy.


```solidity
IReceiptToken public override receiptToken;
```


### creditEnforcer
The Reservoir's CreditEnforcer contract.


```solidity
ICreditEnforcer public creditEnforcer;
```


### pegStabilityModule
The Reservoir's PegStabilityModule contract.


```solidity
address public pegStabilityModule;
```


### savingModule
The Reservoir's SavingModule contract.


```solidity
address public savingModule;
```


### rUSD
The Reservoir's Stablecoin rUSD.


```solidity
address public rUSD;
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


### DECIMAL_DIFF
The factor used to adjust values from 18 decimal precision (shares) to 6 decimal precision (USDC).


```solidity
uint256 public constant DECIMAL_DIFF = 1e12;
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

Initializes the Reservoir Stablecoin Strategy contract with necessary parameters.

Ensures that critical addresses are non-zero to prevent misconfiguration:
- `_params.managerContainer` must be valid (`"3065"` error code if invalid).
- `_params.creditEnforcer` must be valid (`"3036"` error code if invalid).
- `_params.pegStabilityModule` must be valid (`"3036"` error code if invalid).
- `_params.tokenIn` and `_params.tokenOut` must be valid (`"3000"` error code if invalid).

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
|`_params`|`InitializerParams`|Struct containing all initialization parameters: - owner: The address of the initial owner of the Strategy contract. - managerContainer: The address of the contract that contains the manager contract. - creditEnforcer: The address of the Reservoir's CreditEnforcer contract. - pegStabilityModule:  The Reservoir's PegStabilityModule contract. - savingModule:  The Reservoir's SavingModule contract. - rUSD:  The Reservoir's rUSD stablecoin. - stakerFactory: The address of the StakerLightFactory contract. - jigsawRewardToken: The address of the Jigsaw reward token associated with the strategy. - jigsawRewardDuration: The initial duration for the Jigsaw reward distribution. - tokenIn: The address of the LP token used as input for the strategy. - tokenOut: The address of the receipt token received as output from the strategy.|


### deposit

Deposits funds into the strategy.

*Some strategies won't return any receipt tokens; in this case, 'tokenOutAmount' will be 0.*

*'tokenInAmount' will be equal to '_amount' if '_asset' is the same as the strategy's 'tokenIn()'.*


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

*Some strategies will only allow the tokenIn to be withdrawn.*

*'assetAmount' will be equal to 'tokenInAmount' if '_asset' is the same as the strategy's 'tokenIn()'.*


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

Claims rewards from the Reservoir Pool.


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

## Errors
### OperationNotSupported

```solidity
error OperationNotSupported();
```

## Structs
### InitializerParams
Struct for the initializer params.


```solidity
struct InitializerParams {
    address owner;
    address managerContainer;
    address creditEnforcer;
    address pegStabilityModule;
    address savingModule;
    address rUSD;
    address stakerFactory;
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
    uint256 assetsToWithdraw;
    uint256 investment;
    uint256 balanceBefore;
    uint256 balanceAfter;
    uint256 balanceDiff;
    uint256 performanceFee;
}
```

