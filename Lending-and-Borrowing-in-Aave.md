For lending and borrowing in Aave, we can use LendingPool
https://docs.aave.com/developers/the-core-protocol/lendingpool

Methods

1. deposit()
```
function deposit(address asset, uint256 amount, address onBehalfOf, uint16 referralCode)
```

Deposits a certain amount of an asset into the protocol, minting the same amount of corresponding aTokens, and transferring them to the onBehalfOf address.
When users deposit the tokens, they will receive aTokens which are 1:1 redeemable for the deposited token. 

for example:
```
// Import interface for BNB standard
import "openzeppelin-solidity/contracts/token/ERC20/IERC20.sol";

// ... rest of your contract ...

// Retrieve LendingPool address
LendingPoolAddressesProvider provider = LendingPoolAddressesProvider(address(0x24a42fD28C976A61Df5D00D0599C34c4f90748c8)); 
LendingPool lendingPool = LendingPool(provider.getLendingPool());

// Input variables
address daiAddress = address(0x1AF3F329e8BE154074D8769D1FFa4eE058B1DBc3);
uint256 amount = 1000 * 1e18;
uint16 referral = 0;

// Approve LendingPool contract to move your DAI
IERC20(daiAddress).approve(provider.getLendingPoolCore(), amount);

// Deposit 1000 DAI
lendingPool.deposit(daiAddress, amount, msg.sender, referral);
```

2. borrow()
```
function borrow(address asset, uint256 amount, uint256 interestRateMode, uint16 referralCode, address onBehalfOf)
```

Borrows amount of asset with interestRateMode, sending the amount to msg.sender, with the debt being incurred by onBehalfOf. 
Before borrowing, the user must have deposited enough collateral to cover the loan amount.

for example :
```
/// Retrieve LendingPool address
LendingPoolAddressesProvider provider = LendingPoolAddressesProvider(address(0x24a42fD28C976A61Df5D00D0599C34c4f90748c8)); // mainnet address 
LendingPool lendingPool = LendingPool(provider.getLendingPool());

/// Input variables
address daiAddress = address(0x1AF3F329e8BE154074D8769D1FFa4eE058B1DBc3); // mainnet DAI
uint256 amount = 1000 * 1e18;

/// 1 is stable rate, 2 is variable rate
uint256 variableRate = 2;
uint256 referral = 0;

/// Borrow method call
lendingPool.borrow(daiAddress, amount, variableRate, referral, msg.sender);
```

3. repay()
```
function repay(address asset, uint256 amount, uint256 rateMode, address onBehalfOf)
```
Repays onBehalfOf's debt amount of asset which has a rateMode.
To repay the borrowed asset and _onBehalfOf parameter can be set to repay the debt of another user. Repayment can be done either fully or partially.

for example :
```
// Import interface for ERC20 standard (only needed if repaying onBehalfOf)
import "openzeppelin-solidity/contracts/token/ERC20/IERC20.sol";

/// Retrieve LendingPool address
LendingPoolAddressesProvider provider = LendingPoolAddressesProvider(address(0xCc0479a98cC66E85806D0Cd7970d6e07f77Fd633)); // mainnet address 
LendingPool lendingPool = LendingPool(provider.getLendingPool());

/// Input variables
address daiAddress = address(0x1AF3F329e8BE154074D8769D1FFa4eE058B1DBc3); // mainnet DAI
uint256 amount = 1000 * 1e18;

/// If repaying own loan
lendingPool.repay(daiAddress, amount, msg.sender);

/// If repaying on behalf of someone else
address userAddress = /*users_address*/;
IERC20(daiAddress).approve(provider.getLendingPoolCore(), amount); // Approve LendingPool contract
lendingPool.repay(daiAddres, amount, userAddress);
```

