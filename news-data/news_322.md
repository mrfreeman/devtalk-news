Cloudflare's new R2 Standard storage rate took effect on January 1 for customers starting or restarting a pay-as-you-go subscription. As set out in the Cloudflare developer changelog, the rate rose from 1.5 to 1.85 US cents per GB-month. Pay-as-you-go subscriptions already active before January 1 switch on March 15, 2027. Customers on a contract keep their contract rates until renewal.

The roughly 23 percent increase applies to the Standard storage line on the bill. Cloudflare says the existing operation rates and the Infrequent Access storage rate stay in place, and egress remains free. At 20,000 billable GB-months, the Standard storage charge rises from USD 300 to USD 370 for a full month at the new rate. That subtotal excludes request charges.

For a team that keeps build artifacts across several R2 accounts, the rollout dates matter as much as the total bytes stored. Apply the rate by subscription when forecasting costs. Before shortening retention, estimate how much billable storage comes from artifacts that can expire under the current policy. That gives the team a basis for deciding whether the savings justify changing how long older releases remain available.

https://developers.cloudflare.com/changelog/post/2026-12-08-r2-pricing-update/
