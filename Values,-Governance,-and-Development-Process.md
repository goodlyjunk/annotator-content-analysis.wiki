
Welcome to the annotator-content-analysis wiki! This document-in-progress includes information about our team culture, governance, and development practices, including task management and communication processes, and code review procedures.

## Team Values and Culture

As a project of the Goodly Institute, the Text Thresher (Annotator Content Analysis) team is committed to promoting a culture of doing and being good. This means not only that we are creating an open source tool that all humans can use to help us better understand ourselves and the human condition as revealed through text (doing good), but also that we all strive to continually grow into better -- more compassionate and useful -- people as we work together (being good). We are committed to building human institutions -- in the form of software and interactive practices -- that supplant and replace systems of domination whenever we can. We show care to one another and those we interact with, seeking to model, elicit, and encourage generous and cooperative behavior (even as we live in a society engineered for selfishness.) We value a diversity of perspectives and experiences, growing as we better understand one another. And we also recognize that we are all far more alike than we are different -- sharing many of the same foundational material and psychological needs. With a desire to help correct injustices of the past and present, we especially welcome, and include in our work, people who have been historically discouraged from the fields of science, technology, engineering, and mathematics. Our behaviors and communications, whether written or spoken, whether to one another or to people in our broader communities, reflect these values of the Goodly Institute. At a minimum, we expect team members to conform to the [Julia community standards](http://julialang.org/community/standards/). Finally, we know we will make mistakes. While the patience of our community and the individuals who make it is not unlimited, we are committed to solving problems and helping one another grow into better people rather than immediately seeking to punish transgressions. In the event of conflicts over work products or style, team members should feel comfortable seeking the third party mediation of any other team member including Nick Adams.

## Governance

The governance structure of the Text Thresher (Annotator Content Analysis) project seeks to be one of moderated consensus. Decisions about project direction, technologies used, order of operations, design considerations, agreements with funders, and even allocation of compensation will continue to be guided and moderated by Nick Adams. Each major decision has been and will be taken with input from the Senior developers (defined by contribution and commitment to the project) and usually with the input of the full team. As the project grows, this model may evolve into something that may be more formally described as a Consensus Model including a Senior Board and a Benevolent Leader (Nick Adams), closer in style to the iPython/Jupytr project: https://github.com/jupyter/governance/blob/master/governance.md. For now, team members can trust that the full team will value any input toward the goal of creating a research tool for general application. After all, while Benevolent Leader Nick Adams knows what the tool should do and has an increasing knowledge of programming architecture, he relies on the expertise of the development team. This project only succeeds to the extent that team members invest their creativity and good sense into the project. So, we want to encourage team members to feel ownership over the project and its goals/direction. 


## Development Process

The Text Thresher (ACA) team uses various tools and procedures seeking to 
* make everyday development smooth, productive and effective;
* make communication amongst all project participants effective with minimal overhead;
* create a technically sustainable project, with a common understanding of the architecture and implementation across the team, free of individuals as bottlenecks; and
* lower the barrier to new developers entering the project and understanding the system. (All of these goals have been articulated by the KBase project.)

### Communication and Task Management
Team communication occurs through four channels, depending on the type of communication.
* Asana: Task management. Each team member will be invited into the Text Thresher account on Asana. Asana allows us to keep track of all the tasks and sub-tasks of the project. Asana presents a user interface allowing all of us to see what work needs to be done, to assign ourselves or teammates to particular tasks, and even to set deadlines for tasks. In addition, detailed specifications or reference for particular tasks may be attached to the tasks. 
* Slack: Conversations about the work, questions about how to overcome particular challenges, background information, etc. Compared to Asana, this is the place where we collectively attain clarity about what is to be done before specifying what is to be done in Asana.
* Github: Issue tracking, bug-reporting
* Email: Meeting scheduling, other logistics, or one-off conversations unrelated to development per se.

Note that Slack "channels" like "aca_content_analysis" and "txt_thrshr_backend" correspond to Asana "projects" like "ACA - Annotator Content Analysis" and "txt_thrshr Backend"

### Code Review [let's edit this Code Review Process from KBase]

Purpose

All code that goes into KBase must be peer-reviewed: this allows the entire team of developers (both internal to the project and external community members) to organically grow a shared understanding of the system. This improves the overall quality of all code, transfers knowledge between team members, and builds a shared sense of responsibility for the overall outcomes. When problems and bugs inevitably are found, a team that shares ownership for the code treats them as a problem to be tackled as a team, rather than devolving into blaming dynamics.

Process

All changes to any repository will be submitted as pull requests (PRs) on Github, including documentation (which is to be treated as an integral part of the development process).

No pull request can be merged without meaningful review by at least one, preferably more, members of the team working on a given repository. The discussion in the PR should be satisfactorily resolved before the PR is merged. Ultimately, if a discussion is deadlocked, the team lead for the team that owns the repo will make a decision.

A good PR is one that tackles one individual problem in a fairly atomic way, and that consists of a moderate amount of code so that it can be reviewed relatively quickly. It is much better to break up a problem into several smaller PRs than to allow one to grow to a very large size.

Developers should use their judgment in calling out (via the @user mechanism) to anyone on the project who might have a special interest in a specific PR, or whose input might be particularly valuable.

Since all repositories must have testing enabled and integrated with the Github PR system (see below), a reviewer will indicate to the author any PR that breaks the test suite and that needs to be put in a test-compliant state.

In order for this process to work well without creating undue bottlenecks, the teams must be structured with enough people and expertise to provide meaningful review. Furthermore, more senior developers must make good code review an integral part of their workflow, both in terms of providing meaningful feedback to junior developers and colleagues, and in accepting and discussing reviews from junior members. This process ensures that junior members of the team are mentored into becoming good peer reviewers as a natural part of their everyday development work.

Github offers documentation about the PR process here (KBase uses the “Fork and Pull” model): https://help.github.com/articles/using-pull-requests.

### Coding Style Guide [let's harvest whatever is useful from elsewhere and edit.]
[Julia Code Style Guide](https://github.com/JuliaLang/julia/blob/master/CONTRIBUTING.md)

[AirBnB - ES6 Javascript Style Guide](https://github.com/airbnb/javascript)


 