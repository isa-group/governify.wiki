# Development policy

In order to guarantee a global project stability and quality, every change made on Governify should follow this development policy.

We distinguish between "_General development_", "_Before a demonstration_", "_After a demonstration"_:

## General development

1. There is not any strict test policy, nevertheless, _Developer_, should be sure that your changes are correct.

2. After building the war file, _Developer_ should annunciate it on Gitter and wait for _Release Manager_'s OK.

3. _Developer_ has to deploy on Heroku platform the war file.

4. After that, _Developer_ must execute integration tests:
    1. **demo-01-papamoscas**: either [automatic test](https://drive.google.com/open?id=0B1hunKP8fs4VWEhIVzFCR21XbEU) or [manual test](https://drive.google.com/open?id=1L_6mUDZmek-bWzrMCCgxh-nzw4RwvcrDxbGjua8OsJE) can be executed.
    2. **demo-02-drive-connector**: only [manual test](https://drive.google.com/open?id=1zAuUV2i1AcSc8A9GPsCvoEDinRUFhq87cypdeMPNgk0) is available.
    3. **demo-03-trello-connector**: only [manual test](https://drive.google.com/open?id=1IVdOviKO8eZUfgq1YhapraxVonmf4GiWeJsofyb1kNE) is available.

5. _Developer_ will have to update [QA datasheet](https://docs.google.com/spreadsheets/d/1oec4dajH0jaL4etjeFAT2ruIcfJFRUXShi3Q71ZRIEY/edit?usp=sharing) by including current deployed version vXX and a green background.
    1. **NOTE**: _If you **really** need to release something that broke any test, please mark this version with a red background and notify **immediately** it in Gitter_.
    2. Version number can be obtained by following the _Appendix_ below.

6. After passing all the tests, _Developer_ should notify it again to _Release Manager_.

7. If not, _Developer_ must perform a rollback using Heroku CLI (as described in the Appendix below). Then, notify it again to _Release Manager_ using Gitter.

## Before a demonstration

_Release Manager_ should guarantee that all Governify ecosystem is in a stable state, so he must check that everything is ready for a Governify demonstration:

1. _Release Manager_ has to check that [QA datasheet](https://docs.google.com/spreadsheets/d/1oec4dajH0jaL4etjeFAT2ruIcfJFRUXShi3Q71ZRIEY/edit?usp=sharing) is OK.

2. _Release Manager_ has to guarantee that every demo is OK by performing the steps described in each demo guide.
    1. **demo-01-papamoscas**: either [automatic test](https://drive.google.com/open?id=0B1hunKP8fs4VWEhIVzFCR21XbEU) or [manual test](https://drive.google.com/open?id=1L_6mUDZmek-bWzrMCCgxh-nzw4RwvcrDxbGjua8OsJE) can be executed.
    2. **demo-02-drive-connector**: only [manual test](https://drive.google.com/open?id=1zAuUV2i1AcSc8A9GPsCvoEDinRUFhq87cypdeMPNgk0) is available.
    3. **demo-03-trello-connector**: only [manual test](https://drive.google.com/open?id=1IVdOviKO8eZUfgq1YhapraxVonmf4GiWeJsofyb1kNE) is available.

3. If something is wrong, _Release Manager_ must create as issues as necessary in the corresponding repository. Also, it should be notified on Gitter.

## After a demonstration

_Release Manager_ should also guarantee that all Governify ecosystem continues being in a stable state:

1. All bugs found should be reported by _Release Manager_ by adding a new issue.

2. _Release Manager_ has to schedule a retrospective meeting in order to analyse demo results and plan future actions.

### Appendix: how to find Heroku app version and perform a rollback

1. Execute `heroku apps` to list all governify apps.
2. For each app X, execute `heroku releases --app X`
3. To perform a rollback to version Y in app X, type:  `heroku rollback vY --app X`