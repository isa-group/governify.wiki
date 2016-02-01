# Development policy

In order to guarantee a global project stability and quality, every change made on Governify should follow this development policy.

We distinguish between "_General development_", "_Before a demonstration_", "_After a demonstration"_:

## General development

1. There is not any strict test policy, nevertheless, you should be sure that your changes are correct.
2. After building the war file, you should annunciate it on Gitter and wait for Release Manager's OK.
3. Deploy on Heroku platform your war file.
4. Execute manual integration tests by following all demo steps described in each demo guide.
5. Update [QA datasheet](https://docs.google.com/spreadsheets/d/1oec4dajH0jaL4etjeFAT2ruIcfJFRUXShi3Q71ZRIEY/edit?usp=sharing) by including current version vXX and a green background. _If you really need to release something that broke any test, please mark this version with a red background and notify it in Gitter_.
6. If your build is ok, notify it again to Release Manager.
7. If not, you should to perform a rollback using Heroku CLI (as described in [Heroku Docs](https://devcenter.heroku.com/articles/releases)). Then, notify it again to Release Manager using Gitter.

## Before a demonstration

Release Manager should guarantee that all Governify ecosystem is in a stable state, so he must check that everything is ready for a Governify demonstration:

1. Check that [QA datasheet](https://docs.google.com/spreadsheets/d/1oec4dajH0jaL4etjeFAT2ruIcfJFRUXShi3Q71ZRIEY/edit?usp=sharing) is OK.
2. Guarantee that every demo is OK by performing the steps described in each demo guide.
3. If something is wrong, a new issue should be created in the corresponding repository. Also, it should be notified on Gitter.

## After a demonstration

1. All bugs found should be reported by adding a new issue.
2. Release Manager has to schedule a retrospective meeting in order to analyse demo results and plan future actions.

### Appendix: how to find Heroku app version and do a rollback

1. Execute `heroku apps` to list all governify apps.
2. For each app X, execute `heroku releases --app X`
3. To perform a rollback to version Y in app X, type:  `heroku rollback vY --app X`