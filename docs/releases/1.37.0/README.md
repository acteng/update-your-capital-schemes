---
colorlinks: true
fontfamily: sourcesanspro
fontfamilyoptions: default
---

# 1.37.0 Release notes

## Splitting funding card into funding and spend cards

Historically, ATE has associated only one funding programme with one capital scheme however we know that authorities often
use multiple different pots to fund delivery. To allow us to better reflect where authorities use a mixture of funding
to deliver a capital scheme we need to create more space on the scheme page for different funding pots to be shown.

Therefore, the funding card has been split into two cards: one for funding which creates the space for any additional
funding to be shown; and the spend card which shows the total funding allocation, the spend to date and the allocation
still to spend.


| Before                                          | After                                                     |
|-------------------------------------------------|-----------------------------------------------------------|
| ![Funding card before](funding-card-before.png) | ![Funding and spend cards after.](funding-card-after.png) |

## Moving funding programme into funding card

This change also moves the funding programme information from the overview card into the funding card (shown above).

| Before                                             | After                                            |
|----------------------------------------------------|--------------------------------------------------|
| ![Overview card before.](overview-card-before.png) | ![Overview card after.](overview-card-after.png) |


It also means the funding programme has been removed from the schemes page table because there is no longer a single 
funding programme that can be associated with a capital scheme.

| Before                                            | After                                           |
|---------------------------------------------------|-------------------------------------------------|
| ![Schemes table before.](schemes-list-before.png) | ![Schemes table after.](schemes-list-after.png) |

