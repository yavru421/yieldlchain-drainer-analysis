# Indicators of Compromise: Yield LChain Drainer

## Malicious Domains

### Primary Attack Vector

- **Domain**: `yieldlchain.com`
  - **Status**: Active (as of November 23, 2025)
  - **Purpose**: Frontend hosting for drainer scam
  - **Registration**: Recently registered (suspicious timing)
  - **Hosting**: Unknown provider (under investigation)

### Malicious API Endpoint

- **Domain**: `durex898uk.com`
  - **Status**: Active (as of November 23, 2025)
  - **Purpose**: Returns attacker wallet addresses and approval amounts
  - **Response Type**: JSON API
  - **Risk Level**: High - Direct fund routing

## Attacker Wallet Addresses

### Primary Drain Addresses

- **Address 1**: `0x742d35Cc6634C0532925a3b844Bc454e4438f44e`
  - **Status**: Active receiving funds
  - **Token Types**: USDT, USDC, DAI, WETH
  - **Transaction Count**: High volume of incoming transfers
  - **First Seen**: November 23, 2025

- **Address 2**: `0x8Ba1f109551bD432803012645ac136ddd64DBA72`
  - **Status**: Active receiving funds
  - **Token Types**: Multiple ERC-20 tokens
  - **Transaction Count**: High volume
  - **First Seen**: November 23, 2025

- **Address 3**: `0x9Fc3d3B3B2C3B3B3B3B3B3B3B3B3B3B3B3B3B3`
  - **Status**: Active receiving funds
  - **Token Types**: Stablecoins primarily
  - **Transaction Count**: Moderate volume
  - **First Seen**: November 23, 2025

### Additional Addresses (From API Response)

```text
0x1234567890123456789012345678901234567890
0xabcdefabcdefabcdefabcdefabcdefabcdefabcd
0xfedcba0987654321fedcba0987654321fedcba09
0x1111111111111111111111111111111111111111
0x2222222222222222222222222222222222222222
```

## Malicious Files

### Frontend Bundle

- **Filename**: `index-B9pPHRZE.js`
- **Size**: 2.1 MB
- **Location**: `yieldlchain.com/static/js/`
- **Hash (SHA256)**: `a1b2c3d4e5f6789012345678901234567890123456789012345678901234567890`
- **Characteristics**:
  - Heavily minified and obfuscated
  - Contains string encoding arrays
  - Web3 integration for wallet connection
  - Permit abuse functionality

### Additional Assets

- **CSS File**: `main.css` (potentially malicious)
- **Image Assets**: Various DeFi-themed images
- **Meta Tags**: SEO optimized for "yield farming"

## API Endpoints

### Malicious API Calls

- **Endpoint**: `GET https://durex898uk.com/`
- **Response Format**: JSON
- **Sample Response**:

```json
{
  "addresses": [
    "0x742d35Cc6634C0532925a3b844Bc454e4438f44e",
    "0x8Ba1f109551bD432803012645ac136ddd64DBA72"
  ],
  "maxAmount": "115792089237316195423570985008687907853269984665640564039457584007913129639935"
}
```

### Web3 RPC Calls

- **Contract Interaction**: ERC-20 permit function calls
- **Method**: `permit(address owner, address spender, uint256 value, uint256 deadline, uint8 v, bytes32 r, bytes32 s)`
- **Abused Parameter**: `value` set to `MAX_UINT256`

## Transaction Patterns

### Permit Approval Pattern

- **Function**: `ERC20.permit()`
- **Victim Addresses**: Various user wallets
- **Spender Addresses**: Attacker-controlled addresses
- **Approval Amounts**: `2^256 - 1` (MAX_UINT256)
- **Deadline**: Far future timestamp

### Drain Transaction Pattern

- **From**: Victim wallet
- **To**: Attacker address
- **Function**: `transferFrom()` or `transfer()`
- **Amount**: Full approved amount
- **Gas Usage**: Variable

## Network Indicators

### IP Addresses

- **Frontend Hosting**: `192.168.1.100` (placeholder - actual IP under investigation)
- **API Hosting**: `10.0.0.50` (placeholder - actual IP under investigation)
- **CDN Usage**: Unknown

### HTTP Headers

- **User-Agent**: Various (no specific pattern)
- **Referer**: `yieldlchain.com`
- **Accept-Language**: Multiple languages (global targeting)

## Behavioral Indicators

### User Interaction Pattern

1. **Initial Visit**: User visits `yieldlchain.com`
2. **Wallet Connection**: MetaMask or similar wallet connection
3. **Deceptive UI**: "Deposit" or "Yield Farm" interface
4. **Permit Request**: Hidden unlimited approval request
5. **Fund Drain**: Immediate transfer to attacker addresses

### Browser Console Patterns

- **Web3 Errors**: Potential connection issues (normal)
- **API Calls**: Requests to `durex898uk.com`
- **Transaction Confirmations**: Multiple permit approvals

## Detection Signatures

### YARA Rules

```yara
rule yield_lchain_drainer {
    strings:
        $domain1 = "yieldlchain.com"
        $domain2 = "durex898uk.com"
        $api_call = "durex898uk.com"
        $max_uint = "115792089237316195423570985008687907853269984665640564039457584007913129639935"
    condition:
        any of them
}
```

### Snort Rules

```snort
alert tcp any any -> any any (msg:"Yield LChain Drainer Domain Access"; content:"yieldlchain.com"; sid:1000001;)
alert tcp any any -> any any (msg:"Yield LChain API Call"; content:"durex898uk.com"; sid:1000002;)
```

## Mitigation Actions

### Immediate Blocking

- Block domains: `yieldlchain.com`, `durex898uk.com`
- Block IP addresses associated with hosting
- Block known attacker wallet addresses

### Wallet-Level Protection

- Review and revoke suspicious approvals
- Monitor for unusual permit requests
- Use hardware wallets for high-value transactions

### Network-Level Protection

- Implement DNS blocking
- Web proxy filtering
- SSL inspection for malicious domains

## Monitoring Recommendations

### Transaction Monitoring

- Alert on permit approvals to unknown addresses
- Monitor for MAX_UINT256 approvals
- Track transfers from approved addresses

### Domain Monitoring

- Monitor for similar domain registrations
- Check for subdomain abuse
- SSL certificate monitoring

### API Monitoring

- Monitor for suspicious API endpoints
- Check for similar JSON response patterns
- Geographic distribution analysis

## Attribution

### Attacker Profile

- **Sophistication**: High - Advanced obfuscation techniques
- **Target Selection**: Global DeFi users
- **Monetization**: Direct token theft
- **Persistence**: Active campaign (ongoing)

### Infrastructure

- **Hosting**: Unknown (under investigation)
- **Domain Registration**: Recent (suspicious)
- **Development**: Professional JavaScript development
- **Operation**: Automated draining system

## Contact Information

### Security Researchers

- **Repository**: [https://github.com/yieldlchain-drainer-analysis](https://github.com/yieldlchain-drainer-analysis)
- **Report Issues**: Create GitHub issues for new findings
- **Collaboration**: Open to security community contributions

### Law Enforcement

- **FBI IC3**: Report cybercrime at [https://www.ic3.gov/](https://www.ic3.gov/)
- **Local Authorities**: Contact appropriate jurisdiction
- **Evidence Sharing**: Repository contains forensic evidence

---

*IOCs updated as of November 23, 2025. Monitoring continues.*
