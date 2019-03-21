We are migrating Charm++'s Redmine issues (https://charm.cs.illinois.edu/redmine/) to Github issues.

**Important:** remember to **unwatch** the Github repository to avoid receiving lots of Email notifications (set notifications setting to *ignoring* on the top right of the repo).

## Which information do we need

Each user can choose from three levels of migration. Depending on the level, we need different types of information.

1. Full migration
2. Partial migration (GitHub account name only)
3. Name only


### 1. Full migration

Create issues and comments as a particular GitHub user. See https://github.com/testppl/charmtest/issues/1584 as an example.

We need the following information:

- GitHub **username**.
- GitHub **personal access token**. This can be created by going to *Settings → Developer Settings → Personal access tokens*, *Generate new token*. We only need the following scopes:
  * **public_repo** (required, used to create GitHub issues/comments for the user)
  * **notifications** (optional, used to disable notifications for imported issues/comments)

![](https://i.imgur.com/nKPf2PN.png)
![](https://i.imgur.com/wzIjaFP.png)


### 2. Partial migration (GitHub account name only)

Issues and comments will be created as the *pplimport* user, but will have the GitHub username added to the full name in the body and as assignee. See https://github.com/testppl/charmtest/issues/1897 as an example.

We only need the **GitHub username** for this type of migration.

### 3. Name only

Issues and comments will be created as the *pplimport* user, but will have the real name (from Redmine) as text in the body of the issue/comment. See https://github.com/testppl/charmtest/issues/1 as an example. We do not need additional information from the user.

Note that the migration is a one-time event and it is difficult to later change user names etc. in GitHub.
For users that do not choose a migration type, we will migrate with option (3) above.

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

