For lending and borrowing in Aave, we can use LendingPool or CreditDelegation

# LendingPool
https://docs.aave.com/developers/the-core-protocol/lendingpool

What is aToken? 
```
aTokens are interest-bearing tokens that are minted and burned upon deposit and withdraw. 
The aTokens' value is pegged to the value of the corresponding deposited asset at a 1:1 ratio, and can be safely stored, transferred or traded. 
All interest collected by the aTokens reserves are distributed to aTokens holders directly by continuously increasing their wallet balance. 
```

What is Debt tokens?
```
Debt tokensare interest-accruing tokens that are minted and burned on borrow and repay, representing the debt owed by the token holder. 
There are 2 types of debt tokens:
* Stable debt tokens, representing a debt to the protocol with a stable interest rate
* Variable debt tokens, representing a debt to the protocol with a variable interest rate
```
We can call deposit(), borrow() functions for lending or borrowing.
## Methods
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

2. withdraw()
```
function withdraw(address asset, uint256 amount, address to)
```

Withdraws amount of the underlying asset, i.e. redeems the underlying token and burns the aTokens.
Note: When withdrawing to another address, msg.sender should have a Token that will be burned by lendingPool .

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

//Withdraw 1000 DAI
// If withdrawing own
lendingPool.withdraw(daiAddress, amount, msg.sender);

/// If withdrawing other address
address userAddress = /*users_address*/;
IERC20(daiAddress).approve(provider.getLendingPoolCore(), amount); // Approve LendingPool contract
lendingPool.withdraw(daiAddres, amount, userAddress);
```

3. borrow()
```
function borrow(address asset, uint256 amount, uint256 interestRateMode, uint16 referralCode, address onBehalfOf)
```

Borrows amount of asset with interestRateMode, sending the amount to msg.sender, with the debt being incurred by onBehalfOf. 
Note: onBehalfOf must have enough collateral via deposit(). 

for example :
```
/// Retrieve LendingPool address
LendingPoolAddressesProvider provider = LendingPoolAddressesProvider(address(0x24a42fD28C976A61Df5D00D0599C34c4f90748c8));  
LendingPool lendingPool = LendingPool(provider.getLendingPool());

/// Input variables
address daiAddress = address(0x1AF3F329e8BE154074D8769D1FFa4eE058B1DBc3); 
uint256 amount = 1000 * 1e18;

/// 1 is stable rate, 2 is variable rate
uint256 variableRate = 2;
uint256 referral = 0;

/// Borrow method call
lendingPool.borrow(daiAddress, amount, variableRate, referral, msg.sender);
```

4. repay()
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
LendingPoolAddressesProvider provider = LendingPoolAddressesProvider(address(0x24a42fD28C976A61Df5D00D0599C34c4f90748c8)); 
LendingPool lendingPool = LendingPool(provider.getLendingPool());

/// Input variables
address daiAddress = address(0x1AF3F329e8BE154074D8769D1FFa4eE058B1DBc3); 
uint256 amount = 1000 * 1e18;
/// 1 is stable rate, 2 is variable rate
uint256 variableRate = 2;

/// If repaying own loan
lendingPool.repay(daiAddress, amount, variableRate, msg.sender);

/// If repaying on behalf of someone else
address userAddress = /*users_address*/;
IERC20(daiAddress).approve(provider.getLendingPoolCore(), amount); // Approve LendingPool contract
lendingPool.repay(daiAddres, amount, variableRate, userAddress);
```

# CreditDelegation
https://docs.aave.com/developers/guides/credit-delegation
## Example code via Credit Delegation
https://github.com/aave/code-examples-protocol/blob/main/V2/Credit%20Delegation/MyV2CreditDelegation.sol


