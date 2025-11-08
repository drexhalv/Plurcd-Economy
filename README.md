# PlurcdEconomy Plugin

**Authors:** PsVanD, Dyor, Reiz  
**Version:** 1.0.0  
**API Version:** 1.19+

A comprehensive Minecraft economy plugin with cryptocurrency support, voucher system, and detailed statistics tracking. Fully integrated with Vault for maximum compatibility.

## Features

### 💰 Core Economy System
- **Balance Management** - Track player money with precision
- **Money Transfer** - Send money between players with `/pay`
- **Vault Integration** - Full compatibility with other economy plugins
- **Money Supply Tracking** - Monitor total server economy

### 🪙 Cryptocurrency System
- **PLRC Crypto** - Built-in cryptocurrency with dynamic pricing
- **Buy/Sell** - Trade between regular money and crypto
- **Crypto Transfers** - Send crypto to other players
- **Crypto Supply** - Separate supply tracking for cryptocurrency
- **Price Management** - Admin-controlled crypto pricing

### 🎫 Voucher System
- **Create Vouchers** - Convert money/crypto into redeemable codes
- **Redeem Vouchers** - Cash in vouchers for money or crypto
- **Physical Items** - Vouchers are given as in-game paper items
- **Secure Codes** - 12-character unique codes (e.g., ABCD-1234-EFGH)
- **One-Time Use** - Vouchers can only be redeemed once

### 🏆 Leaderboard
- **Rich Player Rankings** - See who has the most money
- **Crypto Rankings** - Separate leaderboard for cryptocurrency
- **Customizable Size** - Show top 1-50 players
- **Medals** - Special display for top 3 positions

### 📊 Statistics (Admin Only)
- **Transaction Tracking** - Monitor all economic activity
- **Money Usage** - See how money flows through the economy
- **Transaction Types** - Breakdown by add, remove, transfer, etc.
- **Supply Metrics** - Track total money and crypto in circulation

## Commands

### User Commands

| Command | Description | Usage |
|---------|-------------|-------|
| `/balance` | Check your balance | `/balance [player]` |
| `/bal` | Alias for balance | `/bal [player]` |
| `/pay` | Send money to player | `/pay <player> <amount>` |
| `/leaderboard` | View rich players | `/leaderboard [amount]` |
| `/baltop` | Alias for leaderboard | `/baltop [crypto] [amount]` |
| `/voucher create` | Create a voucher | `/voucher create <amount> <money\|crypto>` |
| `/voucher redeem` | Redeem a voucher | `/voucher redeem <code>` |
| `/voucher info` | View voucher info | `/voucher info <code>` |
| `/crypto balance` | Check crypto balance | `/crypto balance [player]` |
| `/crypto buy` | Buy cryptocurrency | `/crypto buy <amount>` |
| `/crypto sell` | Sell cryptocurrency | `/crypto sell <amount>` |
| `/crypto send` | Send crypto to player | `/crypto send <player> <amount>` |
| `/crypto price` | Check crypto price | `/crypto price` |

### Admin Commands

| Command | Description | Usage |
|---------|-------------|-------|
| `/eco give` | Give money/crypto | `/eco give <player> <amount> [money\|crypto]` |
| `/eco take` | Take money/crypto | `/eco take <player> <amount> [money\|crypto]` |
| `/eco set` | Set balance | `/eco set <player> <amount> [money\|crypto]` |
| `/eco reset` | Reset balance | `/eco reset <player> [money\|crypto\|all]` |
| `/eco supply` | View/set money supply | `/eco supply [set <amount>]` |
| `/eco cryptosupply` | View/set crypto supply | `/eco cryptosupply [set <amount>]` |
| `/eco cryptoprice` | View/set crypto price | `/eco cryptoprice [set <price>]` |
| `/ecostats` | View statistics | `/ecostats` |

## Permissions

### User Permissions
- `plurcd.balance` - Check own balance (default: true)
- `plurcd.balance.others` - Check others' balances (default: op)
- `plurcd.pay` - Send money to players (default: true)
- `plurcd.leaderboard` - View leaderboard (default: true)
- `plurcd.voucher` - Use voucher commands (default: true)
- `plurcd.crypto` - Use crypto features (default: true)
- `plurcd.crypto.balance.others` - Check others' crypto (default: op)

### Admin Permissions
- `plurcd.admin` - Access all admin commands (default: op)

## Installation

1. **Requirements:**
   - Minecraft Server 1.19+ (Spigot/Paper)
   - Vault plugin installed

2. **Installation Steps:**
   - Download `PlurcdEconomy.jar`
   - Place in `/plugins` folder
   - Ensure Vault is installed
   - Restart server
   - Configure in `config.yml` if needed

3. **Building from Source:**
   ```bash
   git clone <repository>
   cd PlurcdEconomy
   mvn clean package
   ```
   JAR will be in `/target` folder

## Configuration

Edit `config.yml` in `/plugins/PlurcdEconomy/`:

```yaml
# Starting balance for new players
starting-balance: 1000.0

# Currency settings
currency-symbol: "$"
currency-name-singular: "Dollar"
currency-name-plural: "Dollars"

# Cryptocurrency settings
crypto-name: "PLRC"
crypto-starting-price: 10.0
crypto-symbol: "₽"

# Transaction limits
min-payment-amount: 0.01
max-payment-amount: 1000000.0

# Voucher limits
voucher-min-amount: 1.0
voucher-max-amount: 1000000.0

# Auto-save interval (seconds)
auto-save-interval: 300
```

## Data Storage

The plugin stores data in YAML files:
- `economy.yml` - Player money balances and money supply
- `crypto.yml` - Player crypto balances and crypto supply
- `statistics.yml` - Transaction statistics and usage data

All files are in `/plugins/PlurcdEconomy/`

## How It Works

### Economy Flow
1. **New players** start with the configured starting balance
2. **Transactions** automatically update money supply
3. **All operations** are tracked in statistics
4. **Data saves** automatically every 5 minutes

### Voucher System
1. Player uses `/voucher create 100 money`
2. $100 is **deducted** from their balance
3. Voucher code is generated (e.g., ABCD-1234-EFGH)
4. Physical paper item is given to player
5. Anyone can redeem with `/voucher redeem ABCD-1234-EFGH`
6. $100 is **added** to redeemer's balance
7. Voucher becomes invalid after redemption

### Cryptocurrency
1. Crypto has a **dynamic price** set by admins
2. Players **buy** crypto with regular money
3. Players can **trade** crypto between each other
4. Players **sell** crypto back for money
5. Separate supply tracking from regular money

## API Integration

PlurcdEconomy fully implements the Vault Economy API:

```java
// Get economy instance
Economy economy = getServer().getServicesManager().getRegistration(Economy.class).getProvider();

// Check balance
double balance = economy.getBalance(player);

// Deposit money
economy.depositPlayer(player, 100.0);

// Withdraw money
economy.withdrawPlayer(player, 50.0);
```

## Support & Issues

For support or to report issues:
1. Check the configuration is correct
2. Verify Vault is installed and working
3. Check console for error messages
4. Review the commands and permissions

## Future Updates

Planned features:
- MySQL/SQLite database support
- Transaction history per player
- Bank accounts system
- Interest rates
- Salary/rewards system
- Shop integration

## Credits

**Developers:**
- PsVanD - Lead Developer
- Dyor - Core Systems
- Reiz - Features & Testing

**Dependencies:**
- Vault API by MilkBowl
- Spigot/Bukkit API

## License

This plugin is provided as-is for use on Minecraft servers. Please respect the work of the developers.

---

**Version:** 1.0.0  
**Last Updated:** 2024  
**Tested On:** Minecraft 1.19.4, 1.20.x
