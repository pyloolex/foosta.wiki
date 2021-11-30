# Draft of possible statistics

- Number of events participated in (x)
- Events (x)
------------------------------------------
- Elo (coefficients 400 and 32)
- Team goals (related to matches only)
    * team goals scored
    * team goals conceded
    * team goals difference 
    * scored goals per game average
    * conceded goals per game average
- Longest streaks
    * Participated in events without skipping occurrences (matches/tournaments together)
    * win streak (matches/tournaments separately)
    * without wins (matches/tournaments separately)
- Current streaks
    * Participated in events without skipping occurrences (matches/tournaments together)
    * win streak (matches/tournaments separately)
    * without wins (matches/tournaments separately)
- Points in matches, % of wins (sorted by points of course)
- Gold, Silver, Bronze medals, % of gold medals (sorted by gold medals)

- Chart showing the elo history for one player
- Table showing the events for one player (W/D/L, G/S/B/nothing)

- Personal stat: "When I play with him, I W/D/L | G/S/B/nothing in % cases" (7 columns, each is sortable, default - G, +column count how many times I played with him)
- Personal stat: "When I W/D/L | G/S/B/nothing, he is in my team in % cases" (7 columns, sortable, default - G)
- The same for when I play versus him ^^^
- The same for when I wdl, he plays versus me ^^^

-----------------------
# Design

## Personal page
Name
Chart combining events and elo history

Dropdown choose statistics (whenIplayWithHim, whenIwDlHeIsInMyTeam, whenIplayVersusHim, whenIwDlHeIsVersusMe)
Stats table

## Common
Dropdown choose stat (Elo, Goals, Streaks) 

elo
number of events
w/d/l %w
points in matches
g/s/b, %g