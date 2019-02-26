## 25-Feb-2019
| Change       | Version  | Status                               | Endpoint                 | Details         
| :----------- | :------: | :----------------------------------- | :----------------------- | :-------------- 
| Addition     | v1.0     | Documentation only                   | Retrieve liabilities     | Clarified 'to' and 'from' date         
| Addition     | v1.0     | Documentation only                   | Retrieve payments        | Clarified 'to' and 'from' date                
| Addition     | v1.0     | Documentation only                   | Submit VAT return        | Clarified box 6-9 only accepting whole pounds              
| Addition     | v1.0     | Documentation only                   | View VAT return          | Added NOT_FOUND error 

## 12-Feb-2019
| Change    | Version  | Status                               | Endpoint                            | Details                               
| :------:  | :------: | :-----------------------------------:| :---------------------------------: | :-----:
| Improvement  | v1.0     | Testable in Sandbox               | Retrieve obligations                | See note A

**Note A:** You are now able to retrieve open obligations without supplying a `from` and `to` date range. You can simply supply `status=O` and you will receive all open obligations.  

## Earlier Changes
They can be found here:
* [Changelog](https://github.com/hmrc/vat-api/blob/master/CHANGELOG.md)