# HLX-14184
## Subject: Adding SPAN Credit Card type
# Business Requirement
One of the Enterprise Clients requires to add SPAN as a new **Pay Type** under Credit Card pay mode. SPAN is an important type of credit card for the clients based in Saudi Arab. 
Currently, they are managing all the payments from SPAN credit card under the **Others** option which causes an issue because the settlement does not capture under the credit card.

## Scope and Purpose
1. This addition will help clients to accept the SPAN credit card payments under the Credit Card option.
2. All the settlement of the SPAN credit card payments will be captured under the Credit Card payments.

## Intended Audience
**Client (Hotels)**

## Definitions, Acronyms and Abbreviations
S. N. | Term/Acronym/Abbreviation | Description
--- | --- | ---
S.N. | SPAN | Please refer http://www.sama.gov.sa/en-US/PaymentSystem/Pages/SPAN.aspx
--- | --- | ---
## Assumptions & Dependencies
NA
# Suggested Solution
## Areas of Impact
1. **Admin Console >> GENERAL >> PAY TYPES >> Add/Edit Pay Type**
2. **REST APIs** - Add a value SPAN for Pay Type dropdown through credit card payments 
3. **FrontDesk >> Reservation >> Payments >> ACCOUNT STATEMENT**
   **POS Console >> Payments**
   **Accounts Console >> Registered Corporate**

# Proposed Design
Following points will give a better understanding of the required enhancement:
1. **Admin Console >> GENERAL >> PAY TYPES >> Add/Edit Pay Type**
Add a new value SPAN in the Pay Type* dropdown. (See Figure 1) <br><br>
![Figure1](https://github.com/akhilesh-tech/Technical-Documentation/blob/master/SPAN.jpg) <br><br>
2. Show SPAN as an option in the Type dropdown for the credit card payments.
* **FrontDesk >> Reservation >> Payments >> ACCOUNT STATEMENT**. (See Figure 2) <br><br>
![Figure2](https://github.com/akhilesh-tech/Technical-Documentation/blob/master/SPAN1.jpg) <br><br>
* **POS Console >> Payments**. (See Figure 3) <br><br>
![Figure3](https://github.com/akhilesh-tech/Technical-Documentation/blob/master/SPAN2.jpg) <br><br>
* **Accounts Console >> Registered Corporate**.
Search registered corporate within the date range. In searched results, click Ledger under the column Action. (See Figure 4) <br><br>
Figure 4
![Figure4](https://github.com/akhilesh-tech/Technical-Documentation/blob/master/SPAN3.jpg) <br><br>
**Note:** Above screens have been shown just for the example, there could be more screens where Hotelogix accepts the payment through credit card. SPAN pay type should be available on every Payment screen wherever credit card payments are acceptable e.g. CRO (Central Reservation Office).
# Requested By
Client Name: Aljoud Hotel, Saudi Arab
## References
Description of the JIRA ticket.