# PhonePe Transaction Analysis (Power BI)

An interactive Power BI dashboard and report on 300,000 payment transactions from 2024: what drives transaction value, how payments succeed or fail, and who the users are.

> Learning project on a sample dataset. Not affiliated with or endorsed by PhonePe.
![Dashboard preview](Dashboard.png)
## Key findings

| Metric | Value |
|---|---|
| Transactions | 300,000 |
| Total value (all statuses) | INR 347.43 crore |
| Success rate | 96.0% |
| Registered users | 107,658 |

- **Loans** are 16.7% of transactions but **72.9% of value**.
- **Money Transfer** is 50% of transactions but 10.9% of value.
- Monthly value was broadly flat during 2024.
- **Millennials and Gen X** are 74.7% of users.
- **Server errors** are the top recorded reason for unsuccessful payments.

![Value by service](images/value_by_service.png)
![Monthly value](images/monthly_value.png)
![Age segments](images/age_segments.png)
![Failure reasons](images/failure_reasons.png)

*The charts above are generated from the dataset with Python (matplotlib).*

## Tools

Power BI Desktop, Power Query (M), DAX, Excel

## Repository structure

```
data/        Phonepe-Final-Dataset.xlsx
dashboard/   PhonePe_Analysis.pbix
report/      PhonePe_Analysis_Report.pdf
images/      charts used in this README
```

## Data model

`All_Transactions` links to `All_Users` on `User_ID` and to `Date_Table` on `Date`.

Main measures: Total Transaction value, Total Transaction, Successful Transaction, Success Rate, Total Users, month-on-month change.

## How to run

1. Clone or download the repository.
2. Open `dashboard/PhonePe_Analysis.pbix` in Power BI Desktop.
3. To refresh, go to Transform data > Data source settings and point the source to `data/Phonepe-Final-Dataset.xlsx`.

## Limitations

The data appears synthetic. About 54% of transactions are dated before the user's join date, and total value includes unsuccessful payments.

## Author

**Abhinav**, B.E. Biotechnology Engineering, UIET, Panjab University
