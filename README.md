# DataMining_FinalProject_UTSA2026
## Final Project for Data Mining in Spring 2026

The goal of this project is to determine what makes a good pitcher and how to ascertain an expected value from aspects of how a pitcher throws. 
This could be used to get an expected 'value' of a player before adding them to a team to be able to compare between multiple candidates.

The data used is from the MLB statcast system and is automatically requested inside the juptyer file. It is quite a lot of data so it is stored locally after running the request in the file.

After testing multiple models, a linear regression was found to be the best balance of accuracy and interpretibility as it also allows for a robust set of diagnostics to be ran.

The results found that pitchers with a higher diveristy in their pitch types and those that add higher spin to the ball often resulting in more value than pitchers that not exhibit these qualities.
