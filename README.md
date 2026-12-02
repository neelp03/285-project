# Stock Portfolio Suggestion Engine

CMPE 285 project. A Python web application that suggests a stock and ETF portfolio.

## What the application does

1. The user types an amount in USD. The minimum amount is $5,000.
2. The user selects one or two investment strategies: Ethical, Growth, Index, Quality or Value.
3. The engine shows:
   - The stocks and ETFs for each strategy.
   - How it divides the money.
   - The live value of the portfolio. The value updates every 15 seconds.
   - The portfolio value for the last 5 trading days, as a chart and a table.

## Quick start

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Open <http://127.0.0.1:8000> in a web browser.

- To use a different port, type `PORT=8080 python app.py`.
- To use the application without the internet, type `PORTFOLIO_OFFLINE=1 python app.py`. This mode uses fixed sample prices.

## Run the tests

```bash
python -m pytest -q
```

The tests dont need the internet.

## zip for export

```bash
git archive --format=zip -o ../cmpe285-project.zip --prefix=cmpe285-project/ HEAD
```

## Test Cases

### General instructions

- Do the setup in Section 2 before you start.
- Do the test cases in the given sequence.
- Use live mode (with the internet) unless the test case gives a different instruction.
- Prices change during market hours. Thus, the dollar values on your screen will be different from the examples. Use the formulas to examine the values.
- "Home page" means <http://127.0.0.1:8000> or live site: https://stonks-07h1.onrender.com/.

---

### TC-01: Start the application and open the home page

**Purpose:** Make sure that the application starts and shows the input form.

**Steps:**

1. Do the steps in Section 2.3.
2. Look at the home page.

**Expected result:**

1. The terminal shows `Running on http://127.0.0.1:8000 or https://stonks-07h1.onrender.com/`. The terminal shows no errors.
2. The page shows the title **Make a portfolio**.
3. The page shows the field **Amount to invest (USD, minimum $5,000)**.
4. The page shows five strategy cards: **Ethical Investing**, **Growth Investing**, **Index Investing**, **Quality Investing** and **Value Investing**.
5. Each card shows 3 or more symbols with their weights. For example, the Index Investing card shows `VTI 50%`, `IXUS 30%` and `ILTB 20%`.
6. The page shows the button **Suggest portfolio** in the left column.

---

### TC-02: Amount less than the minimum

**Purpose:** Make sure that the engine does not accept an amount less than $5,000.

**Steps:**

1. Go to the home page.
2. In the amount field, type `4999`.
3. Select the **Index Investing** card.
4. Click **Suggest portfolio**.
5. In the amount field, type `abc`. Click **Suggest portfolio**.
6. Clear the amount field. Click **Suggest portfolio**.

**Expected result:**

1. After step 4, the page stays on the home page. A red message shows above the **Suggest portfolio** button: **The minimum amount is $5,000 USD.**
2. The form keeps the input (`4999` and Index Investing).
3. After step 5 and step 6, the page shows a red error message. The engine does not make a portfolio.

> **NOTE:** Some browsers do not let you type letters in a number field. If you cannot type `abc`, continue to step 6.

---

### TC-03: No strategy selected

**Purpose:** Make sure that the engine needs one or more strategies.

**Steps:**

1. Go to the home page.
2. In the amount field, type `10000`.
3. Make sure that no strategy card is selected. If a card is selected, click it to clear it.
4. Click **Suggest portfolio**.

**Expected result:**

1. The page stays on the home page.
2. A red message shows: **Select one or two investment strategies.**

---

### TC-04: Not more than two strategies

**Purpose:** Make sure that the user can select only one or two strategies.

**Steps:**

1. Go to the home page.
2. Select **Growth Investing**.
3. Select **Value Investing**.
4. Try to select **Index Investing**.
5. Clear **Value Investing**.
6. (Optional, API test) Open a second terminal. Type this command:

   ```bash
   curl -s -X POST http://127.0.0.1:8000/api/suggest -H "Content-Type: application/json" -d "{\"amount\": 10000, \"strategies\": [\"growth\", \"value\", \"index\"]}"
   ```

   or 
   ```bash
   curl -s -X POST https://stonks-07h1.onrender.com/api/suggest -H "Content-Type: application/json" -d "{\"amount\": 10000, \"strategies\": [\"growth\", \"value\", \"index\"]}"
   ```
**Expected result:**

1. After step 3, the two selected cards have a green border and a check mark. The other three cards become faded. You cannot select them.
2. After step 3, a **Money split** slider shows. The label shows `50% Growth Investing / 50% Value Investing`.
3. In step 4, the Index Investing card does not become selected.
4. After step 5, the three faded cards become available again. The split slider is not shown.
5. In step 6, the server sends this message: `{"error":"Select no more than two investment strategies."}`

---

### TC-05: One strategy – Index Investing with $10,000

**Purpose:** Make sure that the engine selects the correct ETFs and divides the money correctly for one strategy.

**Steps:**

1. Go to the home page.
2. In the amount field, type `10000`.
3. Select **Index Investing** only.
4. Click **Suggest portfolio**.

**Expected result:**

1. The portfolio page opens.
2. **Amount invested** shows `$10,000.00`.
3. **Selected strategies** shows `Index Investing — 100% · $10,000.00`.
4. The table **Suggested stocks and ETFs** shows 3 rows:

   | Symbol | Percent | Dollars (approximately) |
   |--------|---------|-------------------------|
   | VTI | 50.00% | $5,000.00 |
   | IXUS | 30.00% | $3,000.00 |
   | ILTB | 20.00% | $2,000.00 |

5. For each row, **Shares × Buy price = Dollars** (the difference is less than $0.01 for each share).
6. **Cash not used** is less than $1.00.
7. The sum of the Dollars column plus Cash not used is $10,000.00.
8. The doughnut chart shows VTI, IXUS and ILTB (and a very small Cash part).

---

### TC-06: Two strategies with the default 50/50 split – Ethical and Growth with $20,000

**Purpose:** Make sure that the engine divides the money equally between two strategies.

**Steps:**

1. Go to the home page.
2. In the amount field, type `20000`.
3. Select **Ethical Investing**.
4. Select **Growth Investing**.
5. Do not move the **Money split** slider. Make sure that it shows `50% Ethical Investing / 50% Growth Investing`.
6. Click **Suggest portfolio**.

**Expected result:**

1. **Selected strategies** shows two items:
   - `Ethical Investing — 50% · $10,000.00`
   - `Growth Investing — 50% · $10,000.00`
2. The holdings table shows 8 rows: AAPL, ADBE, NSRGY, ESGU (Strategy column: Ethical Investing) and NVDA, MSFT, AMZN, VUG (Strategy column: Growth Investing).
3. Each row shows **12.50%** and approximately **$2,500.00**.
4. The Type column shows **Stock** for AAPL, ADBE, NSRGY, NVDA, MSFT and AMZN. It shows **ETF** for ESGU and VUG.
5. **Cash not used** is less than $1.00.

---

### TC-07: Two strategies with a custom split – Value 70% and Quality 30% with $10,000

**Purpose:** Make sure that the split slider changes the division of money.

**Steps:**

1. Go to the home page.
2. In the amount field, type `10000`.
3. Select **Quality Investing**.
4. Select **Value Investing**.
5. Move the **Money split** slider to the left until the label shows `30% Quality Investing / 70% Value Investing`.
6. Click **Suggest portfolio**.

**Expected result:**

1. **Selected strategies** shows:
   - `Quality Investing — 30% · $3,000.00`
   - `Value Investing — 70% · $7,000.00`
2. The holdings table shows 8 rows:

   | Symbols | Percent | Dollars (approximately) |
   |---------|---------|-------------------------|
   | JNJ, V, COST, QUAL | 7.50% each | $750.00 each |
   | BRK-B, JPM, PG, VTV | 17.50% each | $1,750.00 each |

3. Cash not used is less than $1.00.

> **NOTE:** The first strategy is always the strategy that is higher in the list on the home page. The slider sets the percent of the first strategy.

---

### TC-08: Current value from the internet and automatic update

**Purpose:** Make sure that the page shows the live value of the portfolio and updates it.

**Preconditions:** Do TC-07 first. The portfolio page is open. The internet is available.

**Steps:**

1. In the left column, find the line under the four values (Amount invested, Current value, Gain / loss and Cash not used). It starts with **Last update**.
2. Read the time of the last update and the source.
3. Wait 15 seconds. Do not reload the page.
4. Read the time of the last update again.
5. Click **Update now**.
6. Open <https://finance.yahoo.com/quote/VTV> in a different browser tab. Compare the price with the **Live price** of VTV in the table.
7. For one row, multiply **Shares** by **Live price**. Compare the result with **Live value**.

**Expected result:**

1. The source shows **Yahoo Finance (live)**.
2. After step 3, the time changes to a new time. The time changes approximately every 15 seconds.
3. After step 5, the time changes immediately.
4. The green dot shows that the last update was successful. The dot becomes red if the update fails.
5. In step 6, the two prices are the same or almost the same (Yahoo Finance updates its page at a different time).
6. In step 7, Shares × Live price = Live value.
7. **Current value** = sum of the Live value column + Cash not used.
8. **Gain / loss** = Current value − Amount invested. The color is green for a gain and red for a loss.

> **NOTE:** When the US market is closed (weekends, holidays, and outside 9:30 AM to 4:00 PM Eastern Time), the prices do not change. The time of the last update still changes.

---

### TC-09: Weekly trend of the portfolio value

**Purpose:** Make sure that the page shows the portfolio value for the last 5 trading days.

**Preconditions:** A portfolio page is open (for example, from TC-05).

**Steps:**

1. Find the box **Weekly trend (last 5 trading days)**.
2. Look at the line chart.
3. Put the mouse pointer on a point of the line chart.
4. Find the table with the column **Date (close)**. It is at the bottom of the right column.
5. (Optional, API test) Type this URL in the same browser: <http://127.0.0.1:8000/api/history>

**Expected result:**

1. The line chart shows 5 points. Each point has a date on the horizontal axis.
2. The dates are the last 5 trading days. The dates do not include Saturday, Sunday or market holidays.
3. In step 3, a label shows the portfolio value in dollars for that day.
4. The table shows 5 rows with **Date (close)**, **Portfolio value** and **Daily change**.
5. The first row shows `—` for Daily change. Each other row shows the difference from the day before. A positive change is green. A negative change is red.
6. The values in the table and in the chart are the same.
7. In step 5, the browser shows JSON with 5 `dates` and 5 `values`.

---

### TC-10: CSV download, change input and new portfolio

**Purpose:** Make sure that the user can save the portfolio and make a new portfolio.

**Preconditions:** A portfolio page is open (for example, from TC-06).

**Steps:**

1. In the top bar, click **Download CSV**.
2. Open the file `portfolio.csv` in a spreadsheet program or a text editor.
3. Go back to the portfolio page. In the top bar, click **Change input**.
4. Look at the form.
5. Change the amount to `5000`. Click **Suggest portfolio**.
6. In the top bar, click **New portfolio**.

**Expected result:**

1. In step 1, the browser saves the file `portfolio.csv`.
2. The file has the columns Symbol, Name, Type, Strategy, Percent, Dollars, Buy Price, Shares and Cost. It has one row for each holding and one **CASH** row.
3. The values in the file are the same as the values in the table on the portfolio page.
4. After step 3, the home page shows the last input. The amount, the strategies and the split are the same as before. The top bar shows the button **View last portfolio**.
5. After step 5, the engine accepts $5,000 (the minimum). The portfolio page shows **Amount invested** `$5,000.00`.
6. After step 6, the home page shows an empty form. The button **View last portfolio** is not shown.

---

## 6. Known Limits

- Yahoo Finance is not an official API. Sometimes the service is slow or does not answer. If this occurs, the page shows the message "Market data is not available now". Wait a short time and try again. Or use the offline mode.
- The engine does not include trade fees or taxes.
- This project is for education only. It is not financial advice.
