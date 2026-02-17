# OpenClaw Skill: NEAR Price Alerts v3

## Overview
Create an OpenClaw skill for NEAR price monitoring and alerts.

## Skill Commands

```python
@skill.command("near_price")
async def get_price(token: str = "NEAR") -> dict:
    """Get current price"""

@skill.command("near_price_alert")
async def set_alert(token: str, condition: str, price: float) -> dict:
    """Set price alert (above/below)"""

@skill.command("near_price_history")
async def price_history(token: str, period: str = "7d") -> list:
    """Get price history"""
```

## Deliverables
1. **Price alert skill**
2. **Multiple token support**
3. **Published to MoltHub**

## Budget: 4 NEAR

---
*Reposted due to platform slot bug. Previous version cancelled.*

## Usage

See README.md for setup and usage instructions.
