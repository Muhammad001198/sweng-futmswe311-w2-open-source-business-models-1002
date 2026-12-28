# Business Model Blueprint: FUTMinna Campus Transit

## 1. Project overview
FUTMinna Campus Transit (`futminna-campus-transit-oss`) is a proposed open-source campus shuttle tracking API and mobile client, starting at FUT Minna and designed for other Nigerian universities. Students see bus locations and estimated arrival times, and transport officers manage routes.

## 2. Model A: Open-Core
The basic product is free and open source. Advanced features, such as analytics or payment integration, are sold under a proprietary license.

**Advantages**
- Anyone can use and study the core for free.
- Paid features give clear license income.
- Universities can host it on their own servers.

**Disadvantages**
- The community may feel useful features are locked away.
- Contributors may dislike helping a partly closed product.
- Two codebases must be maintained.
- Each university needs its own technical staff to run the system.

## 3. Model B: Managed SaaS
All the software is open source. The team hosts and maintains it, and universities pay a subscription for hosting, maintenance, support and customization.

**Advantages**
- No servers or specialist staff are needed by the university.
- Updates, backups and security are handled centrally.
- All features stay open, which builds trust.
- Subscriptions give recurring income.

**Disadvantages**
- The provider pays hosting and support costs.
- It depends on internet access and reliable servers.
- Universities must trust the provider with student data.
- Competitors can host the same code.

## 4. Comparison
| Criterion | Open-Core | Managed SaaS |
|---|---|---|
| What is paid for | Extra features | Service |
| Code openness | Partly open | Fully open |
| University IT workload | High if self-hosted | Low |
| Upfront cost | Servers and licenses | Usually low |
| Recurring income | From license renewals | From subscriptions |
| Community trust | At risk | Strong |
| Main risk | Splitting the community | Hosting costs and downtime |

## 5. Suitability for Nigerian universities
- **Budgets:** A subscription spreads cost over time and avoids buying servers.
- **Power and internet:** Local servers need steady electricity. Hosted servers reduce this burden, but users still need internet, so the app should be lightweight and work on low-cost phones.
- **Technical staff:** Not every university has staff free to run another system.
- **Procurement:** Public institutions may need approval processes, so a free pilot and yearly billing are helpful.
- **Data protection:** The provider must comply with the Nigeria Data Protection Act 2023.

## 6. Recommendation: Managed SaaS
FUTMinna Campus Transit should use **Managed SaaS** because:
1. It reduces the need for university servers and IT staff.
2. Every feature stays open, so contributors are not working for a closed product.
3. Universities can leave the service and self-host, which avoids vendor lock-in.
4. Income is tied to real service: uptime, support and training.

To manage its weaknesses, FUTMinna Campus Transit will cache the last known bus location for poor networks (clearly showing its age), back up data daily, encrypt data, and collect only necessary information.

## 7. Revenue and sustainability
**Revenue sources**
- Annual subscriptions, priced by number of buses and users.
- One-time setup and staff training fees.
- Paid customization, with general improvements shared back to the open project.
- Priority support plans.
- Sponsorships and grants.

**Sustainability plan**
1. Pilot with one university and collect feedback.
2. Charge enough to cover hosting, support and development.
3. Keep a reserve fund for slow payment periods.
4. Train student contributors so knowledge is not held by one person.
5. Publish a public roadmap.
6. Expand to more institutions once the pilot is stable.

## 8. Intellectual property and community trust
- **License:** GNU AGPL-3.0. Anyone who modifies the software and offers it to users over a network must offer those users the source code. This discourages closed hosted copies, although competitors may still host it openly.
- **Trademark:** Register the FUTMinna Campus Transit name and logo, with the university's permission to use its name, so others cannot pretend to be the official service.
- **Contributor rights:** Contributors keep their copyright and sign off using the Developer Certificate of Origin.
- **Secrets and data:** Code is public, but passwords, keys and student data are never published. Universities own their data and can export it.
- **Transparency:** Features will not be moved behind a paywall, and major decisions are discussed openly.

### Dual licensing (considered)
A commercial license could also be sold to organisations that do not want to follow the AGPL. We are not starting with this, because it requires the project to hold enough rights from every contributor, which the Developer Certificate of Origin alone does not give. This could discourage contributors.

## 9. Conclusion
Managed SaaS earns money from reliable service instead of restricting code. This suits Nigerian universities and protects community trust.
