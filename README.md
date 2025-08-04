#  Smart Contract Gas Optimization & Security Guide

> A comprehensive guide to gas optimization techniques and common security pitfalls when optimizing smart contracts.

##  Introduction

Gas optimization is crucial for smart contract efficiency, but **security must always come first**. This guide covers proven optimization techniques while highlighting security risks that can arise from overly aggressive optimization.

**Remember:** `Security > Readability > Gas Optimization`

---

##  Security First: When Optimization Goes Wrong

### The Golden Rule
> Never sacrifice security for gas savings. A 10,000 gas optimization is worthless if it introduces a million-dollar vulnerability.

### Common Optimization-Related Vulnerabilities

1. **Assembly Storage Manipulation** (`sstore()` dangers)
2. **Unchecked Arithmetic Overflows**
3. **Gas Griefing Attacks**
4. **Reentrancy from Optimization Shortcuts**

---

##  Gas Optimization Techniques

### 1.  **Storage Optimization** (Highest Impact: 1000+ gas)  

#### Struct Packing

```solidity
//  UnOptimised: Uses 3 storage slots (96 bytes)
struct UnoptimisedUser {
    uint128 balance;    // 16 bytes
    bool isActive;      // 1 byte (but takes full 32-byte slot)
    uint128 rewards;    // 16 bytes (new slot)
}

//  GOOD: Uses 2 storage slots (64 bytes)  
struct OptimizedUser {
    uint128 balance;    // 16 bytes
    uint128 rewards;    // 16 bytes (same slot)
    bool isActive;      // 1 byte (fits in next slot)
}

// Gas saved: ~20,000 gas per struct creation
```

#### Storage Access Patterns
```solidity
//  UnOptimized: Multiple storage reads
function badFunction() external {
    require(users[msg.sender].balance > 100);     // SLOAD
    require(users[msg.sender].isActive);          // SLOAD  
    users[msg.sender].balance -= 100;            // SLOAD + SSTORE
}

//  GOOD: Cache storage reference
function goodFunction() external {
    User storage user = users[msg.sender];       // Single SLOAD
    require(user.balance > 100);
    require(user.isActive);
    user.balance -= 100;                         // Single SSTORE
}
```

#### Constants vs Immutable vs Storage
```solidity
// Gas costs for reading:
uint256 constant RATE = 100;      // 3 gas (compile-time inline)
uint256 immutable deployTime;     // 3 gas (runtime inline)  
uint256 public storageRate;       // 2,100 gas (SLOAD - cold)
```

### 2.  **Function Optimization** (Medium Impact: 100-1000 gas)

#### Custom Errors (Solidity >0.8.4)

```solidity
//  UnOPtimized: String errors are expensive
revert("Unauthorized access");

//  GOOD: Custom errors save ~50 gas
error Unauthorized();
revert Unauthorized();

//  EVEN BETTER: Custom errors with parameters
error InsufficientBalance(uint256 available, uint256 required);
revert InsufficientBalance(balance, amount);
```

#### Function Visibility
```solidity
//  UnOptimised: public when only called externally
function publicFunction(uint256 data) public {
    // Creates unnecessary internal dispatcher
}

//  GOOD: external for external-only calls
function externalFunction(uint256 data) external {
    // Direct call, no dispatcher overhead
}

//  GOOD: Use calldata for arrays
function processData(uint256[] calldata data) external {
    // No copying to memory, direct calldata access
}
```

#### Payable Functions
```solidity
//  UnOptimized: Non-payable functions check msg.value
function regularFunction() external {
    // Automatic msg.value == 0 check costs 24 gas
}

//  GOOD: Payable saves 24 gas when appropriate
function payableFunction() external payable {
    // No msg.value check (use with caution!)
}
```

### 3.  **Loop Optimization** (Variable Impact)

#### Efficient Loop Structure
```solidity
//  UnOptimized: Multiple inefficiencies
for (uint256 i = 0; i < array.length; i++) {
    // array.length read every iteration
    // Post-increment creates temporary
    // Default overflow checks
}

//  GOOD: Optimized loop
uint256 length = array.length;           // Cache length
for (uint256 i; i < length;) {          // No default value
    unchecked { ++i; }                   // Pre-increment, no overflow check
}

// Gas saved: ~25-80 gas per iteration
```

#### Loop Unrolling (When Appropriate)
```solidity
//  Sometimes inefficient for small, fixed iterations
for (uint256 i = 0; i < 3; i++) {
    process(data[i]);
}

//  Consider unrolling for small, known iterations
process(data[0]);
process(data[1]);
process(data[2]);
```

### 4.  **Data Type Optimization**

#### Bytes vs String Constants
```solidity
//  UnOptimized: String constants are expensive
string internal constant NAME = "Token";

//  GOOD: Bytes32 for fixed-size strings
bytes32 internal constant NAME = "Token";

//  GOOD: For dynamic strings that fit in 32 bytes
bytes32 internal constant NAME = bytes32(abi.encodePacked("Token"));
```

#### Boolean Optimization
```solidity
//  UnOptimized: Explicit boolean comparison
if (isActive == true) {
    // Unnecessary comparison operation
}

//  GOOD: Direct boolean usage
if (isActive) {
    // Direct boolean evaluation
}

//  ADVANCED: Bit packing for multiple booleans
uint256 private flags; // Pack up to 256 booleans

function setFlag(uint8 index, bool value) external {
    if (value) {
        flags != (1 << index);     // Set bit
    } else {
        flags &= ~(1 << index);    // Clear bit
    }
}

function getFlag(uint8 index) external view returns (bool) {
    return (flags >> index) & 1 == 1;
}
```

### 5.  **Event Optimization**

#### Indexed Events
```solidity
//  UnOPtimized: No indexing
event Transfer(address from, address to, uint256 amount);

//  GOOD: Indexed parameters for filtering
event Transfer(address indexed from, address indexed to, uint256 amount);

//  ADVANCED: Combine operations in event emission
event GobblerClaimed(address indexed user, uint256 indexed gobblerId);

// Instead of:
// gobblerId = ++currentNonLegendaryId;
// emit GobblerClaimed(msg.sender, gobblerId);

// Do:
emit GobblerClaimed(msg.sender, gobblerId = ++currentNonLegendaryId);
```

---

##  Advanced Patterns

### Assembly Optimization (Use with Extreme Caution)

```solidity
//  Efficient hash computation
function efficientHash(bytes32 a, bytes32 b) public pure returns (bytes32 result) {
    assembly {
        mstore(0x00, a)
        mstore(0x20, b)  
        result := keccak256(0x00, 0x40)
    }
    // Saves ~200 gas vs abi.encodePacked approach
}

//  Efficient array length check
function hasElements(uint256[] calldata arr) external pure returns (bool) {
    assembly {
        return(0, eq(arr.length, 0))
    }
}
```

### Batch Operations
```solidity
//  UnOptimized: Individual operations
function transferMultiple(address[] calldata recipients, uint256[] calldata amounts) external {
    for (uint256 i = 0; i < recipients.length; i++) {
        transfer(recipients[i], amounts[i]); // Multiple external calls
    }
}

//  GOOD: Batch processing
function batchTransfer(address[] calldata recipients, uint256[] calldata amounts) external {
    uint256 length = recipients.length;
    require(length == amounts.length, "Array length mismatch");
    
    uint256 totalAmount;
    for (uint256 i; i < length;) {
        totalAmount += amounts[i];
        unchecked { ++i; }
    }
    
    require(balanceOf[msg.sender] >= totalAmount, "Insufficient balance");
    
    // Single balance update for sender
    balanceOf[msg.sender] -= totalAmount;
    
    // Update all recipients
    for (uint256 i; i < length;) {
        balanceOf[recipients[i]] += amounts[i];
        unchecked { ++i; }
    }
}
```

---

##  Vulnerability Case Studies

### Case Study 1: The Arbitrum Bridge `sstore()` Vulnerability

**The Problem:**
```solidity
//  DANGEROUS: Assembly storage manipulation without proper validation
function postUpgradeInit(IBridge _bridge) external onlyDelegated onlyProxyOwner {
    uint8 slotsToWipe = 3;
    for (uint8 i = 0; i < slotsToWipe; i++) {
        assembly {
            sstore(i, 0)  // Blindly wiping storage slots!
        }
    }
    allowListEnabled = false;
    bridge = _bridge;
}
```

**The Issue:**
- Wiped critical initialization markers
- Left contract in uninitialized state
- Bypassed safety checks for gas optimization

**The Lesson:**
> Assembly optimizations must preserve contract invariants and security guarantees.

### Case Study 2: OpenSea Seaport `unchecked{}` Overflow

**The Problem:**
```solidity
//  DANGEROUS: Unchecked arithmetic with user input
unchecked {
    _orderStatus[orderHash].numerator = uint120(filledNumerator + numerator);
    _orderStatus[orderHash].denominator = uint120(denominator);
}
```

**The Issue:**
- User could provide values near `2^118`
- Addition would overflow but get truncated to 0
- Allowed draining of approved tokens

**The Lesson:**
> `unchecked{}` blocks require careful analysis of input ranges and overflow possibilities.

### Case Study 3: Gas Griefing Attack

**The Problem:**
```solidity
//  VULNERABLE: External call without gas limits
function settleContract(Order calldata order, uint tokenId) public {

    
    // Vulnerable: Bull can consume all gas in onERC721Received
    IERC721(order.collection).safeTransferFrom(bear, bull, tokenId);
    
}
```

**The Solution:**
```solidity
//  SECURE: Handle malicious recipients gracefully
function settleContract(Order calldata order, uint tokenId) public nonReentrant {
  
    
    // Try transfer with limited gas or use try/catch
    try IERC721(order.collection).safeTransferFrom(bear, bull, tokenId) {
        // Success path
    } catch {
        // Fallback: Transfer to contract for later withdrawal
        IERC721(order.collection).safeTransferFrom(bear, address(this), tokenId);
        withdrawableTokens[bull][order.collection] = tokenId;
    }
    

}
```

---
##  Best Practices Checklist

### Before Optimization
- [ ] Complete security audit
- [ ] Comprehensive test coverage
- [ ] Gas profiling to identify bottlenecks
- [ ] Benchmark current performance

### During Optimization
- [ ] Preserve all security invariants
- [ ] Maintain code readability
- [ ] Document all assembly usage
- [ ] Test edge cases thoroughly

### Storage Optimization
- [ ] Pack structs efficiently
- [ ] Use appropriate variable sizes
- [ ] Cache storage reads in loops
- [ ] Use constants/immutable when possible

### Function Optimization
- [ ] Choose correct visibility modifiers
- [ ] Use custom errors over strings
- [ ] Optimize parameter types (calldata vs memory)
- [ ] Add payable when safe

### Loop Optimization
- [ ] Cache array lengths
- [ ] Use unchecked arithmetic safely
- [ ] Avoid expensive operations in loops
- [ ] Consider loop unrolling for small iterations

### After Optimization
- [ ] Regression testing
- [ ] Gas benchmark comparison
- [ ] Security review of changes
- [ ] Update documentation

---
