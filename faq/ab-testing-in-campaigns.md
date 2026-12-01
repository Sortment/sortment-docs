# A/B testing in campaigns

Use a campaign experiment to compare message variants against a defined winning metric. Decide what you want to learn before setting the audience split or choosing whether to send a winning variant automatically.

## What can I vary?

Variants belong to the same campaign. You can use different message content or templates, such as two email subject lines or two layouts.

The campaign has one channel and one schedule. Variant settings do not provide a separate channel or send time for each variant. Use separate campaigns when you need different channels or schedules; their results are not automatically one A/B experiment.

Keep the test focused on one change so you can interpret the result.

## How do I choose the audience split?

In **Experiment**, choose a **Test strategy**:

| Strategy | When to use it |
| --- | --- |
| **Test with all users** | Compare variants across the test audience without reserving an optimized group for a later winning send. |
| **Test with subset of users and optimize** | Test on part of the audience and reserve an optimized group for the winning variant. Set **Test group size** before sending. |

You can also enable **Add control group** and set **Control group size**. The control group receives no experiment message and provides a comparison for your winning metric.

Review the variant percentages and the displayed test, control and optimized groups together. Do not assume every group is the same size.

For a subset test, **Automatically send winning variant to optimized group** controls automatic rollout. Turning this on can lead to another send after the test; review it before launching.

<figure><img src="../.gitbook/assets/experiment-test-strategy.jpg" alt="Experiment test strategies with a 30 percent test group, a 70 percent optimized group and automatic winner sending unchecked"><figcaption><p>A subset test reserves an optimized group. Review the automatic winner-send option before launch.</p></figcaption></figure>

## Can I change percentages after sending starts?

Configure and check the split before launch. The campaign editor allows changes in **Draft**, **Ready** and **Scheduled** states; it does not provide normal experiment editing while sending or tracking results.

Do not plan to rebalance a running test by changing percentages. If the setup is wrong, check the campaign status and report before deciding how to recover.

## How do I choose the winning metric?

Select a **Winning metric** in the experiment setup. It can measure a performed event or entry into or exit from an audience. Configure the relevant event or audience and its tracking window.

The experiment's winning metric is separate from the campaign's general conversion goal. Check both if you use both.

Do not rely on an automatic fallback to opens or clicks when conversion tracking is missing. Choose and configure the metric explicitly before sending. See [Conversion tracking](../engage/campaigns/conversion-tracking.md).

## How should I read the results?

Review the experiment's variant results, including sent, opened, clicked and **Winning metric** values. Check the configured metric and time window before comparing results with another report.

The **Lift** value compares the winning-metric percentage with the control group's percentage. It is not a statistical-confidence score. The current experiment table does not display a statistical-confidence indicator.

Allow the configured tracking window to complete and consider the amount of data before choosing a winner. A higher observed value alone does not establish statistical significance.

With a subset test, declaring a winner can lead to a send to the optimized group, depending on the rollout setting. Check the remaining audience and rollout choice before using **Declare winner**.

## Related pages

- [Campaigns overview](../engage/campaigns/overview.md)
- [Building a campaign](../engage/campaigns/building-a-campaign.md)
- [Conversion tracking](../engage/campaigns/conversion-tracking.md)
- [Campaign reports](../engage/campaigns/campaign-reports/README.md)
