# How-Does-NIL-Affect-AVG-NFL-Rookie-Ages?
Zen Zwaan 
Final class project for INFO 4617 looking at college football and NFL data. I will be looking at if NFL rookie age has risen since NIL money has been implemented, further how much does draft order and position play a role in the rookie age. My theory is that if players are making more money in college why go to the NFL early? to make money? Also this information is really important to NFL draft offices because if players are lagging behind in college football than that takes away from prime years 
that the NFL teams are paying so much more money for so this information is relevant

Data: For this I made requests to the CFBD or CFB API every 1.5 seconds till I had pre and post nil information. I also want to leave out players specific information like there full names and DOB. I know this info is still public but its not fully needed here so might as well lend some privacy where I can. 

Methods: I requested NFL draft picks for 2010-2026 and transfer-portal counts from the CFBD API. Birth dates come from the nflverse players.csv, and the nflverse draft_picks.csv gives player IDs and positions.
I joined birth dates to picks by gsis_id, falling back to pfr_id. 29 of 4,350 picks had no birth date and 1 had an impossible age, so 4,320 rookies remain. Every pick matched a CFBD record. My ages agree with the source’s own age column within 
1 year for 99.3% of players. Than I got into computing the median age for each draft class and for each era. I looked at the gap between the eras with a Mann-Whitney U test and a 2,000-sample bootstrap 95% confidence interval for the difference in medians.
made sure to look and re-ran the comparison without the COVID classes with only the five classes on each side of NIL. I compared the share of rookies under 22 and aged 24 or older in each era using chi-square tests.
I split the comparison by draft round and by position group. Kickers, punters and long snappers are left out because there are too few of them.

Findings: the rookie age rose after NIL. The median age went from 22.55 before NIL to 22.80 after about 3.0 months older. Before NIL was trending the opposite direction: the median fell from 22.71 in 2011 to 22.38 in 2021.
This is not only COVID eligibility. Leaving out the 2022 and 2023 classes still leaves a gap of about 2.6 months. Looking at only the five classes before and after NIL makes the gap larger at 4.3 months.
The extra age comes from players staying longer. The share of rookies aged 24 or older nearly tripled from 4.2% to 12.0%. The share of rookies under 22 only dropped from 27.3% to 24.8% which is not massive.
Draft round: rounds 2-7 got older most of all in round 6. First round picks went the other way and got 3.4 months younger. Top prospects still seem to leave quick because a first-round contract is worth more than NIL money in most cases
Positions: all 8 position groups are older after NIL. QBs changed most and DBs runner up. RBs changed least
Limits: this is a before-and-after comparison so it cannot fully prove that NIL alone caused the rise. The transfer portal and COVID eligibility changed college football at about the same time and there are only five post-NIL draft classes so far.

How to produce: The first step would be to make a copy of the repo, Next install all the python packages. Step three would be to get a free API key from CFBD (collegefootballdata.com). Than you can run the notebooks with your own key! Notebooks 1 and three call on the API so those take a few minutes to run for the first time. 
