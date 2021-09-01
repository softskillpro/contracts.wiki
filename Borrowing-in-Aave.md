## Borrowing in Aave is processed in following 5 steps.

1. **Create aToken**(Invest collateral)  
Borrower should provide some collateral before borrowing
For example, if you use DAI as collateral, then should deposit some DAI and receive aToken(interest-bearing tokens)
You can call deposit() function of LendingPool from Aave
2. **Get the collateral factor**(for calculating maximum amount to borrow)  
If you want to borrow as much as possible, you need to get the collateral factor in order to calculate how much you can borrow.
3. **Borrow**
You can call borrow() function of LendingPool from Aave
Before borrowing, the you must have deposited enough collateral to cover the loan amount.
4. **Repay tokens**  
Repay the tokens that you borrowed, interests should be included.
You can call repay() function of LendingPool from Aave
5. **Withdraw Collateral**(Optional)  
You can call withdraw() function of LendingPool from Aave

## What will we need for borrowing?
1. LendingPool (LendingPool Smart contract)
2. aToken (interest-bearing token), 
3. debt Token (nterest-accruing token)
4. IPriceOracleGetterAave (if you want to borrow maximum amount of tokens)

So we need to pass following arguments when borrow
1. **sourceToken** (Token address to be used for collateral)  
2. **borrowToken** (Token address you want to borrow)  
3. **LendingPoolAddressesProvider**  
4. **amounts for collateral**  
5. **amounts to borrow/calculate maximum amount** 
6. **IPriceOracleGetterAave address for borrow amount calculation** 

## Sample Code:
```
1. Deposit
function Borrow() public {

    // Retrieve LendingPool address
    LendingPoolAddressesProvider provider = LendingPoolAddressesProvider(address(0x24a42fD28C976A61Df5D00D0599C34c4f90748c8)); 
    LendingPool lendingPool = LendingPool(provider.getLendingPool());

    // Input variables
    address daiAddress = address(0x1AF3F329e8BE154074D8769D1FFa4eE058B1DBc3);
    uint256 amount = 1000 * 1e18;
    uint16 referral = 0;

    // Step1
    // Approve LendingPool contract to move your DAI
    IERC20(daiAddress).approve(provider.getLendingPoolCore(), amount);
    lendingPool.deposit(daiAddress, amount, this, referral);

    // Step2
    //Calculate maximum amount to borrow based on availableBorrowsETH and IPriceOracleGetterAave.
    //(availableBorrowsETH from ILendingPool.getUserAccountData())

    // Step3
    lendingPool.borrow(batAddress, amount, rateMode, referral, this);

}

function repay() public {
    // Step4
    lendingPool.repay(batAddress, amount, variableRate, this);
    // Step5 
    lendingPool.withdraw(daiAddres, amount, this);
}

```