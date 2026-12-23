# Case: Why don't customers come back?

> **About this case.** This brief was written with Claude (Anthropic's AI assistant) as a practice case, modeled on the kind of take-home assignments that e-commerce and fintech companies give data analyst candidates. The scenario and the stakeholder are fictional. The data is real: the public [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce). All SQL, analysis and conclusions in this repository are my own.

---

## Scenario

You have just joined the data team of a Brazilian online marketplace as a data analyst. The marketplace connects small sellers to customers all over the country and handles payment and delivery for them.

Last quarter's board meeting raised a worrying point: the company spends a lot to acquire new customers, but **very few of them ever buy a second time**. The Head of Customer Experience thinks the main reason is late deliveries. The Head of Sales thinks it is product mix and price. Nobody has looked at the data yet.

Your manager asks you to investigate with SQL and bring back a short, evidence-based answer.

## The main question

**Why don't customers come back, and where is the company losing revenue and reputation?**

## Questions to answer

**Part A: the business today**
1. How many orders, how much revenue and what average ticket does the company have per month?
2. What share of customers bought more than once?

**Part B: delivery and satisfaction**
3. In which states do orders most often arrive after the estimated delivery date?
4. Do late deliveries lower the review score? Compare the average score across delays (on time, 1 to 3 days late, 4 to 7 days late, more than 7 days late).

**Part C: deeper look**
5. How did sales grow month over month?
6. Which sellers sell the most, and which ones have the worst reviews? Show the top 10 and the bottom 10 (only sellers with a minimum number of orders, so a seller with 1 bad review does not dominate the list).
7. Cohorts: of the customers who made their first purchase in each month, how many came back later?
8. Payments: how do customers pay (credit card, boleto, voucher, debit card), and does the average ticket change with the number of installments?

**Part D: for the BI team**
Create a view with one row per order that brings together the customer's state, the delivery dates, the delay, the review score and the amount paid. The BI team will connect a Power BI dashboard to it.

## Deliverables

1. `sql/01_schema.sql`: the tables, with data types, primary keys and foreign keys.
2. `sql/02_quality.sql`: data quality checks, and a short note on what you found and how you handled it.
3. `sql/03_analysis_a_b.sql` and `sql/04_analysis_c.sql`: one commented query per question.
4. `sql/05_view.sql`: the view for the BI team.
5. `README.md`: the problem, the data model, your process, **3 key findings with numbers**, **2 recommendations** and how to run the project.

## Things to watch out for

These are the kind of traps a real dataset has. Finding and handling them is part of the case.

- **Two customer IDs.** `customer_id` changes with every order; `customer_unique_id` identifies the person. Which one answers question 2?
- **Order status.** Not every order was delivered. Which orders make sense to include in each question?
- **Payments.** One order can have more than one payment row. What happens to revenue if you join payments without thinking about that?
- **Reviews.** Check whether every order has exactly one review.
- **Dates.** Look for impossible dates, such as deliveries before the purchase.
- **Time range.** The first and last months of the data may be incomplete. Should they be in a month-over-month comparison?

## How a reviewer would judge it

- Are the queries correct and readable (formatting, aliases, comments)?
- Did you check the data before trusting it?
- Does every finding come with a number and the query that produced it?
- Do the recommendations follow from the findings?
- Could someone else run the project from the README?
