From: Andreas Uthemann <[AUthemann@bank-banque-canada.ca](mailto:AUthemann@bank-banque-canada.ca)> 
Agree, I’ll follow up on that with our debt management team to see what I can find out about it. Maybe they can put me in touch with someone on the dealer side.

From: Shaoteng Li <[ShaotengLi@bank-banque-canada.ca](mailto:ShaotengLi@bank-banque-canada.ca)> 
Thanks Andreas and Mustapha! The role of “stabilising manager” looks rather interesting. It seems that the stabilising manager can decide whether or not to maintain/stabilize the price or yield around the CMB issuance. I guess this could be important for understanding the jumps in CMB-GoC spreads that we discussed earlier. 

SHAOTENG had s snapshot of what this means. 

From: Andreas Uthemann <[AUthemann@bank-banque-canada.ca](mailto:AUthemann@bank-banque-canada.ca)> 
Ok, I understand. So, “highest bidding underwriter” is based on the “principal amount of bonds” information in the “underwriting and distribution” section then. Thanks for the clarification.

Also good to know that the MTRS prices can be related to the issue price and selling commission information of the circulars.

Btw, if you look at circular 98a, you’ll find Scotia mentioned on page 4 as “stabilising manager”. I’ll check with our DM team to see whether they know what exactly the role of this manager is.



Hi Andreas,

That information is located in the CMB circulars, under the “Underwriting and distribution” section. What I call the highest bidding underwriter is essentially the underwriter who agrees to purchase the highest amount of principal, i.e., the one listed first in the area where every underwriter and the specific amount of principal it agreed to purchase are written. I’ve attached CMB series 98a to demonstrate. On page 16 of the circular, we can see that Scotia agrees to purchase 900k worth of CMBs, making it the highest bidder. Then if I look in MTRS for trades by Scotia on the day this CMB series was issued, I see the following:

IMAGE was attached showing an example. 

The amounts allotted to each underwriter (as described in the circular, page 16) are roughly equivalent to the amounts that Scotia sells to each. Column “total_q” is in millions. Thus, RBC Dominion is allotted 450 millions according to the circular, and in MTRS we see Scotia selling 445 millions to them; this same logic applies to the other underwriters.


From: Andreas Uthemann <[AUthemann@bank-banque-canada.ca](mailto:AUthemann@bank-banque-canada.ca)> 
Hi Mustapha,

Great detective work there. How do you know who the highest bidding underwriter is? I could not find this information in the CMB circulars, and I could not find it in your spreadsheets that scraped the pdfs. 



From: Mustapha Al Bachir Faye <[MFaye@bank-banque-canada.ca](mailto:MFaye@bank-banque-canada.ca)> 
Hello,

I found the following concerning primary issuance of CMBs in MTRS. It seems that the ‘primaryMarket’ column is a reliable indicator of primary issuance trades. Specifically, for a given CMB series-opening, issuance manifests itself in two ways:
1)	There is one (or many) transactions involving CHT and the highest bidding underwriter, where CHT sells the entire series-opening’s principal amount to the latter. Following this transaction, the highest bidding underwriter then distributes (sells) to every other underwriter their respective amount, as indicated in the circular; OR
2)	There are no recorded transactions with CHT. However, the highest bidding underwriter distributes (sells) to every other underwriter their respective amount, as indicated in the circular.

From what I’ve seen so far, all CMBs issued appear in MTRS either in the form of case 1 or case 2. Sometimes, the amounts issued to each respective underwriter in MTRS are equivalent to those indicated in the circulars (accounting for fees like underwriting and commission fees), but sometimes the amounts are less. The same holds true for issue price – sometimes the same as in the circular, but sometimes different. Overall, though, it seems safe to say that issuance volumes, respective to each underwriter, are traceable in MTRS. 

If there is anything specific you would like me to check or data that I can provide, let me know.

Mustapha