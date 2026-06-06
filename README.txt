Office World Cup Predictor - Template V2

What is new:
- A dedicated Templates tab.
- A clean teammate_prediction_template_v2.csv.
- Coworkers fill only the Pick column.
- Import validates exact team names, group membership, rounds, slots, and required profile fields.
- Import automatically adds the coworker and their predictions.

How to use:
1. Unzip this package.
2. Open index.html.
3. Go to Templates > Download Teammate Template CSV.
4. Send the CSV to coworkers.
5. They fill the Pick column and send it back.
6. Go to Templates > Import Completed Template.
7. The app adds them and populates their predictions.

Important:
- Team names must match exactly.
- A valid team list is included at templates/valid_team_names.txt.
- Flags are local files in flags/.
- Online refresh remains available through API-FOOTBALL / API-SPORTS.

Update in this version:
- Duplicate group-team picks are now blocked in prediction sheets and official results.
- Once a team is selected in a group, it disappears from the remaining rank dropdowns in that same group.

Update in this version:
- Knockout bracket is now dependent on each coworker's own group predictions.
- Round of 32 is generated from their group rankings.
- Later knockout dropdowns only show teams advanced by that coworker in the previous round.
- Changing group rankings clears dependent knockout picks to avoid invalid brackets.

Update in this version:
- Detailed leaderboard summaries are now available per user.
- Click Details beside each coworker to see group-by-group predictions, knockout path, bonus picks, completion warnings, and score breakdown.

Update in this version:
- Detailed leaderboard now shows prediction vs actual result per person.
- Group summaries compare predicted rank against actual rank and show points earned.
- Knockout summaries compare predicted winners against actual winners entered by the commissioner.

Update in this version:
- Added score predictions for all group-stage matches.
- Commissioner can enter official match scores in Results.
- Leaderboard includes score-prediction points and detailed prediction vs actual score comparisons.
- Template export/import now supports SCORE rows using format like 2-1.

Update in this version:
- Reduced oversized fonts and made the dashboard more compact.
- Added score predictions for knockout matches.
- Added official knockout score entry.
- Leaderboard now includes separate Group Scores and KO Scores columns.
- Detailed summaries compare knockout score predictions against actual knockout scores.

Update in this version:
- Knockout score layout fixed so long team names do not overlap score boxes or neighboring cards.
- Score inputs now sit on a separate centered line under each matchup.

Update in this version:
- Added Team Information tab.
- Choose a team to see visual profile cards, strength bars, key players, squad table, and office-pool notes.
- Team info can be refreshed online using the same API-FOOTBALL / API-SPORTS key from Online Refresh.

Update in this version:
- API status wording improved.
- If the API connects but no matches are finished yet, the app now reports this clearly instead of implying an error.
- Leaderboard scoring only updates when finished fixtures/standings are available.

Update in this version:
- Team Info API refresh now first pulls teams by league=1 and season=2026 to map correct API team IDs.
- It then attempts squads, fixtures, and team statistics.
- Added diagnostics cards showing API team ID, competition team count, squad status, fixture count, and statistics status.
- This makes it clear when missing team info is because official squads/statistics are not yet published or not available on the free API plan.

Update in this version:
- Rebuilt the Saudi-time schedule patch safely.
- Preloaded all 72 group-stage fixtures with stadium/city and kickoff time displayed in Asia/Riyadh.
- Schedule KSA tab should load immediately without requiring API fixture data.

Update in this version:
- Added announced knockout schedule metadata to knockout prediction cards.
- Round of 32 through Final now display match number, Saudi Arabia time, venue, and city.
- Official Knockout Scores section also shows knockout schedule metadata plus the third-place match info.
