On December 31, AWS announced that Amazon Connect Customer now accepts agent proficiency scores from 0 through 10. The previous range was 1 through 5. Teams can use the wider scale to distinguish agents who share a skill but have different levels of experience. AWS says the change is available in every region that offers Connect Customer and that existing scores and routing criteria continue to work as configured.

An integration that validates scores locally may still reject values like 0 or 8 before a request reaches Connect. Check the validation in admin forms and in any provisioning code that writes agent profiles. Include an explicit zero and an omitted score in the tests, since zero is now a valid level and can be mistaken for an empty value by a truthiness check.

Also test what happens when nobody meets a higher threshold. For example, a support flow could look for an agent at level 7 or higher for 30 seconds, then accept level 5 or higher. AWS documents that a contact returns to standard queue routing if all steps expire. If level 5 needs to be a hard floor, test the final step with expiry disabled and confirm the contact stays queued when only a level 4 agent is available.

https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-connect-proficiency-0-to-10/
