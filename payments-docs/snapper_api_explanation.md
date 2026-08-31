## API Overview

SCMTD/Snapper has read-only access to our aggregated data through the Metabase's [API](https://metabase.dds.dot.ca.gov/api/docs/) through an API key. This allows API access to view a list of cards (representing individual SQL queries) that are available through our standard dashboards, as well as other custom queries that have been created based on SCMTD's requests. We are also able to create user accounts with SCMTD's approval so Snapper users can more easily view the list of available cards and their results. Please email SCMTD with any requests, so they can approve new users and forward them to us.

The most useful endpoint is likely `POST /api/card/{card-id}/query/{export-format}` [(see docs)](https://metabase.dds.dot.ca.gov/api/docs/#tag/apicard/post/api/card/{card-id}/query/{export-format}). This will run the exact query and return the data associated with a specific card in a requested rormat. Most cards are aggregated either to the month or day, depending on the relevance of day-by-day data.  The `GET /api/card/` [endpoint](https://metabase.dds.dot.ca.gov/api/docs/#tag/apicard/get/api/card) can also be used to view all available cards.

## Cards responding to SCMTD Requests

Data is from Littlepay and Elavon pushes, joined to Caltrans GTFS data. All cards have links that can be used with a Caltrans Metabase account.

### Tap2Cruz ridership by route and stop 

Card: [7240](https://metabase.dds.dot.ca.gov/question/7240-scmtd-trips-by-route-and-stop)

### Tap2Cruz revenue by route and stop (and service type: e.g., Local vs Hwy 17) 

Card: [7241](https://metabase.dds.dot.ca.gov/question/7241-scmtd-revenue-by-route)

Explanation of fields:
- `total_nominal_amount` = total revenue, before discounting
- `total_charge_amount` = total gross revenue, after discounting but before processing fees 

### Tap2Cruz revenue by fare product (e.g., Local single ride, 1-day cap, 31-day cap; Hwy 17 single ride, 1-day cap, 31-day cap) 

Card: [7242](https://metabase.dds.dot.ca.gov/question/7242-scmtd-revenue-by-product)

Explanation of fields:
- `total_nominal_amount` = total revenue, before discounting
- `total_charge_amount` = total gross revenue, after discounting but before processing fees 
- `product_id` and `product_code` = product identifiers from Littlepay. If these values are none, interpret as a full fare single trip

### Tap2Cruz revenue by rider type (e.g., adult, senior, disabled, veteran, student, youth) and concession (e.g., average fare by rider type) 

Unfortunately, we don't have this data. Littlepay's data can say whether a Cal-ITP Benefits concession was applied for a specific user, but not what specific concession, since they all get associated with the same product code. Card [7163](https://metabase.dds.dot.ca.gov/question/7163-contactless-cal-itp-benefits-enrollments-by-month-and-by-pathway-duplicate) is likely the best way to get a breakdown of Benefits users - it shows all approved Benefits applications by enrollment pathway and month.

### Tap2Cruz revenue by payment type (e.g., mobile wallet: Apple Pay, Google Pay; credit card, debit card: Visa, MC, Discover, Amex) 

Card: [7243](https://metabase.dds.dot.ca.gov/question/7243-scmtd-revenue-by-form-factor)

Explanation of fields:
- `total_nominal_amount` = total revenue, before discounting
- `total_charge_amount` = total gross revenue, after discounting but before processing fees 
- `form_factor` = the form factor, as provided by LittlePay.

### Tap2Cruz payment processing fees (LP) and acquiring fees (Elavon) as a percentage of total fare sales / revenue 

Cards:
- Total fees: [7244](https://metabase.dds.dot.ca.gov/question/7244-scmtd-charges-and-fees-as-of-net-sales-per-month)
- Interchange fees (charged by banks): [7250](https://metabase.dds.dot.ca.gov/question/7250-msc-interchange-fees-as-of-net-sales-per-month/notebook)
- Assessment fees (charged by card networks): [7248](https://metabase.dds.dot.ca.gov/question/7248-msc-assessment-fees-as-of-net-sales-per-month/notebook)
- Other Fees (includes vendor fees, penalties): [7246](https://metabase.dds.dot.ca.gov/question/7246-msc-other-fees-as-of-net-sales-per-month/notebook) 

Note that these are grouped by month, as fees are only assessed on a monthly basis. This data is from Elavon.

### Tap2Cruz net settlement positions and chargebacks, declined, etc. (i.e., processing success rate) 

There are many cards answering these various components. See cards with names starting reconciliation, e.g. [7122](https://metabase.dds.dot.ca.gov/question/7122-reconciliation-chargebacks).
