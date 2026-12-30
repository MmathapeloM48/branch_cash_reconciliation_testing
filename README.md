# Branch_cash_reconciliation_testing

Manual testing of a spreadsheet reconciliation template that compares a branch count sheet (client slips) with a bank ledger. It is based on the kind of reconciliation I do at work, and uses made-up data only.

The template and fake data were created with AI assistance, drawing on my work experience. I ran the tests and recorded the results.

## What I tested
Matching slips
Slips missing from the ledger
Amount differences
Duplicate slips
Cut-off dates across month end
Ledger items with no slip (on the Ledger and Recon tabs)

## Results
7 test cases run
5 passed, 2 failed
2 bugs found:
Status shows "Matched" although the dates differ across month end (Medium)
A ledger-only item of 1,100.00 is missing from the Recon tab (High)

## Files
Branch_Cash_Deposit_Reconciliation.xlsx: template, fake data, test cases, bug reports and summary
