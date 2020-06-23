_This topic was worked on by Nathan._
![](https://miro.medium.com/max/3006/1*U62uxIOclJe-Lyre14p_rQ.png)
## What is CI / CD

> A method to frequently deliver apps to customers by introducing automation into the stages of app development  
>-Red Hat

CI/CD stands for_continuous integration, continuous delivery, and continuous deployments. The solution to the problems integrating new code can cause development and operations teams. The meaning between the two (three terms) is multiple; CI is an automation process for developers; when done successfully, it means that the code is built, tested, and merged.

CD in _CI/CD_ can, as highlighted before, meaning two things, Continuous delivery/ deployment, but they are almost identical; CD is the process of delivering it to the customer via deployments such as Heroku, Digital Ocean, or another hosting / VPS platform.

The one job function in the developing world that is actively busy with these jobs are DevOps,

### So many solutions
[CircleCI](https://circleci.com/)  
[Travis CI (com)](https://travis-ci.com/)  
[Travis CI (org)](https://travis-ci.org/)  
[Jenkins](https://www.jenkins.io/)  
[Drone.io](https://drone.io/) 

_Just to name a few._

**But why [Travis-ci.org](https://travis-ci.org/) instead of the others?**

At first, I wanted to use CircleCi to build the application and host it, but I did not like its cloud pricing plan.
![image](https://user-images.githubusercontent.com/13199349/85447741-41177680-b596-11ea-9280-9e59b4fd5e8a.png)
I can only run 1 job at a time but with travis-ci, I can run multiple builds which for the current level of my programming skills is needed as I want to host my personal and team dating project.

The biggest name in the business is Jenkins, whereas Travis is the runner-up. But why? 

The biggest reason to pick Travis over Jenkins is the initialization step; One has to be hosted internally, meaning I have to host it, while the other has a hosted solution that is easy to get started with and has a clear interface.

Both are free for open-source projects and is documented extensively. Jenkins is famous for anything from opensource to big enterprise projects as it is opensource thus, free. Travis is not.

Also, a fun fact but very important, Travis-CI, can be divided into two, [travis-ci.com](travis-ci.com) and [travis-ci.org](travis-ci.org).

Travis-CI *.com* was originally for private paid repo's while *.org* is for free public repo's. But as of May 2018, Travis-CI announced they would be merging both variants into Travis-CI *.com*. 

If I would want to migrate the build from one to another, I can simply follow the steps from [docs.travis-ci.com](https://docs.travis-ci.com/user/migrate/open-source-repository-migration#migrating-a-repository), which in a nutshell explain the following;
1. Log in travis-ci.com and go to my profile.
2. If not already done already, integrate the new Github Apps.
3. Give access to the repo's
4. Go to the migrate tab and select the repo('s) you want to migrate.
5. Confirm, and that's it.

### How I have used Travis

First thing I did:
Googled for travis-ci heroku node



## Sources
https://www.redhat.com/en/topics/devops/what-is-ci-cd
https://docs.travis-ci.com/user/status-images/  
https://docs.travis-ci.com/user/deployment/heroku/  
https://stackoverflow.com/questions/51925918/issues-with-deploying-to-heroku-via-travis-ci  
https://docs.travis-ci.com/user/tutorial/  
https://docs.travis-ci.com/user/deployment/heroku/  
https://dev.to/theloneking/deploy-a-node-app-to-heroku-using-travis-ci-37bh  
https://docs.travis-ci.com/user/deployment-v2/providers/heroku/
https://docs.travis-ci.com/user/migrate/open-source-repository-migration#migrating-a-repository
https://devops.stackexchange.com/questions/1201/whats-the-difference-between-travis-ci-org-and-travis-ci-com
https://stackshare.io/stackups/circleci-vs-jenkins-vs-travis-ci#pros
https://circleci.com/docs/2.0/project-build/
https://medium.com/@felipeluizsoares/automatically-deploy-with-travis-ci-and-heroku-ddba1361647f
https://medium.com/@DineshkumarGnanaprakasam/deploy-a-node-app-to-heroku-using-travis-ci-c8d7200a86de