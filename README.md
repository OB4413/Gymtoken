# Gym Token

Gym members earn G tokens when they pay for a membership and can spend them in a gym’s marketplace. With a sponsored transaction, a member signs a purchase in their wallet and a relayer pays the network fee in ETH.

This repository contains the Solidity contracts for the Web3 component of my **ft_transcendence** project at 1337 Coding School. The wider application uses Next.js, a NestJS relayer and ethers.js on the Sepolia testnet. The application and relayer are maintained separately.

## Contracts

| Source | Responsibility |
| --- | --- |
| [GymToken.sol](./GymToken.sol) | ERC-20 rewards, merchant catalogs, inventory, purchases and delivery status. Uses OpenZeppelin’s ERC-2771 context to identify the original signer. |
| [GymTokenForwarder.sol](./GymTokenForwarder.sol) | OpenZeppelin ERC-2771 forwarder configured with the domain name `GymTokenForwarder`. |

## How a sponsored purchase works

1. A gym lists a product with a price and an available quantity.
2. A member signs an EIP-712 request containing the merchant address, product ID, quantity and maximum total price.
3. The NestJS relayer verifies the signature, simulates the call with ethers.js and submits the signed request to the forwarder.
4. The forwarder calls `GymToken`. The contract uses `_msgSender()` to identify the member and checks the quantity, inventory, total price and token balance.
5. On success, the contract transfers G to the merchant, reduces stock, records the sale and purchase, and emits `ProductBought`. The merchant can mark the order as delivered with `changeStatus`.

### Why sign a maximum total?

Suppose a member orders two items at 5 G each and signs a 10 G maximum. If the merchant changes the unit price to 6 G before execution, the contract calculates 12 G and rejects the purchase. If the price falls to 4 G, the member pays 8 G.

## Try the contracts in Remix

Use a local Remix VM with test accounts. The steps below exercise a direct purchase without running the relayer.

1. Open both Solidity files in Remix. Select compiler 0.8.34 and allow Remix to resolve the OpenZeppelin imports.
2. Deploy `GymTokenForwarder`, then deploy `GymToken` with the forwarder’s address as the constructor argument. The account deploying `GymToken` is the token owner.
3. From the owner account, call `rewardTokenSubscription(memberAddress, 20)` for a second account. This function accepts whole tokens and applies the decimal conversion.
4. From a merchant account, call `addProduct(1, "Towel", "Gym towel", 3, 5000000000000000000, [])`. The unit price is 5 G in the token’s smallest units.
5. From the member account, call `buyProduct(merchantAddress, 1, 2, 10000000000000000000)`. Substitute the actual addresses for the account names.
6. Check `getPurchases()` as the member and `getsales()` as the merchant. Call `getMerchantProducts(merchantAddress)` to verify that one towel remains and `balanceOf(memberAddress)` to check for a balance of `10000000000000000000` (10 G).

For a price-limit check, call `buyProduct(merchantAddress, 1, 1, 4000000000000000000)` as the member. This sets a maximum of 4 G for a 5 G towel. The expected result is a revert with `Price exceeds signed maximum`.

## Project scope

This is a student project for testnet use. Direct contract calls use the caller’s gas. Sponsored calls require a funded relayer and a signed forward request.
