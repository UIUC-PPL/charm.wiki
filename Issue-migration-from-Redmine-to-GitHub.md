We are migrating Charm++'s Redmine issues (https://charm.cs.illinois.edu/redmine/) to Github issues.

**Important:** remember to **unwatch** (set to "Ignoring") the Github repository to avoid receiving lots of Email notifications (set notifications setting to *ignoring* on the top right of the repo).

## Which information do we need

Each user can choose from the following types of migration. Depending on the type, we need different types of information.

1. GitHub user name + Name
1. Name only


### 1. GitHub user name + Name

Issues and comments will be created as the *pplimport* user, but will have the GitHub username added to the full name in the body and as assignee. See https://github.com/UIUC-PPL/charmtest/issues/1939 as an example.
We need the **GitHub username** for this type of migration.

### 2. Name only

Issues and comments will be created as the *pplimport* user, but will have the real name (from Redmine) as text in the body of the issue/comment. See https://github.com/UIUC-PPL/charmtest/issues/1940 as an example. We do not need additional information from the user.

Note that the migration is a one-time event and it is difficult to later change user names etc. in GitHub.
For users that do not choose a migration type, we will migrate with option (2) above.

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

