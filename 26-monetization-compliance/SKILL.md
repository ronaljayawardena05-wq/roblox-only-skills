---
name: roblox-monetization-compliance
description: Implement Roblox purchases and offers with server receipt handling, clear value, and current policy review.
---

# Monetization and Compliance

## Workflow
1. Identify purchase type, player-visible value, eligibility, repeatability, refund/restore behavior, and exact product configured in the project.
2. Read actual product configuration and current Creator Hub policy. Never invent a price, product ID, odds, platform fee, or eligibility rule.
3. Keep purchase fulfillment on the server. For developer products, process receipts through the platform's receipt callback and make grants idempotent; do not grant from a client prompt-finished signal alone.
4. For passes or entitlements, check ownership through the approved server flow and handle delayed or failed checks without granting unverified benefits.
5. Show clear contents and outcome before purchase. For randomized paid items, verify current disclosure, age, regional, and policy requirements before implementation.
6. Test cancelled, repeated, delayed, failed, and successful purchase paths in the supported test setup. Confirm saved grant and UI state agree.

## Approval boundary
Do not create, price, upload, publish, or enable a monetized product without Ronal's explicit approval. Keep player choice clear and avoid manipulative urgency or deceptive value claims.

## When to use / when not to use
Use for game passes, developer products, bundles, cosmetics, subscriptions, private servers, shop offers, pricing, receipt fulfillment, paid random items, or purchase-policy review. Do not add monetization until the free core loop works; do not design purchases to repair an intentionally worsened free path; do not infer conversion/revenue from visible catalog listings.

## Ordered monetization procedure
1. **Inspect exact product state.** Read current Creator Hub product config, ownership checks, receipt handler, economy, audience/maturity, and UI. Use real product IDs/prices only. Ask Ronal before creating/changing a product, price, prompt, or public configuration.
2. **Describe player value.** Write what it does, duration, stacking, limits, refund/restore behavior, and what remains after an event. Check that the offer matches actual shipped content.
3. **Protect free play.** Keep the core verb and fun progression available at a reasonable free pace. Do not introduce chores, storage limits, artificial waits, fear, fake stock, shaming, or forced purchase prompts to sell relief. Offers open only after the player chooses them.
4. **Choose product type.** Pass/entitlement is durable ownership; developer product is repeatable consumable/receipt; subscription/private server has recurring terms. Define server entitlement check and recovery for each before UI is built.
5. **Fulfill server-side.** Developer products use one `MarketplaceService.ProcessReceipt` handler. Record `PurchaseId` and grant in the same durable profile write; acknowledge only after confirmed save. On profile/save failure return `NotProcessedYet`. Never grant from client prompt completion alone.
6. **Make all grant paths idempotent.** Deduplicate purchase receipts, event claims, gifts, trades, and retries. Revalidate item ownership and balance at commit time. For trading lock offered items, require both players to confirm the exact final offer, then revalidate before atomic commit.
7. **Check randomized monetization.** If Robux or currency purchasable with Robux buys random outcomes/better odds, inspect current paid-random-item rules. Source requires actual odds/outcomes and modifiers shown and player restrictions applied via `PolicyService`; no “nothing” outcome per the source economy guidance. Recheck policy now rather than relying on dated notes.
8. **Implement clear UI.** Show contents and effect before purchase. The confirmation result is server-owned. Use actual live price from Roblox in copy/UI; never hard-code guessed price or promise value.
9. **Test bad paths.** Cancel, repeated receipt, delayed receipt, player leave during purchase, save failure, existing ownership, restricted player, duplicate gift, and rejoin after grant. Test in safe dev place only.
10. **Measure without overclaiming.** Log purchase funnel and economy source/sink. A listed offer proves only that offer exists, not that it sold. Do not promise revenue or retention or state another game’s undisclosed sales.

## Purchase prompt client/server split
```luau
-- LocalScript: request prompt only after player chooses the offer
MarketplaceService:PromptProductPurchase(player, productId)
```
This call presents a prompt; it does not award the product. In a LocalScript the player is `Players.LocalPlayer`. On the server, process the receipt once:
```luau
--!strict
local MarketplaceService = game:GetService("MarketplaceService")
local Players = game:GetService("Players")
local ProfileService = require(game.ServerScriptService.Services.ProfileService)
MarketplaceService.ProcessReceipt = function(receiptInfo)
	local player = Players:GetPlayerByUserId(receiptInfo.PlayerId)
	if not player then return Enum.ProductPurchaseDecision.NotProcessedYet end
	local ok = ProfileService:grantReceiptAsync(player, receiptInfo.PurchaseId, receiptInfo.ProductId)
	if not ok then return Enum.ProductPurchaseDecision.NotProcessedYet end
	return Enum.ProductPurchaseDecision.PurchaseGranted
end
```
`grantReceiptAsync` must atomically deduplicate PurchaseId and persist grant before returning true. There must be exactly one assignment to ProcessReceipt. Replace profile/service names with the project implementation; do not claim this excerpt is complete data logic.

## Policy/offer review
Source monetization notes: permanent power should remain earnable; event items should not erase ownership when event ends; false scarcity and timers are prohibited design patterns; product copy must state effect/duration/stacking; randomized paid outcomes require special odds/regional treatment. Exact requirements, age/region restrictions, and terminology can change; verify current Creator Hub/Community Standards and `PolicyService` response at development and launch.

## Pitfalls
| Symptom | Cause | Fix |
|---|---|---|
| Player pays but gets nothing | Receipt acknowledged before durable save | Persist grant + PurchaseId together; return NotProcessedYet until confirmed |
| Player receives product twice | Receipt retry not idempotent | Deduplicate PurchaseId in same profile transaction |
| Pass works only in UI | Client state is treated as ownership | Server checks entitlement and sends confirmed result |
| Shop creates unfair pressure | Fake stock, forced prompt, or punitive free path | Remove pressure; open offer only on intentional tap |
| Paid odds display wrong | UI and server use different modifiers/outcome lists | Build both from same player-filtered effective table |
| Product has guessed ID/price | Agent assumed configuration | Read actual Creator Hub state and record it; mark missing values `UNVERIFIED` |
| Trade duplicates items | Items not locked/revalidated at commit | Server-owned trade session, lock, both confirmations, atomic final ownership check |

## Before you finish
- [ ] Offer and price are actual approved product configuration.
- [ ] Core experience remains fun without paying; copy states real effect.
- [ ] Receipt/entitlement and grants are server-authoritative and idempotent.
- [ ] Paid randomness, age/region, and current policy are verified.
- [ ] Cancel/retry/leave/save failure paths were tested in dev; no public action without OK.

## Source files used
Adapted from `roblox-monetisation-liveops/SKILL.md` and its `references/implementation.md`, `pricing.md`, `monetisation.md`, and `evidence.md`; `roblox-player-data/SKILL.md`; `roblox-purchase-check/SKILL.md`; and `roblox-monetization-compliance/SKILL.md`. Source live-market evidence is dated and not treated as current pricing. Source location: `Roblox-AAA-Ultimate/skills`.
