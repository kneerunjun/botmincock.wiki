### What are estimates ?
---

At the start of every month every player shall quote the indicative number of days that he/she would like to play. This is just an `estimate` to indicate the sharing of the monthly expenses. If everyone can guess-timate the exact number of days at the onset of the month, life for the bot would have been much easier: For any given month the expenses would have been __equitably__(ratio) distrubuted among the members and __equally__ thru the month.

But this seldom is the case :

__Possible scenarios__

1. Player indicates higher availability but actually __underplays__ 
2. Player indicates lower avalability but actually __overplays__ the days
3. Player indicates __exact availability__ 
4. Also since the expenses are updated to the bot at not only before the month but during anytime of the month, the bot needs to re-calculate the daily debit for each passing day. With the aim to cover all the expenses, the bot does so by __differentially charging each of the players for each day.__

> Daily recovery = (Expenses for the month - Recovered funds from debits)/ number of days remaining 
> Player daily debit = Daily recovery * (Ratio of play estimates)+ _debit correction_

```
Estimates

Player 1    : 31 days
Player 2    : 31 days 
Player 3    : 15 days 
Player 4    : 15 days 
------------------
Total       : 92 days 
```

```
Ratios

Player 1    : 0.33
Player 2    : 0.33 
Player 3    : 0.16 
Player 4    : 0.16

```

### Calculating the day debit
----
Say on day 01 (31 days for recovering the expenses) of the month, Lets assume the court booking expenses to be 9000(typical) 

```
Player 1    : Present
Player 2    : Present
Player 3    : Present
Player 4    : Absent
```

Effectively this day should recover about `290.32 =(9000/31)` Please notice how since __player4 is absent he wouldn't be charged anything.__ But for the total expenses and the days remaining the bot tries to __equitably__ distribute the __expenses__ for the day.

```
Player 1 Debit    : (9000/31)*(31/92) = 97.82
Player 2 Debit    : (9000/31)*(31/92) = 97.82
Player 3 Debit    : (9000/31)*(15/92) = 47.33
Player 4 Debit    :
------------------- 
Total for the day : 242.97  
```

### Debit correction, or deficit in the recovery due to player absentees
-----

As you can notice that since the number of players who played today weren't exactly enough, and the bot has no way to tell this until the day had elapsed. 
Pending recovery for the day = 290.32 - 242.97 = __47.35  is what is deficit for the day__. This deficit is then equally redistributed amongst players who have played for the day. 47.35 /3 = 16 INR is added to the debit of the players who played.

```
Player 1 Debit          : 113.82
Player 2 Debit          : 113.82
Player 3 Debit          : 63.33
Player 4 Debit          : 0.00
------------------- 
Recovery for the day    : 290
```
Please note when balancing the recovery deficit the bot will not consider the estimate ratio, but equally distribute the deficit amount among the players who played on the day. This happens everyday using a cronjob at fixed time during the day. 


1. Gets the expenditure for the month
2. Splits that with the number of days remaining
3. Day debit is then compared to day recovery
    - Day recovery < day debit 
        - This happens when players are absent but have provided indicative estimates.
        - There is always a deficit in the recovery
        - A cronjob will run in to re-distribute the deficit among the players who attended that day.
    - Day recovery >day debit 
        - This happens when players who havent estimated turn up to play

### What if the cronjob misses settling the deficit ?
----

Electricity cuts, or unplanned downtimes may affect the cronjob and it effectively can miss settling the deficits for the day. Which means the debits for the day __aren't really settled__. This is not an issue since the following day debits will account for the recovery already done and the day debits is calculated considering what has been already recovered.

### Daily cycle of re-calculating debits, corrections :
---

Lets say on day one the manager added new expenses amounting = 3800 towards the purchase of shuttle boxes. 
Total expenses on day 02 = 9000 - 290 + 3800 = __12510__

On day 02 player 04 decides to turn up as usual.
```
Player 1    : Present
Player 2    : Present
Player 3    : Present
Player 4    : Present
```

Notice how the expenses are divided by the number of days remaining. 
```
Player 1 Debit          : (12510/30)*(31/92) = 141
Player 2 Debit          : (12510/30)*(31/92) = 141
Player 3 Debit          : (12510/30)*(15/92) = 71
Player 4 Debit          : (12510/30)*(15/92) = 71
------------------- 
Recovery for the day    : 424
```
On day 03  player 02 decides not to play 

```
Player 1    : Present
Player 2    : Absent
Player 3    : Present
Player 4    : Present
```

Total expenses = 12510 -424 = 11683

```
Player 1 Debit          : (11683/29)*(31/92) = 135
Player 2 Debit          : Absent
Player 3 Debit          : (11683/29)*(15/92) = 66
Player 4 Debit          : (11683/29)*(15/92) = 66
------------------- 
Recovery for the day    : 267
```

Cron job pitches in and redistributes the deficit among the players who played
Recovery deficit = (11683/29)-267 = 135

```
Player 1 Debit          : (11683/29)*(31/92) = 210
Player 2 Debit          : Absent
Player 3 Debit          : (11683/29)*(15/92) = 111
Player 4 Debit          : (11683/29)*(15/92) = 111
------------------- 
Recovery for the day    : 432
```

### Can a player change the estimate in the month ?
-----

Short answer - __NO__

There is currently no such provision to change the estimate after the first valid response to poll. But in the future if the populatr demands says so we can see if this can be accomodated.

### When a player does not answer poll / provide estimates:
----

This is the classical case when a player misses to provide estimates, or does not respond to polls. Not doing so would mean there isn't an estimate for the user at all. If such a player then wishes to play and marks his attendance, the bot will consider a default playdays estimate for the user. 

> Default play days estimate = full month 

Attending any more days of club play in the month following the first mark of attendance the bot will consider this as the estimate. 
