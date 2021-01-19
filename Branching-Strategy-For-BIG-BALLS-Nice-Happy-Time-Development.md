# Guidelines for this Project

This is my idea of good branching strategy for those with large nut energy. This way, we can work at multiple different features at once without worrying which code is breaking which the game. This will keep things organized and allow for us, with wildly different schedules, to dev independently without stepping on each others' toes. :^) pog amirite?

* The **master** branch will be the branch where we house "major" releases. Per say, this is where we would tag a release version, such as "v0.01". Only the **development** branch should be merged directly in to this pending approval from ALL developers (just u n me sexy).

     * The **development** branch should be a "Beta test" branch; that is, when we have something ready for full-game testing, it should be in this branch. After a full play test with a product we are happy with tagging a release version to, we may push it up into master. Think of it as a branch where we would do playtests, but where there are no issues with the code anywhere. Any and all **feature** branches, once feature tested, should merge into this branch.

          * The **feature** branches will be where we individually code and test each feature. These should be the only branches we push to directly from our PC's. Say we want to add a title screen, the process should be as follows:
               1. Branch off of **development** with the new branch having something along the lines of "title_screen_**feature**"
               2. In this branch is where you can begin adding and testing your feature. You may "clone" and push directly up to these branches, but make ONLY code changes related to this feature in here. Features can also be such as "update_nustack_assets_feature"; that is to say it doesn't necessarily need to be something a player would see.
               3. Test the feature.
               4. When it is found game is passing all testing requirements, you may then merge up to development for play-testing. 

