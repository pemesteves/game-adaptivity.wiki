**MAIN GOAL:** Correlate players' profiles with their preference for certain game content

# What can be used to create players' profiles?

1. **Demographic data**
   * Gender
   * Age
   * Home Location
   * Born Location
   * Level of Education
2. **Personality**
   * Use of BFI-10 (with the 11th question) to create profiles
3. **Gaming Experience**
   * Experience with games in general
   * Experience with platformers
   * Experience with Super Mario Bros.

# Which content can be adapted and how to adapt it

* **Blocks / Boxes**:
   * Number
   * Placement
* **Coins**:
   * Number
   * Placement
* **Enemies** (there are different types of enemies ➡️ maybe study the effect of each type?):
   * Number
   * Placement
* **Gaps / Holes**:
   * Height
   * Number
   * Placement
   * Width
* **Platforms**
   * ~Movement Direction~
   * Number
   * Placement
   * ~Slope~
* **Powerups**
   * Number
* **Spawn Points**
   * Number = Enemy Placement

# What data should be collected to correlate these two variables?

* Players' qualitative feedback (?) ➡️ Is it important?
   * Questions like: How do you feel about the width of the spaces?
       - Too narrow
       - Perfect size
       - Too large
* Players' in-game behavior
   * Number of players' jumps
   * Did the player die in a gap?
   * ...
* Collect data of the overall experience with the questionnaire and study, or even if people would like to have a game that would adapt to their profiles (?) ➡️ Is it important?

# How will the data be collected?

* Concluding the test sends an AJAX request with the data into a Google Script.
* The [Google Script](https://script.google.com/macros/s/AKfycbym0N_gk71EJgRuFozPkJzV78dIdNvcYxLiaRhBypCBWFIyL311B1R80btiMIJQKdV_/exec) will store the data in a [Google spreadsheet](https://docs.google.com/spreadsheets/d/1S3oo0GGylwNydbf7TdeId_PnZUJcsmAGlFWhBjKkG2U/edit).

* **TODO**: Decide if everything will be in the same spreadsheet or if it can be split into several spreadsheets (this can also be done after data has been collected).

# Where will we deploy the prototype?

* [itch.io](https://itch.io)
   * Current link: [https://pemesteves.itch.io/test](https://pemesteves.itch.io/test?secret=d85VQu6WaS2LRTmUEDnvJgRIag)

# What is the target group?

* Everyone: share the prototype with gaming and game dev communities on itch.io, Discord, Facebook, and Twitter.

# Work Plan
![Gantt Chart](https://user-images.githubusercontent.com/36743339/158365172-82f5bfc2-0432-4891-906e-59f528abb2bc.png)

