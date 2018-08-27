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
# Requested By
## References