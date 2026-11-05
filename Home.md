# VELORA · VIVIA · WORKBRIDGE

### Wellbeing • Home • Opportunity

Welcome to our connected community for wellness, rental services, and career opportunities.

This page brings our service portals, project resources, and development information together in one place.

## Explore Our Platforms

| Platform | Focus | Access |
|---|---|---|
| **VELORA BY SJ** | Wellness, self-care, and service information | [Open VELORA](https://velorabysj.zite.so/) |
| **VIVIA** | Rental services, property information, and applications | [Open VIVIA](https://viviarentalhomes.zite.so/) |
| **WORKBRIDGE** | Job opportunities and applications | [Open WORKBRIDGE](https://workbridge.zite.so/) |

## Main Website

**[Visit VELORA–WORKBRIDGE](https://withkoji.netlify.app)**

Use the service portals above to continue with bookings, rental inquiries, or job applications.

## VELORA — Wellness & Self-Care

Discover experiences designed around relaxation, personal care, and everyday wellbeing.

- Explore wellness and bodywork services.
- Find facial care and skincare information.
- Review available booking options and service policies.
- Discover self-care and gifting opportunities.

**[Explore VELORA BY SJ](https://velorabysj.zite.so/)**

*CLEANSE • REFRESH • HYDRATE • GLOW*

## VIVIA — Rental Services

Find a starting point for rental inquiries and housing applications.

- Explore available property information.
- Review listing details and application instructions.
- Submit inquiries through the rental portal.
- Follow the instructions provided for your selected property.

Availability, pricing, eligibility, and lease terms must be confirmed for each listing.

**[Explore VIVIA Rentals](https://viviarentalhomes.zite.so/)**

## WORKBRIDGE — Career Opportunities

Connect with opportunities and take the next step in your career.

- Explore job opportunities.
- Review role requirements and application instructions.
- Submit applications through the appropriate portal.
- Access available training and assignment information.

Applicants should verify employer identity, job conditions, and remote-work eligibility before sharing sensitive information.

**[Explore WORKBRIDGE](https://workbridge.zite.so/)**

## Getting Started

1. Choose the platform that matches your needs.
2. Review the service, property, or opportunity details.
3. Follow the instructions in that platform.
4. Keep your confirmation or application reference.
5. Return to the same portal for updates and next steps.

## Project Resources

| Resource | Link |
|---|---|
| Repository | [Browse source code](https://github.com/VELORA-WORKBRIDGE/velora-workbridge) |
| README | [Read the project overview](https://github.com/VELORA-WORKBRIDGE/velora-workbridge#readme) |
| Core tracker | [View issue #4](https://github.com/VELORA-WORKBRIDGE/velora-workbridge/issues/4) |
| Issues | [Report a problem or request a feature](https://github.com/VELORA-WORKBRIDGE/velora-workbridge/issues) |
| Pull requests | [Review proposed changes](https://github.com/VELORA-WORKBRIDGE/velora-workbridge/pulls) |
| Releases | [View published releases](https://github.com/VELORA-WORKBRIDGE/velora-workbridge/releases) |

## Integration & Development Status

The project brings the three brands together through a shared hub and links to their service portals.

Shared records, automated cross-platform updates, and payment-driven fulfillment require separate implementation and verification.

### Development Priorities

- Define shared record identifiers and ownership.
- Confirm connector access and permissions.
- Protect customer, tenant, and applicant information.
- Validate payment events and duplicate handling.
- Improve mobile, desktop, and keyboard accessibility.
- Develop consistent English and Spanish experiences.
- Document deployment, monitoring, and recovery procedures.

## Stripe Webhook Planning

**Status: Deployment and validation pending.**

Proposed Netlify function endpoint:

`https://withkoji.netlify.app/.netlify/functions/stripe-webhook`

This is a proposed route. Adding it to this page does not create or deploy the function.

Before enabling a Stripe event destination:

- [ ] Deploy the webhook receiver.
- [ ] Configure secrets securely.
- [ ] Verify Stripe signatures.
- [ ] Confirm duplicate deliveries cannot repeat actions.
- [ ] Confirm unpaid events cannot trigger fulfillment.
- [ ] Test successful and canceled Checkout redirects.
- [ ] Confirm sandbox receivers reject live-mode events.
- [ ] Record end-to-end acceptance evidence.

A Checkout redirect alone must not confirm a payment or booking.

## Privacy & Security

- Never publish API keys, passwords, or signing secrets.
- Keep payment credentials in secure environment settings.
- Do not post customer, tenant, or applicant records in GitHub issues.
- Use only the information necessary for the requested service.
- Review permissions before connecting an external platform.

## Report an Issue

When reporting a problem, include:

- The platform or page affected.
- What you expected to happen.
- What actually happened.
- Steps to reproduce the problem.
- Your device and browser.
- A screenshot with personal information removed.

**[Open the issue tracker](https://github.com/VELORA-WORKBRIDGE/velora-workbridge/issues)**

## Contributing

1. Create a branch for your change.
2. Keep the change focused and documented.
3. Run the relevant checks.
4. Open a pull request.
5. Resolve review feedback before merging.

## Stay Connected

[Follow VELORA–WORKBRIDGE on TikTok](https://www.tiktok.com/@velora.workbridge)

---

**VELORA · VIVIA · WORKBRIDGE**

Supporting wellbeing, helping people find home, and connecting them with opportunity.