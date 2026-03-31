# MultiSender-Airdrop-ETH-
MultiSender (Airdrop ETH)
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract MultiSender {
    function send(address[] memory users) public payable {
        uint256 amount = msg.value / users.length;
        for (uint256 i = 0; i < users.length; i++) {
            payable(users[i]).transfer(amount);
        }
    }
}
