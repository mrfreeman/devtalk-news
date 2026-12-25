AWS opened its London region to EC2 M8a on December 24, according to AWS What's New. The general-purpose family uses fifth-generation AMD EPYC processors and comes in ten virtualized sizes and two bare-metal sizes. AWS lists On-Demand and Spot purchasing and Savings Plans for the family. The M8a specification lists EBS-only storage across the range.

For a JVM service already running on M7a in London, start with a small M8a canary in the same region. Keep the vCPU count, memory, JVM settings and EBS configuration consistent so that a change in storage or heap size does not distort the comparison. Send both pools comparable traffic and measure how many requests each can finish within the same p99 latency target.

Use the London rate for each instance to calculate cost per million successful requests at that target. A faster machine only reduces fleet cost if the extra throughput lets you do the same work with fewer instance-hours. Check that the size is offered in each Availability Zone your deployment uses before changing the fleet configuration.

https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ec2-m8a-europe-london/
