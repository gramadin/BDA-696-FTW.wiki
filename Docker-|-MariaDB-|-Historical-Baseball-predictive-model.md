# Overview
## What to predict?
> Will the Home Team win the game?

### Source
> [Baseball data](https://teaching.mrsharky.com/data/baseball.sql.tar.gz)

> Why docker?
>> reproducibility and mobility

# Data Wrangling Steps
![some sql](https://cdn.discordapp.com/attachments/768209621092794380/790248209292853268/unknown.png)
## Creation of time zones for circadian rhythm features
> `insert into circ_rhythm
	(city, t_name, time_zone)
values
	('Arizona','Arizona Diamondbacks',-2),
	('Atlanta','Atlanta Braves',0),
	('Baltimore','Baltimore Orioles',0),
	('Boston','Boston Red Sox',0),
	('Chi Cubs','Chicago Cubs',-1),
	('Chi White Sox','Chicago White Sox',-1),
	('Cincinnati','Cincinnati Reds',0),
	('Cleveland','Cleveland Indians',0),
	('Colorado','Colorado Rockies',-2),
	('Detroit','Detroit Tigers',0),
	('Houston','Houston Astros',-1),
	('Kansas City','Kansas City Royals',-1),
	('LA Angels','Los Angeles Angels',-3),
	('LA Dodgers','Los Angeles Dodgers',-3),
	('miami','Miami Marlins',0),
	('Milwaukee','Milwaukee Brewers',-1),
	('Minnesota','Minnesota Twins',-1),
	('NY Mets','New York Mets',0),
	('NY Yankees','New York Yankees',0),
	('Oakland','Oakland Athletics',-3),
	('Philadelphia','Philadelphia Phillies',0),
	('Pittsburgh','Pittsburgh Pirates',0),
	('San Diego','San Diego Padres',-3),
	('San Francisco','San Francisco Giants',-3),
	('Seattle','Seattle Mariners',-3),
	('St. Louis','St. Louis Cardinals',-1),
	('Tampa Bay','Tampa Bay Rays',0),
	('Texas','Texas Rangers',-1),
	('Toronto','Toronto Blue Jays',0),
	('Washington','Washington Nationals',0);`
## Jet Lag effect
> `((select time_zone from circ_rhythm cr where tbc.opponent_team_id = cr.team_id)-(select time_zone from circ_rhythm cr where tbc.team_id = cr.team_id)) as Net_Jet_Lag -- positive values are travel east negative values are travel west`
![Jet Lag](https://cdn.discordapp.com/attachments/768209621092794380/790263760261873674/unknown.png)

## Dealing with Nulls
Each feature was assessed for null creation and handled on a case by case basis.
For cases were all numerator values were also in the denominator divide by zero 
> handled using `nullif(,0)` preceded by `ifnull(,0)` to assign a value of 0 where there would be a null

For cases like the comparison of strikeouts to walks _K_BB_ a divide by 0 would indicate a positive pitching scenario for the team and assigning a 0 would negate the success of the pitching for the team.
![K_BB](https://cdn.discordapp.com/attachments/768209621092794380/790255413080752198/unknown.png)
> handled by taking the average of feature over the time period the feature was observed. `avg(K)` High values would indicate solid pitching by the team.

The same method was used for "negative" indicating features like walks over strikeouts _BB_K_ where a high value would indicate poor performance.
![BB_K](https://cdn.discordapp.com/attachments/768209621092794380/790254463326879784/unknown.png)

Before finalizing the df a few nulls were left that were labeled as regular season games that involved at least 1 non MLB team. Those rows were dropped.

![nulls](https://cdn.discordapp.com/attachments/768209621092794380/790259880610627605/unknown.png)

# Features Created
Took the features that had random forest importance scores greater than 0.1 and group them together. Next, I assessed the top look window for each feature and created a final DataFrame that was comprised of the _best_ feature-look window combos.

![final DF](https://cdn.discordapp.com/attachments/768209621092794380/790255872986972220/unknown.png)


## Hypothesis
### Things that effect mental function and create a mental block will impact game results
#### Separate the Away game and Home Game and then compare via difference or ratio
> Feature weight may be different for away and home.
> Does the same model method give similar results when assessed for win @ home and win @ away?

## What didn't work
The majority of stats were poor at predicting a home team win.
The Jet_Lag feature mirrored the home away ratio nearly exactly

### Why?


## What did work
 Top 5 features
![top 5](https://cdn.discordapp.com/attachments/768209621092794380/790271216996843530/unknown.png)

### Why?
In most cases the longer look back window of 180 resulted in a higher raked importance compared to peers.
This was particularly true for features at the top of the list


# Random Forest
> ~50%
Needs to be calibrated to get a refined accuracy

![](https://cdn.discordapp.com/attachments/768209621092794380/790274108738764810/unknown.png)
# Recommended method
Pick the Home Team
## Why?

> Model mirrors the home team winning likelihood.

# Other Thoughts, where to go from here
## Take a deeper look at team patterns and find the team sweet spot for a win.
![Visualizing team stats against wins and losses](https://cdn.discordapp.com/attachments/768209621092794380/790266294305554453/unknown.png)
## Explore features more for relationships or lack of relationships
![](https://cdn.discordapp.com/attachments/768209621092794380/790269814315810837/unknown.png)
## Branch Models into division
Most games are held inter league (NL/AL) and weighted heavily in the teams own division (West, Central, East)
Branching models to asses games that are/are not inter-division could refine the models to use different scenarios
> this could replace the circadian rhythm feature since it is more often then not a game outside of division that results in a time change.
