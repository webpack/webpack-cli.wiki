## Meeting notes

To be more transparent and share the current state with the community, we are starting bi-weekly CLI Meetings, Recording them via Hangouts on Air and will share some notes about the meeting.

### 12.03.2019

- Topics:
  - Webpack-cli UI (onboarding GSoC interested people).
  - https://github.com/webpack/webpack-cli/pull/685 update on this PR.
  - (optional) other stuff.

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



