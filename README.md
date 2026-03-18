# Uber Eats Display Ad Campaign — Causal Effectiveness Analysis

## Problem

Uber Eats ran a display advertising campaign and needed to quantify whether the ads actually drove incremental revenue — and for whom. The experiment randomly assigned ~576,000 users into a treatment group (shown Uber Eats ads) and a control group (shown neutral PSAs). This analysis evaluates ad effectiveness overall and across two key segmentation dimensions: user geography (American vs. non-American) and prior purchase activity.

---

## Key Findings

- **Ads lifted sales revenue overall.** The campaign produced a statistically significant increase in average sales revenue under both intent-to-treat (ITT) and average-treatment-on-the-treated (ATT) estimates, though no significant lift in conversion rate was detected.
- **Geographic targeting matters.** The sales lift was driven entirely by **non-American users** (ATT: +$0.057, p=0.004). American users showed no statistically significant response on either conversion or revenue.
- **Ads work best on new or inactive users.** Users with **zero past revenue** (new or dormant customers) showed a significant sales lift (ATT: +$0.034, p=0.035), while already-active users showed no measurable effect.
- **Naive within-treatment comparisons are misleading.** Comparing ad-viewers to non-viewers within the treatment group overstates revenue lift by roughly 30x (~$0.96 vs. ~$0.03), because who sees an ad is not random.

---

## Dataset

The dataset contains 576,344 users observed during the campaign window. Control v Treatment ratio is approximately 50/50.
Key variables include:

| Variable | Description |
|---|---|
| `treatment` | 1 = shown Uber Eats ad, 0 = shown PSA (control) |
| `sales` | Revenue generated during the campaign period (USD) |
| `past_revenue` | Revenue generated in the two weeks prior to the campaign |
| `country` | User country of residence (`american` / `nonamerican`) |
| `saw_ads` | 1 = user was actually exposed to an ad, 0 = not exposed |
| `converted` | 1 = user placed at least one order, 0 = no order |

---

## Methodology

**Randomization Validation**
Before estimating ad effects, the integrity of the experiment was verified using two-sample t-tests on pre-treatment characteristics (proportion of American users and average past revenue). All checks passed — treatment and control groups were statistically indistinguishable at both the full-sample and ad-viewer levels, confirming a valid randomized experiment.

**Intent to Treat (ITT)**
The ITT estimate compares all treatment and control users, regardless of whether they actually saw an ad. This reflects the real-world effect of assigning someone to an ad campaign.

**Average Treatment on the Treated (ATT)**
The ATT estimate restricts to users who actually saw an ad (in either group), providing a sharper estimate of ad impact among the exposed population. Because randomization holds within this subgroup, the comparison remains unbiased.

**Segmentation Analysis**
ATT estimates were computed separately for geographic and purchase-history subgroups, enabling targeting recommendations. No additional covariates were introduced to avoid overfitting to subgroup noise; the regression-based check confirmed that randomization held unconditionally.

**Validity of the Naive Estimate**
A counterexample is included to illustrate why comparing ad-viewers to non-viewers within the treatment group produces a biased estimate: exposure to ads is not random (it depends on browsing behavior), so the groups are not comparable.

---

## Results

**Overall Campaign Effect**

The campaign generated a statistically significant positive lift in sales revenue across both estimation strategies. The ITT lift was ~$0.026 per user (p=0.025); the ATT lift among ad-viewers was ~$0.030 per user (p=0.048). No significant conversion rate lift was detected under either approach, suggesting the ads influenced order value or repeat purchasing rather than top-of-funnel acquisition.

![Sales Revenue: Treatment vs Control (ITT and ATT)](outputs/sales_revenue_itt_vs_att.png)

**Geographic Segmentation**

Breaking down the ATT by geography reveals a stark divergence. Non-American users exposed to the ad generated ~$0.057 more in revenue than their control counterparts (p=0.004). For American users, the effect was negligible and statistically insignificant. This asymmetry suggests the campaign creative or product resonated more strongly with international audiences.

![ATT Sales Lift by Geography](outputs/sales_lift_by_geography.png)

**Past Revenue Segmentation**

Users with no revenue in the prior two weeks (new or dormant users) showed a significant positive response (ATT: +$0.034, p=0.035). Users with prior revenue — already active customers — showed effectively no incremental lift. This implies the ad functioned as an **acquisition or reactivation tool** rather than a retention driver.

![ATT Sales Lift by Past Revenue Segment](outputs/sales_lift_by_past_revenue.png)

**Methodological Comparison: ATT vs. Naive Estimate**

The naive within-treatment comparison (viewers vs. non-viewers) implies a revenue lift of ~$0.96 — approximately 30x the valid ATT estimate. This gap illustrates selection bias: users who see display ads tend to be more engaged and higher-spending to begin with, not because the ad caused them to spend more.

![ATT vs Naive Estimate Comparison](outputs/att_vs_naive_comparison.png)

---

## Conclusion

The Uber Eats display ad campaign generated real but modest incremental revenue, with a true ATT lift of approximately $0.03 per ad-exposed user. The effect is concentrated in two segments: **non-American users** and **new or inactive users**. Active, returning customers in the American market showed no measurable response.

From a budget allocation standpoint, these findings argue for deprioritizing the campaign for currently active domestic users and instead directing spend toward international markets and lapsed/new customer acquisition.

**Limitations:**
- The analysis uses a binary American/non-American split; more granular geographic breakdowns could reveal additional heterogeneity.
- "Past revenue = 0" captures both brand-new users and recently churned users; these two populations may have different response curves.
- Mean-based comparisons may mask distributional effects (e.g., high-value order shifts not captured in conversion rate).

---

## Repository Structure

```
ubereats/
├── Uber_Eats.ipynb       # Full analysis notebook
├── ubereats.csv          # Raw experiment data
├── README.md             # This document
└── outputs/              # Generated charts
    ├── sales_revenue_itt_vs_att.png
    ├── sales_lift_by_geography.png
    ├── sales_lift_by_past_revenue.png
    └── att_vs_naive_comparison.png
```

---

## How to Run

1. Install dependencies: `pip install pandas scipy statsmodels matplotlib seaborn`
2. Place `ubereats.csv` in the project root
3. Run `Uber_Eats.ipynb` in Jupyter to reproduce the full analysis
4. Run the visualization code below to regenerate charts

---

## Visualization Code

```python
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib.patches as mpatches
import numpy as np

df = pd.read_csv('ubereats.csv')
df['is_american'] = df['country'].apply(lambda x: 1 if x == 'american' else 0)
df['converted'] = df['sales'].apply(lambda x: 1 if x > 0 else 0)

import os
os.makedirs('outputs', exist_ok=True)

COLORS = {'treatment': '#06C167', 'control': '#BDBDBD'}  # Uber Eats green + neutral gray

# ── Chart 1: Sales Revenue ITT vs ATT ──────────────────────────────────────
fig, axes = plt.subplots(1, 2, figsize=(10, 5), sharey=False)

estimates = {
    'ITT': {
        'control': df.loc[df['treatment'] == 0, 'sales'].mean(),
        'treatment': df.loc[df['treatment'] == 1, 'sales'].mean(),
    },
    'ATT\n(Ad Viewers Only)': {
        'control': df.loc[(df['treatment'] == 0) & (df['saw_ads'] == 1), 'sales'].mean(),
        'treatment': df.loc[(df['treatment'] == 1) & (df['saw_ads'] == 1), 'sales'].mean(),
    },
}

for ax, (label, vals) in zip(axes, estimates.items()):
    bars = ax.bar(['Control', 'Treatment'], [vals['control'], vals['treatment']],
                  color=[COLORS['control'], COLORS['treatment']], width=0.5, edgecolor='white')
    for bar, v in zip(bars, [vals['control'], vals['treatment']]):
        ax.text(bar.get_x() + bar.get_width() / 2, v + 0.01,
                f'${v:.3f}', ha='center', va='bottom', fontsize=10, fontweight='bold')
    ax.set_title(label, fontsize=12, fontweight='bold')
    ax.set_ylabel('Avg Sales Revenue (USD)', fontsize=10)
    ax.set_ylim(0, max(vals['control'], vals['treatment']) * 1.15)
    ax.spines[['top', 'right']].set_visible(False)

fig.suptitle('Average Sales Revenue: Treatment vs. Control', fontsize=14, fontweight='bold', y=1.02)
plt.tight_layout()
plt.savefig('outputs/sales_revenue_itt_vs_att.png', dpi=300, bbox_inches='tight')
plt.close()


# ── Chart 2: ATT Sales Lift by Geography ───────────────────────────────────
geo_groups = {
    'American\nUsers': {
        'control': df.loc[(df['treatment'] == 0) & (df['saw_ads'] == 1) & (df['is_american'] == 1), 'sales'].mean(),
        'treatment': df.loc[(df['treatment'] == 1) & (df['saw_ads'] == 1) & (df['is_american'] == 1), 'sales'].mean(),
        'significant': False,
    },
    'Non-American\nUsers': {
        'control': df.loc[(df['treatment'] == 0) & (df['saw_ads'] == 1) & (df['is_american'] == 0), 'sales'].mean(),
        'treatment': df.loc[(df['treatment'] == 1) & (df['saw_ads'] == 1) & (df['is_american'] == 0), 'sales'].mean(),
        'significant': True,
    },
}

fig, axes = plt.subplots(1, 2, figsize=(10, 5), sharey=True)
for ax, (group, vals) in zip(axes, geo_groups.items()):
    bars = ax.bar(['Control', 'Treatment'], [vals['control'], vals['treatment']],
                  color=[COLORS['control'], COLORS['treatment']], width=0.5, edgecolor='white')
    for bar, v in zip(bars, [vals['control'], vals['treatment']]):
        ax.text(bar.get_x() + bar.get_width() / 2, v + 0.01,
                f'${v:.3f}', ha='center', va='bottom', fontsize=10, fontweight='bold')
    sig_label = '* p < 0.01 (significant)' if vals['significant'] else 'n.s. (not significant)'
    ax.set_title(f'{group}\n{sig_label}', fontsize=11, fontweight='bold')
    ax.set_ylabel('Avg Sales Revenue (USD)', fontsize=10)
    ax.spines[['top', 'right']].set_visible(False)

fig.suptitle('ATT Sales Revenue by Geography (Ad Viewers Only)', fontsize=14, fontweight='bold', y=1.02)
plt.tight_layout()
plt.savefig('outputs/sales_lift_by_geography.png', dpi=300, bbox_inches='tight')
plt.close()


# ── Chart 3: ATT Sales Lift by Past Revenue Segment ────────────────────────
rev_groups = {
    'Active Users\n(Past Revenue > 0)': {
        'control': df.loc[(df['treatment'] == 0) & (df['saw_ads'] == 1) & (df['past_revenue'] > 0), 'sales'].mean(),
        'treatment': df.loc[(df['treatment'] == 1) & (df['saw_ads'] == 1) & (df['past_revenue'] > 0), 'sales'].mean(),
        'significant': False,
    },
    'New / Inactive Users\n(Past Revenue = 0)': {
        'control': df.loc[(df['treatment'] == 0) & (df['saw_ads'] == 1) & (df['past_revenue'] == 0), 'sales'].mean(),
        'treatment': df.loc[(df['treatment'] == 1) & (df['saw_ads'] == 1) & (df['past_revenue'] == 0), 'sales'].mean(),
        'significant': True,
    },
}

fig, axes = plt.subplots(1, 2, figsize=(10, 5), sharey=True)
for ax, (group, vals) in zip(axes, rev_groups.items()):
    bars = ax.bar(['Control', 'Treatment'], [vals['control'], vals['treatment']],
                  color=[COLORS['control'], COLORS['treatment']], width=0.5, edgecolor='white')
    for bar, v in zip(bars, [vals['control'], vals['treatment']]):
        ax.text(bar.get_x() + bar.get_width() / 2, v + 0.01,
                f'${v:.3f}', ha='center', va='bottom', fontsize=10, fontweight='bold')
    sig_label = '* p < 0.05 (significant)' if vals['significant'] else 'n.s. (not significant)'
    ax.set_title(f'{group}\n{sig_label}', fontsize=11, fontweight='bold')
    ax.set_ylabel('Avg Sales Revenue (USD)', fontsize=10)
    ax.spines[['top', 'right']].set_visible(False)

fig.suptitle('ATT Sales Revenue by Prior Purchase Activity (Ad Viewers Only)', fontsize=14, fontweight='bold', y=1.02)
plt.tight_layout()
plt.savefig('outputs/sales_lift_by_past_revenue.png', dpi=300, bbox_inches='tight')
plt.close()


# ── Chart 4: ATT vs Naive Within-Treatment Estimate ────────────────────────
att_lift = (
    df.loc[(df['treatment'] == 1) & (df['saw_ads'] == 1), 'sales'].mean()
    - df.loc[(df['treatment'] == 0) & (df['saw_ads'] == 1), 'sales'].mean()
)
naive_lift = (
    df.loc[(df['treatment'] == 1) & (df['saw_ads'] == 1), 'sales'].mean()
    - df.loc[(df['treatment'] == 1) & (df['saw_ads'] == 0), 'sales'].mean()
)

fig, ax = plt.subplots(figsize=(7, 5))
bars = ax.bar(['Valid ATT Estimate\n(Randomized)', 'Naive Estimate\n(Biased — Within Treatment)'],
              [att_lift, naive_lift],
              color=[COLORS['treatment'], '#E57373'], width=0.5, edgecolor='white')
for bar, v in zip(bars, [att_lift, naive_lift]):
    ax.text(bar.get_x() + bar.get_width() / 2, v + 0.01,
            f'+${v:.3f}', ha='center', va='bottom', fontsize=12, fontweight='bold')

ax.axhline(0, color='black', linewidth=0.8)
ax.set_ylabel('Incremental Sales Revenue Lift (USD)', fontsize=11)
ax.set_title('True vs. Biased Ad Revenue Lift Estimates', fontsize=13, fontweight='bold')
ax.spines[['top', 'right']].set_visible(False)
ax.set_ylim(0, naive_lift * 1.2)

note = ax.annotate('Naive estimate overstates lift\nby ~30x due to selection bias',
                    xy=(1, naive_lift), xytext=(0.6, naive_lift * 0.7),
                    fontsize=9, color='#B71C1C',
                    arrowprops=dict(arrowstyle='->', color='#B71C1C'))

plt.tight_layout()
plt.savefig('outputs/att_vs_naive_comparison.png', dpi=300, bbox_inches='tight')
plt.close()

print("All charts saved to outputs/")
```
