# StrategyBaseUpgradeable
[Git Source](https://github.com/jigsaw-finance/jigsaw-strategies-v1/blob/2e237ce26fa4922a1f3e94a8df6be9dd01fa179c/src/StrategyBaseUpgradeable.sol)

**Inherits:**
Ownable2StepUpgradeable, ReentrancyGuardUpgradeable, UUPSUpgradeable

**Author:**
Hovooo (@hovooo)


## State Variables
### managerContainer
Contract that contains the address of the manager contract.


```solidity
IManagerContainer public managerContainer;
```


### DEFAULT_DECIMALS
Default decimals used for computations.


```solidity
uint256 constant DEFAULT_DECIMALS = 18;
```


### __gap
Storage gap to reserve storage slots in a base contract, to allow future versions of
StrategyBaseUpgradeable to use up those slots without affecting the storage layout of child contracts.


```solidity
uint256[49] __gap;
```


## Functions
### __StrategyBase_init

Initializes the StrategyBase contract.


```solidity
function __StrategyBase_init(
    address _initialOwner
) internal onlyInitializing;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_initialOwner`|`address`|The address of the initial owner of the contract.|


### _authorizeUpgrade

Ensures that the caller is authorized to upgrade the contract.

*This function is called by the `upgradeToAndCall` function as part of the UUPS upgrade process.
Only the owner of the contract is authorized to perform upgrades, ensuring that only authorized parties
can modify the contract's logic.*


```solidity
function _authorizeUpgrade(
    address _newImplementation
) internal override onlyOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_newImplementation`|`address`|The address of the new implementation contract.|


### emergencySave

Save funds.


```solidity
function emergencySave(
    address _token,
    uint256 _amount
) external onlyValidAddress(_token) onlyValidAmount(_amount) onlyOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_token`|`address`|Token address.|
|`_amount`|`uint256`|Token amount.|


### _getManager

Retrieves the Manager Contract instance from the Manager Container.


```solidity
function _getManager() internal view returns (IManager);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`IManager`|IManager The Manager Contract instance.|


### _getStrategyManager

Retrieves the Strategy Manager Contract instance from the Manager Contract.


```solidity
function _getStrategyManager() internal view returns (IStrategyManager);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`IStrategyManager`|IStrategyManager The Strategy Manager contract instance.|


### _mint

Mints an amount of receipt tokens.


```solidity
function _mint(IReceiptToken _receiptToken, address _recipient, uint256 _amount, uint256 _tokenDecimals) internal;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_receiptToken`|`IReceiptToken`|The receipt token contract.|
|`_recipient`|`address`|The recipient of the minted tokens.|
|`_amount`|`uint256`|The amount of tokens to mint.|
|`_tokenDecimals`|`uint256`|The decimals of the token.|


### _burn

Burns an amount of receipt tokens.


```solidity
function _burn(
    IReceiptToken _receiptToken,
    address _recipient,
    uint256 _shares,
    uint256 _totalShares,
    uint256 _tokenDecimals
) internal;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_receiptToken`|`IReceiptToken`|The receipt token contract.|
|`_recipient`|`address`|The recipient whose tokens will be burned.|
|`_shares`|`uint256`|The amount of shares to burn.|
|`_totalShares`|`uint256`|The total shares in the system.|
|`_tokenDecimals`|`uint256`|The decimals of the token.|


### renounceOwnership

*Renounce ownership override to avoid losing contract's ownership.*


```solidity
function renounceOwnership() public pure virtual override;
```

### onlyStrategyManager

Ensures that the caller is the strategy manager.

*Reverts with "1000" if the caller is not the strategy manager.*


```solidity
modifier onlyStrategyManager();
```

### onlyValidAmount

Ensures that the provided amount is valid (greater than 0).

*Reverts with "2001" if the amount is 0 or less.*


```solidity
modifier onlyValidAmount(
    uint256 _amount
);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_amount`|`uint256`|The amount to validate.|


### onlyValidAddress

Ensures that the provided address is valid (not the zero address).

*Reverts with "3000" if the address is the zero address.*


```solidity
modifier onlyValidAddress(
    address _addr
);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_addr`|`address`|The address to validate.|


## Events
### UnderlyingAdded
Emitted when a new underlying is added to the whitelist.


```solidity
event UnderlyingAdded(address indexed newAddress);
```

### UnderlyingRemoved
Emitted when a new underlying is removed from the whitelist.


```solidity
event UnderlyingRemoved(address indexed old);
```

### StrategyManagerUpdated
Emitted when the address is updated.


```solidity
event StrategyManagerUpdated(address indexed old, address indexed newAddress);
```

### SavedFunds
Emitted when funds are saved in case of an emergency.


```solidity
event SavedFunds(address indexed token, uint256 amount);
```

### ReceiptTokensMinted
Emitted when receipt tokens are minted.


```solidity
event ReceiptTokensMinted(address indexed receipt, uint256 amount);
```

### ReceiptTokensBurned
Emitted when receipt tokens are burned.


```solidity
event ReceiptTokensBurned(address indexed receipt, uint256 amount);
```

