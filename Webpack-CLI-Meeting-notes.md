## Meeting notes

To be more transparent and share the current state with the community, we are starting bi-weekly CLI Meetings, Recording them via Hangouts on Air and will share some notes about the meeting.


### 10.05.2019

Youtube: [Livestream Recording](https://www.youtube.com/watch?v=xJ5mTHeOrHU&feature=youtu.be)

- Output Reporter (ReporterPlugin) Idea (Devid)
- Webpack CLI GUI:
-> This is a bigger project and putting that inside the cli core would only create a big code base to maintain.
-> We should start more on another repo from interested developers and move on with that.
-> Yet we have great designs and we need to discuss and come up with a some smaller chunks people can work sharedly and not one person on the full project.
- Preparing an Issue with a List of things to migrate docs to webpack.js.org 
-> Waiting for the new changes of the webpack-cli.
- Follow-Up on the Pull-Request (Ferit)

### 28.03.2019

#### Topics:

- State of Webpack-CLI UI
  - We should be careful in doing duplicate work and use more existing  -> Scaffold is providing many features. The cli backend should use scaffold and provide it to the Frontend
  - Recommended Server Framework Expressjs as webpack-dev-middleware has already .
  - 
- State of Webpack-CLI
  - `next` branch exists for working on future topics (refactoring topic), great to start with for GSoC attendees, interested people.
  - Even will create a couple of Issues to fix certain existing issues.
  - Action: Label GSoC related issues, so that it is easier to start working on tasks / issues.
- State of Docs:
  - Especially Scaffolding _https://github.com/webpack/webpack.js.org/pull/2894, https://github.com/webpack/webpack-cli/issues/799, https://github.com/webpack/webpack-cli/issues/802_
  - Tutorial Ideas: Webpack-scaffold with Babel, PWA, Expressjs, etc. showing how to create them.
- Others (TBD):
  - GSoC Questions (watch Youtube Video).
  




### 12.03.2019

- Topics:
  - Webpack-cli UI (onboarding GSoC interested people).
  => We continued our discussion from here https://twitter.com/FokusMan/status/1105528977253416960 to understand what we need (we need a proper Design / a Designer still) and what approach makes sense for setting up a proper webpack configuration. There are two options: a) do it similiar to https://dotconfig.xyz/ or b) provide the same questionnaire like the cli is using. During our discussion, a proposal was to move with b) the same questionnaire, create a first rough UI and start asking for feedback. There were many more ideas but at this stage, we still need to really get feedback from developers (our users) to see what the need is and if it is similiar to VueJS CLI GUI. Might be worth also pinging them, once we have a prototype.
  - https://github.com/webpack/webpack-cli/pull/756 update on this PR.
  => State: Rishab is waiting for another contributor. Ferit will check with him and see if we can merge that one.
  - We discussed that there are many things documented on different places but there is a lack of an organized overview, where is what? and what is still missing. 
  => Ferit and others will try to start this. 

### 26.02.2019

- Youtube Link: https://www.youtube.com/watch?v=KgDuheOzA7I 

#### Focus

The focus of this meeting is about onboarding new people with our webpack-cli UI initiative inspired by VueJS CLI UI for scaffolding a new project. The initiative already started and can be followed on the [webpack-cli-ui](https://github.com/webpack/webpack-cli/tree/webpack-cli-ui) branch. Our idea is to provide a much easier way of setting up a project, basically providing all the features of the current cli and more with a nice UI. Discussions about possible designs for the frontend are discussed in issue [#654](https://github.com/webpack/webpack-cli/issues/654) and all topics are organized under the [UI+🕶 tag](https://github.com/webpack/webpack-cli/issues?q=is%3Aissue+is%3Aopen+label%3A%22UI+%F0%9F%95%B6%22).

For the webpack CLI UI topic a couple of things need to be started:

- Design Startpage / Dashboard
- New Design for Create a Project
- New Design to Open existing project
- Nice UI regarding showing existing webpack config and make it easy to change.


#### Other topics:

- We need to support webpack v5 until April. Open PR: https://github.com/webpack/webpack-cli/pull/763
- We need to focus on updating our Documentation, especially on webpack.js.org and go through all the content we have as Markdown within the Repo. Task is about reorganizing, improving it. Also get the whole Scaffolding topic out and make it more visible. -> Topic Ownership: @fokusferit
- webpack CLI refactoring (on hold). -> Topic Ownership: @ev1stenberg <- @dhruvdutt might be able to help here (optional)
- Open topics: 
  - Programmatic Scaffold interface -> external PR
  - Smoketests -> external PR 
  - MJS support -> Checkin with Sendil
  - establishing and documenting a clear release cycle



