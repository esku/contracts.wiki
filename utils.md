`utils/Owned.sol`: Ownership utility contract, inherited
* Sets `owner` to deployer upon deployment
* Adds `onlyOwner()` modifier to restrict method functionality for critical methods
* Adds `changeOwner()` method to change the owner (restricted to current owner only)

`utils/ERC20Token.sol`: ERC20 Token Interface contract, interface
* Implements standard ERC-20 methods including allowance functionality