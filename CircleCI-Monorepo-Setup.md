The monorepo setup has been deprecated as part of PR #36 (Devops/setup frontend circleci).

The following [blogpost](https://medium.com/labs42/monorepo-with-circleci-conditional-workflows-69e65d3f1bd0) and [repo](https://github.com/labs42io/circleci-monorepo) were used as a reference to perform the Monorepo setup.

In short, the [config.yml](https://github.com/codurance/open-space/blob/master/.circleci/config.yml) file runs three workflows - `ci`, `backend` and `frontend`.

The `ci` workflow runs the [circle_trigger.sh](https://github.com/codurance/open-space/blob/master/circle_trigger.sh) script (located in the root directory of our project). The script checks if there is a change in the packages/backend or the packages/frontend folder. If there is a change to a file in one of the two folders, the script will call a CircleCI API to trigger either the `backend` or the `frontend` workflow respectively.

The `circle_trigger.sh` requires an environment variable called `CIRCLE_TOKEN`. The token needs to be a Personal API Token generated according to the Circle CI [documentation](https://circleci.com/docs/2.0/managing-api-tokens/#creating-a-personal-api-token). After it has been generated, it can be added as an environment variable. Using a Project API Token is not appropriate since it does not provide write permissions.