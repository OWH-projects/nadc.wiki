The first version of NADC allows Nebraskans to search by donor name for the first time. It also provides a window to full receipt histories for committees.

This is great! But (we hope) it's just the start.

The most immediate need is a method to assign each donation to a particular race. We want to be able to show all candidates active in a particular election, to see giving to a certain kind of election (governors, Omaha mayors, etc) over time, and the like.

Unfortunately, NADC data leaves a lot to be desired on that front. Donations are tied to committees. Committees are tied to candidates (sometimes). And candidates, then, are tied to races (though the data is dirty, a free text field).

A rough outline of what that might take to get where we want to go:
1. Using FormB1 (Campaign Statement for Candidate Committees) grab the minimum  "report start date" for each "election date" that is anything but an Annual Report (those filed by groups not participating in an election).
2. Use "Date Received" from FormA1CAND to tie each candidate to the race defined in step 1. 
3. Add new process to assign each donation to a race based on who the money was given to and the date of the donation.

Yeah, it'll be gross.





