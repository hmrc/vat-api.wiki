# VAT-API FAQ #

### VAT Obligations ###

#### Q. Are the to and from dates inclusive or exclusive when matching an obligation period? ####
A. The `To` and `From` dates are Inclusive

### Q. Will partially matched periods be returned? ###
A. As long as the period `From` or period `To` date falls within selection range, then it would get returned.

### Submit VAT Return ###

#### Q. On a successful VAT submission we would like to share a confirmation reference to our users which they can persist for any future communication with HMRC if needed. Which field would be  will be ideal for us to share with our users ? ####
A. `formBundleNumber`

### View Vat Return ###

### Payments and Liabilities ###