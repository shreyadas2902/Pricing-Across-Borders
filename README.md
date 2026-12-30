# Pricing Across Borders: Do Airbnb Price Rules Travel Between Cities?
Do Airbnb price rules travel between cities? A fair-price test in Amsterdam and Madrid.

Ask a host how they chose their nightly rate and you'll often hear, "I looked at a few places nearby." We wanted to swap that guess for a model, and then ask a harder question: **if it learns to price homes in Amsterdam, does it know anything about Madrid?**

**Data:** [Inside Airbnb](https://insideairbnb.com/get-the-data/) listings and reviews, Amsterdam (16 September 2026) and Madrid (17 September 2026)  
**Tools:** Python, pandas, scikit-learn, Matplotlib, VADER

---

## The short answer

**The logic travels. The price level doesn't.**

A model copied straight to the other city did worse than guessing that city's average. The Amsterdam model priced Madrid about 80% too high. Once we corrected the price level, much of its skill came back, and **about 50 local prices** were enough to do most of that correction.

---

## What we wanted to find out

- Can we estimate a fair price from a listing's features and reviews?
- Do guest reviews add anything?
- Does a model trained in one city work in another?
- What matters everywhere, and what is local?

---

## What we did

- Kept 5,958 Amsterdam and 15,753 Madrid listings with a real short-stay price. We didn't invent missing ones.
- Scored reviews in their own languages. In Madrid, English alone would have ignored about 63% of them.
- Split training and test data by host, so one host's near-identical listings couldn't sit on both sides.
- Compared Ridge, Lasso, random forest and gradient boosting against a median-price baseline.

---

## How well it worked

| Gradient boosting, unseen listings | Amsterdam | Madrid |
|---|---|---|
| R² (log price) | 0.737 | 0.697 |
| Typical (median) error | 17.2% | 20.8% |
| Mean error | €74 | €64 |
| Within 20% of the actual price | 56% | 48% |

| Moving the model, level corrected (R²) | Features only | With reviews |
|---|---|---|
| Amsterdam → Madrid | 0.49 | 0.55 |
| Madrid → Amsterdam | 0.39 | 0.47 |

---

## Things that stuck with us

- **Size is the universal rule.** How many people a place fits mattered most in every test.
- **Reviews help, modestly.** They added 0.059 to R² in Amsterdam and 0.029 in Madrid.
- **"Superhost" doesn't mean the same thing everywhere.** Superhosts charged less in Amsterdam and more in Madrid.
- **Fancier tuning barely mattered.** The limit was the information in the data.

---

## What this can't tell you

This is one snapshot per city and only two cities. Listings without a price were left out, sentiment tools vary by language, and some preparation happened before the train/test split. Treat the estimate as a reference range, not a quote.

---

## Run it yourself

```bash
pip install pandas numpy scipy scikit-learn matplotlib wordcloud pycld2 simplemma sentiment-analysis-spanish vaderSentiment jupyter
jupyter notebook FinalProject.ipynb
```

The notebook downloads the data itself. If Inside Airbnb has removed these snapshots, newer ones will give different numbers. Tuning took about 17 minutes in our run.

---

## What's in here

```
├── Pricing Across Borders.ipynb
└── README.md
```

---

## Team

Aviva Kahlon · Shreya Das · Gitika Jada · Isabella Villarroel (SCH-MGMT 661)

