---
name: product-scout
version: 1.0.0
description: Find and screen product opportunities using segments, market demand, competitors, and reviews; use when the user wants to find a new product.
---

# Product Scout — Free

## Activate when
- The user wants new product ideas or wants to screen a list of candidates.

## Do not activate when
- A candidate has already passed screening and needs investment due diligence: hand off to Sourcing CFO in Pro.
- CTR/ads analysis of the Top 10 competitors is needed: that belongs to Competitor Ads CTR Intelligence in Pro Level 2.

## Required inputs
- Category, target market, intended sales channel, and time window.
- Price/budget/legal constraints, if the user has already set them.

## Workflow
1. Define the segment/beachhead: the buyer, the buying situation, the pain point, willingness to pay, and the reason to choose a new product.
2. Collect target-market demand evidence for the last 30/90 days; keep it separate from 1688 supply and cumulative sales.
3. Examine competitors already selling, their prices and positioning, and recurring weaknesses in 1–3 star reviews.
4. Score preliminary screening, labeling every metric MEASURED/ESTIMATED/UNVERIFIED.
5. Rank the candidates and stop at the gate for choosing which SKU to take deeper.
6. For the chosen candidate, hand off immediately to `supplier-search-ranking` to find suppliers on 1688 + Alibaba, rank the Top 5, and write the Top 1 Action Note.

## Required output
- A candidate table with segment, demand evidence, competitors, pain points, provisional score, and missing data.
- The strongest conclusion at this stage is `SHORTLIST` or `NEEDS VERIFICATION` — never a final investment GO.

## Critical errors
- Fabricating sales figures/sources; confusing supply with demand; using cumulative sales as monthly demand; auto-running the CFO/Dealer/Sales/RevOps chain when the user only asked for ideas.
