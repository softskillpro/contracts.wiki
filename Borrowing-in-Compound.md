## Borrowing in compound is processed in following 6 steps.

1. **Create CToken**(Invest collateral)  
Borrower should provide some collateral before borrowing
For example, if you use DAI as collateral, then should send some DAI to the CToken for dai(cDai)
2. **Enter market**  
You should call enterMarket of comptroller with passing CToken for entering market.
3. **Get the collateral factor**(for calculating maximum amount to borrow)  
If you want to borrow as much as possible, you need to get the collateral factor in order to calculate how much you can borrow.
4. **Borrow**
You call borrow function of CToken(correspond to the token you want to borrow).
For example, if you borrow bat token, you should call `cBat.borrow(amount);`
5. **Repay tokens**  
Repay the tokens that you borrowed, interests should be included.
`cBat.repayBorrow(amount);`
6. **Redeem Collateral**(Optional)  


## What will we need for borrowing?
1. Comptroller (Compound Controller Smart contract)
2. CToken (SmartContract of compound token for a token to be used as collateral), 
3. CToken (SmartContract of compound token for a token you want to borrow)
4. PriceFeed (if you want to borrow maximum amount of tokens)

So we need to pass following arguments when borrow
1. **sourceToken** (Token address to be used for collateral)  
2. **sourceCToken** (CToken address for sourceToken)  
3. **borrowToken** (Token address you want to borrow)  
3. **borrowCToken** (CToken address for borrowToken)  
4. **Comptroller address**  
5. **amounts for collateral**  
6. **amounts to borrow**  or **PriceFeed address**  
if we want to cal maxium amount for borrowing in borrow function, we need to pass PriceFeed address instead.

## Sample Code:
```
function borrow() external {
	//step1
	dai.approve(address(cDai), 10000);
	cDai.mint(10000);
	//step2
	address[] markets = new address[] (1);
	markets[0] = cDai;
	comptroller.enterMarkets(markets);
	//step3
	(uint256 error, uint256 liquidity, uint256 shortfall) = comptroller
            .getAccountLiquidity(address(this));
        if (error != 0) {
            revert("Comptroller.getAccountLiquidity failed.");
        }
        require(shortfall == 0, "account underwater");
        require(liquidity > 0, "account has excess collateral");
        uint256 underlyingPrice = priceFeed.getUnderlyingPrice(address(cBat));
        uint256 maxBorrowUnderlying = liquidity / underlyingPrice;
        
	//step4
	cBat.borrow(100);// or cBat.borrow(maxBorrowUnderlying);
}

function payback() external {
	//step5
	bat.approve(address(cBat), 200); //consider interests too.
	cBat.repayBorrow(100);
	//step6
	uint balance = cDai.balanceOf(address(this));
	cDai.redeem(balance);
}
```