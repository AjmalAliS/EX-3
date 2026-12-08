# Aim:
To develop a smart contract that tracks the supply chain of luxury goods, ensuring authenticity.
# Algorithm:
The manufacturer records product creation details on-chain.


The product moves through different supply chain checkpoints.


The ownership of the product can be transferred securely.


Buyers can verify the product’s authenticity.


# Program:
```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract LuxurySupplyChain {
    struct Product {
        string name;
        address currentOwner;
        bool verified;
    }

    mapping(uint256 => Product) public products;

    event ProductRegistered(uint256 productId, string name);
    event OwnershipTransferred(uint256 productId, address newOwner);

    function registerProduct(uint256 productId, string memory name) public {
        require(products[productId].currentOwner == address(0), "Product already registered");
        products[productId] = Product(name, msg.sender, true);
        emit ProductRegistered(productId, name);
    }

    function transferOwnership(uint256 productId, address newOwner) public {
        require(products[productId].currentOwner == msg.sender, "Not the owner");
        products[productId].currentOwner = newOwner;
        emit OwnershipTransferred(productId, newOwner);
    }

    function verifyProduct(uint256 productId) public view returns (string memory, address, bool) {
        Product memory p = products[productId];
        return (p.name, p.currentOwner, p.verified);
    }
}
```
# Expected Output:
A luxury good (e.g., a Rolex watch) is registered on-chain.


Ownership is transferred at every checkpoint.


Buyers can check the authenticity before purchasing.


# High-Level Overview:
Helps prevent counterfeit luxury goods.


Teaches real-world supply chain use cases.

# OUTPUT :

<img width="1917" height="1144" alt="image" src="https://github.com/user-attachments/assets/6f45d857-70a9-4058-aee2-b2e82349a8e2" />

<img width="1914" height="1140" alt="image" src="https://github.com/user-attachments/assets/a415bdcc-8823-463d-8d10-53fb847534d5" />

<img width="1915" height="1144" alt="image" src="https://github.com/user-attachments/assets/dd526426-b936-4cd4-8ddd-d621d00d34ff" />

<img width="1915" height="1138" alt="image" src="https://github.com/user-attachments/assets/c783eb07-b2bb-456e-ba6b-60e5a5f01934" />

<img width="1915" height="1138" alt="image" src="https://github.com/user-attachments/assets/0b3b5c58-ad1a-437d-85bb-a831888a77b3" />

<img width="1918" height="1135" alt="image" src="https://github.com/user-attachments/assets/087b76d8-24af-4186-9a8e-bdcb46e0091f" />






# RESULT : 
Thus a smart contract that tracks the supply chain of luxury goods, ensuring authenticity is executed successfully.
