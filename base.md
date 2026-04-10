// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/access/Ownable.sol";
import "@openzeppelin/contracts/security/ReentrancyGuard.sol";

contract BaseActivityRegistry is Ownable, ReentrancyGuard {

    struct UserActivity {
        uint256 totalInteractions;
        uint256 lastInteraction;
        bool registered;
    }

    mapping(address => UserActivity) public users;

    uint256 public constant COOLDOWN = 1 minutes;
    uint256 public totalUsers;
    uint256 public totalInteractions;

    event UserRegistered(address indexed user);
    event ActivityRecorded(address indexed user, uint256 timestamp);

    constructor() Ownable(msg.sender) {}

    modifier onlyRegistered() {
        require(users[msg.sender].registered, "Not registered");
        _;
    }

    function register() external {
        require(!users[msg.sender].registered, "Already registered");

        users[msg.sender] = UserActivity({
            totalInteractions: 0,
            lastInteraction: 0,
            registered: true
        });

        totalUsers++;
        emit UserRegistered(msg.sender);
    }

    function interact() external onlyRegistered nonReentrant {
        UserActivity storage user = users[msg.sender];

        require(
            block.timestamp >= user.lastInteraction + COOLDOWN,
            "Cooldown active"
        );

        user.totalInteractions++;
        user.lastInteraction = block.timestamp;

        totalInteractions++;

        emit ActivityRecorded(msg.sender, block.timestamp);
    }

    function getUserScore(address _user) external view returns (uint256) {
        if (!users[_user].registered) return 0;

        // Simple scoring logic
        return users[_user].totalInteractions;
    }

    function emergencyWithdraw() external onlyOwner {
        payable(owner()).transfer(address(this).balance);
    }

    receive() external payable {}
}
