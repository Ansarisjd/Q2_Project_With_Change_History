# Git Working with Changes & History## ObjectiveTrack code changes and manage commit history properly using Git.---## ScenarioEnhancing an existing Python application (`app.py`) with new features while tracking changes using Git.---# Step 1: Check Current Repository Status```bashgit status

Step 2: Modify app.py
Example code added:
print("Hello World")def add(a, b):    return a + bprint(add(5, 3))

Step 3: Check Modified Files
git status

Step 4: View File Differences
git diff

Step 5: Stage Specific Changes
git add -p app.py
OR stage full file:
git add app.py

Step 6: Commit Changes
git commit -m "Added addition functionality in app.py"

Step 7: Add Another Feature
Example:
def subtract(a, b):    return a - bprint(subtract(10, 4))

Step 8: Stage All Changes
git add .

Step 9: Commit Again
git commit -m "Added subtraction functionality"

Step 10: View Full Commit History
git log

Step 11: View Compact Commit History
git log --oneline

Important Git Commands Used
CommandDescriptiongit statusCheck repository statusgit diffView changes before staginggit add -pStage specific changesgit add .Stage all changesgit commit -mCommit changes with messagegit logView detailed commit historygit log --onelineView compact history

Conclusion
This project demonstrates how to:


Modify files in Git


Track changes


View differences


Stage selective changes


Commit updates properly


View commit history


These are essential Git operations used in real software development and DevOps workflows.
After creating the file, save it and run:```bashgit add README.mdgit commit -m "Added README documentation"


<img width="1041" height="370" alt="image" src="https://github.com/user-attachments/assets/b81e9e8e-0eb2-488f-b8b2-5a619e4254a3" />
