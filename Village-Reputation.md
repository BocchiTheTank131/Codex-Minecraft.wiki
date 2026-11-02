# Village Reputation

> Reputation scale, tier thresholds, price discounts, and penalties.

## Reputation System Overview

Each village tracks your personal standing independently. The reputation score is clamped to a range of **-100 to +100**.

## Reputation Tiers & Price Adjustments

| Reputation Tier | Score Range | Barter Price Adjustment (Base Cost >= 8) | Status & Villager Reception |
|---|---|---|---|
| **Untrusted** | **< 0** | **+2 Items (Price Markup)** | Villagers distrust you; transactions carry a penalty. |
| **Neutral** | 0 to 19 | Standard Base Price | Default standing upon first discovering a village. |
| **Friendly** | 20 to 44 | **-1 Item (Discount)** | Friendly standing; small discounts on major goods. |
| **Trusted** | 45 to 74 | **-1 Item (Discount)** | Respected patron status. |
| **Honored** | **75 to 100** | **-2 Items (Maximum Discount)**| Hero of the village; best possible trading terms. |

*Note: Barter offers with a base cost below 8 items (e.g. 1 Gold → 4 Seeds) remain fixed and never drop below 1 item.*

## Modifying Reputation

### Gaining Standing
* **Completing Trades**: Grants +1 reputation (capped at 10 lifetime trade reputation per settlement).
* **Fulfilling Requests**: Grants **+8 reputation** per completed task on the Request Board.
* **Funding Public Works**: Grants **+12 reputation** upon completing a community project.

### Penalties & Loss of Standing
* **Attacking a Villager**: Inflicts an immediate attributable reputation penalty.
* **Slaying a Villager**: Severe penalty dropping standing toward Untrusted.
* **Damaging Completed Public Works**: Breaking paved road stones or market stall structures imposes localized reputation penalties.

## Related Pages

- [Trading Economy](Trading)
- [Village Requests & Projects](Village-Requests-and-Projects)
- [Villages](Villages)

← [Trading](Trading) • [Wiki Home](Home) • [Village Requests and Projects](Village-Requests-and-Projects) →



## Sources and scope

[src/Villages.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Villages.cpp) · [src/VillageBehavior.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/VillageBehavior.cpp) · [src/GameVillages.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/GameVillages.cpp).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
