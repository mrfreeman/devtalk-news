Cloudflare and RIPE NCC published a BGP analysis on December 18 of an RPKI incident that occurred on November 18. The distinction matters: this is a fresh post-mortem, not a new outage. Its value for network engineers is a measured view of how a trust-anchor timing error propagated into route visibility, reachability and control-plane load.

The RIPE NCC renewal certificate entered publication up to 15 minutes before its Not Before timestamp. A validator that downloaded the certificate during that interval could not accept it. Because the trust anchor sits above the rest of the RIPE RPKI tree, affected validators temporarily lost the validated route-origin data beneath it.

The software mix influenced the blast radius. Cloudflare and RIPE focused on Routinator, the validator with the largest observed market share, which had not implemented RFC 10097 at the time. The second most widely used implementation, rpki-client, had included the relevant behavior since version 9.1, released in June 2024. RFC 10097 defines how a relying party can choose between an old certificate and a newly published certificate that is not valid yet.

When the RIPE validation data disappeared, routes that had been classified as Valid or Invalid moved to NotFound for affected networks. Those states have different operational meaning. Valid confirms that the origin and prefix length match a published authorization. Invalid means they conflict with one. NotFound means the validator has no applicable authorization, which can also happen for legitimate routes that have no ROA.

The route-collector data showed thousands of previously Invalid prefix and origin pairs becoming visible. Many were announced by the correct origin network but exceeded the maximum prefix length allowed by their ROA. This does not prove that every newly visible route carried malicious traffic, but it demonstrates that RPKI origin validation was actively suppressing misconfigurations and potential hijacks before the validator data vanished.

The opposite failure also appeared. Up to 85 previously Valid prefixes became invisible after moving to NotFound, indicating that an upstream network rejected the less certain state. Cloudflare and RIPE recommend accepting both Valid and NotFound routes. That fail-open policy preserves connectivity when a validator, repository or RPKI-to-Router session fails, while routes that remain explicitly Invalid can still be rejected.

The incident also produced BGP UPDATE volume far above surrounding hours. Some operators encode local RPKI state in BGP communities and propagate those attributes to external peers. When the state moved from Valid to NotFound and back, those community changes created route churn even though the underlying prefix and path did not need to change. The authors recommend following RFC 10102 and not exporting validation state in transitive attributes to external BGP neighbors.

For an operator, the practical response is wider than upgrading one validator. Confirm that every implementation follows RFC 10097, and consider running diverse validator software so one parsing or certificate-handling behavior does not determine the entire routing policy. Test what routers do when validated payloads disappear, when RPKI-to-Router sessions reset and when a route changes from Valid to NotFound.

Monitoring should cover both security and stability signals. Alert on sudden changes in the number of validated payloads, the age of repository data, validator disagreement, route-state transitions and unusual BGP UPDATE volume. A validation dashboard that stays green while route reachability changes is not enough.

A controlled exercise can expose dangerous policy before the next repository incident. Withdraw one validator from a lab or limited routing domain, verify that Valid and NotFound routes remain reachable, confirm that Invalid handling stays intentional, and check that internal state tags do not escape to external peers. That is an engineering recommendation derived from the post-mortem, not a claim that every network needs the same topology.

The central lesson is that RPKI is now part of routing availability as well as routing security. Strictly rejecting uncertainty can turn a validation-system fault into a customer outage, while exporting local validation metadata can amplify it into unnecessary global churn. Resilient deployment needs protocol-correct validators, diversity, fail-open treatment of NotFound and careful boundaries around routing attributes.

https://blog.cloudflare.com/bgp-during-rpki-outage
