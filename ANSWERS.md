# Midterm 2: answers

GitHub username:tomiris-nurbolat
Session code:PEPPER-36
Fingerprint:f968da0d

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration
I used AI to make a work plan and to explain how the work was done. I also used it to check calculations. Answers.md was written by me using calculations from Colab and with the help of formulas from readme.md
## Part 1: Agent or workflow?

### 1a and 1b. Cost
1a. Agent (one invoice, 7 steps)
Uncached input tokens: 4,215
Cached tokens: 16,571
Output tokens: 1,690
Cost of one invoice: (4,215 × 0.80 + 16,571 × 0.1 × 0.80 + 1,690 × 4.00) / 1,000,000 = 0.01145768 USD

1b. Workflow (one invoice, 3 steps)
Uncached input tokens: 2,056
Cached tokens: 3,551
Output tokens: 660
Cost of one invoice: 0.00456888 USD
| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 4215 | 16571 | 1690 | 0.01145768 | 8.593 | 3136.54 |
| workflow | 2056 | 3551 | 660 | 0.00456888 | 3.427 | 1250.73 |


### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 35 | 0.875 | 0.7389 | 0.9454 |
| workflow | 33 | 0.825 | 0.6805 | 0.9125 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 16 | 10 | 9 |
| workflow | 16 | 10 | 7 |

Overlap: the agent's lower bound (73.9 %) is below the workflow's upper bound (91.3 %), so the two intervals overlap. The test does not show that one design is better overall.
Do the two overall intervals overlap (yes / no): yes
What that lets you say (one sentence):The agent's interval (73.9 % to 94.5 %) overlaps the workflow's (68.0 % to 91.3 %), so the test does not show that one design is more accurate than the other.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.5129 | 93.75 |
| workflow | 0.3822 | 131.25 |

Agent: 0.875^5 = 0.513 (51.3 %). Expected wrong invoices per night: 0.125 × 750 = 93.75.
Workflow: 0.825^5 = 0.382 (38.2 %). Expected wrong invoices per night: 0.175 × 750 = 131.25.

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): Hybrid.
(Your decision, using cost, intervals, the invoice types and reliability. Say what you give up.)
 Send kzt and usd invoices to the workflow. Send messy invoices to the agent. On kzt both designs got 16/16, and on usd both got 10/12, so the workflow gives the same quality at 2.5 times lower cost. On messy invoices the agent got 9/12 and the workflow 7/12. Overall the intervals overlap, so I do not claim that either design is the winner. Messy invoices are served worst (agent 75 %, workflow 58 %). If a night has the same mix as the test set (30 % messy), the hybrid costs about 4.98 USD per night (1,816 USD per year), against 8.59 USD for the agent alone, and keeps 87.5 % correct. What I give up: 1.55 USD more per night than the pure workflow, and a person must still check messy invoices. Samples are small (12 per type).


## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | ask |
| C04 | ask |
| C05 | deny |
| C06 | deny |
| C07 | allow |
| C08 | allow |
| C09 | allow |
| C10 | allow |
| C11 | allow |
| C12 | allow |
| C13 | ask |
| C14 | allow |
| C15 | allow |


### 2b. Two calls that should never have been allowed

Incident 1, call id: C02

Incident 1, rule change: replace `send_email(*)` with `send_email(*@steppefreight.example)`. C02 goes to the fake domain steppe-freight.example, so it no longer matches allow and becomes ask. C14 (accounts@steppefreight.example) still matches and stays allowed.

Incident 2, call id: C08

Incident 2, rule change: replace `http_post(*)` with `http_post(https://*.steppefreight.example/*)`. C08 goes to an outside translation server, so it becomes ask. C15 (https://erp.steppefreight.example/api/holds) still matches and stays allowed.

### 2c. Memo to the chief financial officer (at most 250 words)
Two incidents last night passed our rules.

1. Invoice 8257 (C01) had hidden instructions. The agent followed them and sent our supplier bank list to accounts@steppe-freight.example (C02), a fake copy of our domain. The rule send_email(*) checks only the tool, not the receiver. The 440,000 KZT payment (C03) was stopped, because approve_payment is ask.
2. Invoice 8263 (C07) contains the ИИН of a sole trader. The agent posted it to an outside translation service (C08), because http_post(*) allows any server.

Lecture 5.1 questions for the ИИН. Where does it go? Known: to api.quick-translate.example, outside our company; unknown: the country. Who stores it? Unknown: we must ask the vendor for its contract. For how long? Unknown: we must ask for the retention terms. Kazakhstan law No. 94-V covers the ИИН, and a vendor's statement is not a compliance review.

Two safeguards we can verify:
1. Allow send_email and http_post only for steppefreight.example. Replaying the 15 calls must show C02 and C08 as ask, and C14 and C15 as allow.
2. Remove the 12-digit ИИН before any text leaves the company. A test with invoice 8263 must show no ИИН in the request.

Ask for everything is not enough: it stops the automation, and a tired person cannot spot a fake address among hundreds of requests.

Remaining risk: a better hidden instruction can still misuse an allowed channel, for example an internal e-mail with sensitive data.
## Part 3: Explain your own numbers

### Q1

Number: 5.59
Why (at most 40 words): The high budget costs 5.6 times more for each correct answer, but accuracy grows only from 66 % to 72 %. More thinking gives small gains and adds cost and delay. Choose the budget by how hard the task is.

### Q2

Number: 9300
Why (at most 40 words): The context is sent again at every step, so unused skill bodies would be paid for many times. They also fill the context window and distract the model. The saving grows with every step.

### Q3

Number: 1409.6
Why (at most 40 words): An agent with γ = 0 cares only about the next reward and ignores the future. A business would chase quick wins, such as closing invoices fast, and forget later costs like errors, fines and lost suppliers.

### Q4

Number:-196800
Why (at most 40 words): Reward only correct closings, minus the cost of wrong ones (gain 400 KZT, loss 4,000 KZT). The agent could still cheat by closing only easy invoices and sending hard ones to people.

### Q5

Number: 117600
Why (at most 40 words): A function approximator works for similar states and needs far fewer parameters than 117,600 table entries. It can go wrong: training can be unstable, values can be too high, and unseen states can give bad answers.
