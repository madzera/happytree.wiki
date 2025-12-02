
The HappyTree API has a contribution organization in a very simple way, without
bureaucracy. All of this is done to further encourage the act of contributing
by third parties.

If you want to contribute, you just need to fork the project and work on the
current version of the project, which is specified in every reported issue
through the milestone section.

## Concepts

Every contribution is inserted within the **Issue** context which can be reported
by anyone and this **Issue** is related to the actual **Milestone** of the
project. Each **Milestone** represents a version number (the current
**Milestone** is 2.0.0), the official API version being developed at the moment.
Also, for each **Milestone**, there will always exist its respective **Branch**,
in this case named **2.0.0**. Below every version branch, there always exists its
respective *SNAPSHOT* branch; in this case it is **2.0.0-SNAPSHOT**, and
**every development must be done under this branch, known as snapshot version
branch.** So, there will always be a connection among **Issue**, **Milestone**
and **Branch** and this link is identified by the current version of the API
being developed at the moment.

At the end of the process, the **2.0.0-SNAPSHOT** branch will be merged into
the **2.0.0** branch, which will be the stable version branch, and after that,
the **2.0.0** branch will be merged into the **main** branch, which is the
official release branch.

### Milestones

Each milestone represents a version of the project and has an estimated date to
be concluded. The project can have the same number of milestones as the project
versions, currently being version **2.0.0**.

The milestone is a concept that is used only for internal purposes; the external
collaborators cannot handle it.

### Issues

Any collaborator can create new issues. There are two ways of creating new
issues:
  - By a template;
  - By creating an empty issue.

When the collaborator pushes the button to create a new issue, he will go to a
page to specify the type of the issue through a template or just create a new
empty issue.

By selecting a template, it will automatically generate all inputs that the
collaborator needs to fill; there is no need to worry here.

Another option occurs when the collaborator decides to create an empty issue
without templates. To do this, the collaborator has to respect some rules for
better comprehension and organization of ideas. Just put in the title the
prefix corresponding to the current *Milestone* version, for example:
**[2.0.0] - Print Hello World**. It is very important that this prefix
(**[2.0.0] -**) be placed.

In addition, it is only necessary to define the type of **Issue** to be created.
Each type is represented by a *Github Label*. Below are the labels that will
define what each issue proposes:

| Label  | Description  |
|---|---|
| type: adaptive  | Request/Feature change issue  |
| type: bug  | Bug found  |
| type: documentation  | Issue for API doc and .md Files  |
| type: enhancement  | Issue for improvements and refactoring  |
| type: feature  | Issue for new functionality/feature  |
| type: question  | I have a question  |
| type: suggestion  | Give us any suggestion about anything  |
| type: test  | Issue for unit test  |
| type: urgent-bug  | Notification for high priority bug  |

Regardless of the type of issue, the collaborator may feel free to organize ideas
as he wishes, with the exception of the **type: bug** and **type: urgent-bug**
issues. Those types deserve special treatment in their description, because it
facilitates the work of correcting bugs if an issue, in its description, has
the following topics in this order:

1. What was done;
	* Describe in an objective and summarized manner what has been done.
2. What happened;
	* Describe in an objective and summarized way the result of what happened.
3. What was expected to happen;
	* Describe in an objective and summarized way the result that was expected.
4. Steps.
	* List and detail the step-by-step of what was done, if preferable, with
	some screenshots.

When a collaborator publishes a new issue, it does not mean that the issue will be
treated immediately, as this issue will receive feedback from the HappyTree Team,
represented by black labels; these labels can be:

| Label  | Description  |
|---|---|
| status: waiting-for-triage  | Issue that has not been seen yet  |
| status: accepted  | Accepted issue  |
| status: declined  | Declined issue  |
| status: declined-duplicate  | Declined. Duplicate issue  |

After the collaborator has their issue accepted, this issue
will certainly be present in the current or next release. So, the collaborator
has the possibility of tracking their issue through the white label information
provided by the HappyTree Team over the course of time:

| Label  | Description  |
|---|---|
| phase: backlog  | Issue that is in backlog phase  |
| phase: in-progress  | In progress issue  |
| phase: testing  | Issue in testing phase  |
| phase: done  | Issue that is concluded and will be in the current release  |
| phase: next-release  | Issue that will be in the next release  |

### Branches

The HappyTree API strategy of handling development branches consists of working based
on version; in other words, a version number drives the link among **Issues**,
**Branches** and **Milestone**.

<p align="center">
  <img alt="Image of version 2.0.0" src="https://github.com/madzera/happytree/blob/2.0.0/.github/resources/versioning.png"/>
  </a>
</p>

This strategy of workflow is known as **Release Flow**, where, from the **main**
branch, a respective branch for each release is created; in this case, creating
the **2.0.0** branch under the **main** branch.

<p align="center">
  <img alt="Image of version 2.0.0" src="https://github.com/madzera/happytree/blob/2.0.0/.github/resources/happytree_branches.png"/>
  </a>
</p>

In this way, new features and fixes are made in dedicated branches and merged
into the **2.0.0** branch first before going to **main**, ensuring a good
separation between stable and development code.

Knowing the current version on which the work will be done, through the milestone,
there will be only one branch below the **main**, and its name will represent
the current version. **All developments, made by HappyTree Team and external
collaborators, must be children of this branch's snapshot.** In an example
of v2.0.0, the **main** branch will have only one branch child called **2.0.0**
and below this, **2.0.0-SNAPSHOT**.

Below the snapshot version branch, **2.0.0-SNAPSHOT**, the collaborator creates
his branch with no restriction, but as a recommendation, it will be nice if the
created branch follows the format: **2.0.0-issueId**, where *issueId* is the
GitHub Issue ID reported by any user. For example, if there is an Issue #100,
the branch name would be **2.0.0-100**.

## Workflow

The user who wishes to contribute follows a workflow partially described in those
previous sections. The workflow summary consists of creating/working on an issue
that belongs to a version represented by a milestone, and their commit is done on
a branch that is inside another branch that represents the version itself.

The following workflow consists of:
1. The collaborator who will contribute creates an issue or opens an existing issue;
2. The collaborator sees/associates the current milestone (version) being developed;
3. If the collaborator created a new issue, he has to wait for the response confirming
whether the issue was accepted;
4. If the issue is accepted, then the collaborator forks the code;
5. The collaborator creates a branch from the current snapshot version branch
(e.g., 2.0.0-SNAPSHOT for v2.0.0 milestone and issue ID 100, the branch name
would be **2.0.0-100**);
6. The collaborator requests a pull request for the current snapshot version
branch;
7. If the collaborator's pull request is accepted, he is able to track his changes
through the white label feedback indicating whether the issue has the *done*
label.