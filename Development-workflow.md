# To view the current list of TODOs go [here](https://trello.com/b/7NKNRvSG/development) and look at the 'Backlog' column.

***
### Cards move from its current position to its right column 1 at a time

***

### Backlog -> Ready for Work

1. Pick any card from ~top of 'Backlog', and carefully examine its contents.
2. Please ensure that the card has at least one of 'bug' or 'feature' label.
3. You may move the card from 'Backlog' to 'Ready for Work' IFF you feel that there is enough information provided for you to fully complete the task. 

Please be VERY careful when doing this, as this is the most important transition on the board. IF you find that more information / clarification is required in the card, please post a comment on the card asking for such. 

***

### Ready for Work -> In Progress

1. Pick any card from ~top of 'Ready for Work'
2. When you start working on the card (this doesn't have to be actual coding, it can be setup, planning etc.) move it to 'In Progress'

***

### In Progress -> Code Review

1. Create a new branch off of master. Name it: \<fix/feat\>SR-\<TRELLO_CARD_NO.\>. For eg. if my card no. 4, and it has a label 'bug', the name of the branch would be fix/SR-4. If it had the label 'feature', it would instead be: feat/SR-4.
2. Update the card by adding this branch to the card in trello
2. Do all the dev work on this branch. You may NOT directly change QA or MASTER except under extremely rare circumstances.
2. When you believe you have completed the development work AND individual testing on your local machine, you may create a pull request on GitHub and add at least 2 other developers of your choice as reviewers.
3. At this point, you can move the card to 'Code Review'.

Note: If some adjustments are required after code review feedback, please move the card back to 'In Progress' and redo this process. 

***

### Code Review -> Ready for Review

1. A card will move into 'Ready for Review' IFF it has passed code review from BOTH reviewers AND successfully merged AND deployed to the proper site for qa testing.
2. Please notify in the comment of the card steps to qa whatever fix/feature you deployed.

Note: it might be worthwhile to self-qa once deployed.

***

### Ready for Review -> Ready for Deployment

1. Allocate time for qa. Note that it is not only important to ensure that whatever was supposed to fixed/added by the card is actually working, but equally if not more important to ensure that nothing else is broken in doing so.
2. Follow the steps in the comments of the card and check against the description of the card.
3. Once you deem its good enough, you can confirm in the comments
4. Move the card into 'Ready for Deployment'

***

### Ready for Deployment -> Done

Are you the original developer who worked on this card ? If not, then you must not push this into master and you cannot move this card into 'Done'.

If you are the original developer: 

1. Merge YOUR branch into MASTER. (double check that you are not merging QA into MASTER)
2. pull and Checkout the master into your local and re-check that everything is good to go.
3. Create a deployment request [here](https://trello.com/b/Gb5ai7OT/devops-release) and link your card with this one.
4. Once the card has been successfully deployed, check in the production site to make sure its working as expected.
5. If everything is okay, you may move this card into 'Done'