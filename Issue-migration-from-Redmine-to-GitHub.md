We are migrating Charm++'s Redmine issues (https://charm.cs.illinois.edu/redmine/) to Github issues.

**Important:** remember to **unwatch** the Github repository to avoid receiving lots of Email notifications (set notifications setting to *ignoring* on the top right of the repo).

## Which information do we need

For a full migration of each user's issues, we need the following information:

- GitHub **username**.
- GitHub **personal access token**. This can be created by going to *Settings → Developer Settings → Personal access tokens*, *Generate new token*. We only need the following scopes:
  * **public_repo** (required, used to create GitHub issues/comments for the user)
  * **notifications** (optional, used to disable notifications for imported issues/comments)

![](https://i.imgur.com/nKPf2PN.png)
![](https://i.imgur.com/wzIjaFP.png)

Partial migrations are also possible, with the following restrictions:

1. Without the GitHub username and token, issues and comments will be created as the *pplimport* user, but will have the real name (from Redmine) as text in the body of the issue/comment (see https://github.com/testppl/charmtest/issues/1 as an example).

1. With the GitHub username, but without the GitHub token, issues and comments will still be created as the *pplimport* user, but will have the GitHub username added to the full name in the body and as assignee (see https://github.com/testppl/charmtest/issues/1897 as an example).

1. With the GitHub username and token, issue and comments will be created as the particular user (see https://github.com/testppl/charmtest/issues/1584 as an example).

## What will be migrated

### Issues

#### migrated:
- All Charm++ issues (without Projections etc., with issue numbers matching the Redmine ones)
- Body
- Creation date
- Author
- Issue labels (bug, feature, ...)
- Assignees
- Milestones (6.9.0, ...)
- Status (Open, Merged, ...)

#### not migrated:
- Status changes (only most recent status will be reflected)
- % done
- Start date
- Due date

#### to check:
- Category (AMPI, ...); maybe convert into project feature of GitHub
- Priority
- Attachments


### Comments on issues

#### migrated:
- Author
- Body

#### not migrated:
- Date (the order of comments will still be correct, and original date will be added to the comment)

