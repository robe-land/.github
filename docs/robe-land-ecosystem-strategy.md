# Robe Land ecosystem strategy

**Status:** Strategic direction; current commitments are identified below.

## Purpose and direction

Robe Land is an emerging software ecosystem focused on practical,
user-centered products that solve real-world problems. Its long-term vision
draws inspiration from the Apache Software Foundation's portfolio of
independently valuable, complementary products and opportunities for external
open-source collaboration. This is inspiration for the ecosystem's direction,
not a decision to adopt Apache governance, licensing, or organizational
structure.

Products should own their architectures, delivery decisions, deployment
lifecycles, and user experiences. They may share appropriate standards,
consistent Robe Land identity, and proven reusable capabilities without
becoming one product or requiring a common repository, runtime, or deployment.
Keep product-specific choices with their owners; generalize shared
capabilities when delivery demonstrates their value.

Robe Engineer is the ecosystem's engineering-enablement home for reusable
engineering practices and governance capabilities. Its maturity and current
delivery obligations are defined in the
[engineering governance strategy](https://github.com/robe-land/robe-engineer/blob/develop/docs/engineering-governance-strategy.md).

## Strategic aspirations and current commitments

| Area | Strategic aspiration | Current commitment |
| --- | --- | --- |
| Product portfolio | Build complementary products that are independently valuable and address real user needs. | RobēGames is the first production delivery priority: a free recreational product with relatively low business risk and significant learning, audience-building, and strategic value. Free status does not mean risk-free or waive production-quality safeguards. |
| Open source | Most products are intended to be open source, with opportunities for external open-source collaboration. Selected products, including RobēGames, may remain proprietary. | RobēGames is intended to remain proprietary, subject to explicit reconciliation with the accepted [open-source licensing and intellectual property decision](https://github.com/robe-land/robe-engineer/blob/develop/docs/decisions/open-source-licensing-and-intellectual-property.md). This strategy does not grant a license or authorize a licensing or visibility change. |
| Product independence and reuse | Let products evolve with independent architectures and deployment lifecycles while sharing appropriate standards and proven reusable capabilities. | The [ecosystem architecture overview](https://github.com/robe-land/robe-engineer/blob/develop/docs/architecture/robe-land-ecosystem.md) and [organizational architecture and repository taxonomy](https://github.com/robe-land/robe-engineer/blob/develop/docs/decisions/organizational-architecture-and-repository-taxonomy.md) remain authoritative for logical relationships, ownership, and boundaries. Independence does not require separate repositories, processes, or deployments. |
| Ecosystem identity | Maintain a recognizable Robe Land identity across products while allowing each product to provide an independent, product-centered experience. | Consistent ecosystem identity and independent product experiences are guiding commitments. Existing logo, palette, and usage guidance are in the [Robe Land branding guide](../branding/README.md); this strategy does not duplicate or extend that guidance. Cross-product stewardship, product-level application, and approval remain for owners to resolve. |
| Engineering enablement | Mature reusable engineering practices and governance as the portfolio grows. | Robe Engineer supports the ecosystem through the progressive maturity phases below; its governance strategy, not this document, defines phase obligations and controls. |

## Maturity alignment

The ecosystem follows the same three maturity phases established by the
[engineering governance strategy](https://github.com/robe-land/robe-engineer/blob/develop/docs/engineering-governance-strategy.md):

1. **Disciplined, production-quality delivery.** Current focus: deliver
   RobēGames with product-appropriate production quality and risk controls.
2. **Repeatable software delivery.** Future direction: reuse practices and
   capabilities proven through delivery to make subsequent product delivery
   repeatable.
3. **Mature software ecosystem.** Long-term direction: support a portfolio
   of independently valuable products, shared capabilities, and external
   open-source collaboration where appropriate.

Only the obligations explicitly identified for the current phase in the
engineering governance strategy are current governance commitments. Later
phases are aspirations, not prerequisites for RobēGames or authorization to
implement new capabilities. The five governing principles—risk-proportionate
governance, production-quality by design, progressive maturity, learning
through delivery, and intentional reuse—are defined in that strategy and
apply here without restatement.

## Owner decisions and boundaries

- RobēGames is intended to remain proprietary, but its product-specific
  licensing and visibility must be explicitly reconciled with the accepted
  licensing and intellectual-property decision. That reconciliation remains
  open; no licensing or repository-visibility change is authorized by this
  strategy.
- The commitment to consistent ecosystem identity does not itself assign
  cross-product brand stewardship or product-specific approval. Owners must
  resolve those details while following the existing [branding guide](../branding/README.md).
- Future shared capabilities, external-contribution practices, and product
  boundaries require evidence and appropriate owner decisions. This strategy
  does not create a backlog, mandate implementation, or authorize product,
  infrastructure, governance, or licensing changes.

The [ecosystem architecture overview](https://github.com/robe-land/robe-engineer/blob/develop/docs/architecture/robe-land-ecosystem.md)
remains the canonical conceptual map of product and capability relationships.
Accepted decisions and product-owning documentation remain authoritative for
specific boundaries, rights, and implementation status.
