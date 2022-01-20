This project uses [ZenHub](https://zenhub.com) to enhance GitHub's built-in issue tracker for project management. It can be used either from the ZenHub site or [through a browser extension](https://www.zenhub.com/extension). To use it, you'll need to approve linking your ZenHub and GitHub accounts when you log in.

The primary views we use are our [Kanban board](https://github.com/chromeos/chromeos.dev#workspaces/chromeosdev-5f2c4cc84ab63b0012b8b4e6/board?repos=285606974) and [release reports](https://github.com/chromeos/chromeos.dev#workspaces/chromeosdev-5f2c4cc84ab63b0012b8b4e6/reports/release).

## Issue Flow

1. New issues (bugs, feature requests, etc…) get added to bottom of the _New Issues_ column.
2. When the team has had an opportunity to evaluate it, relevant tags will be added, an size will optionally be added based on the perceived difficulty and risk of completing, and will be placed in either tie _Icebox_ column for ideas that we want to work on but are out of scope for the time being, or the _Backlog_ column for work the team is ready to take on. The _Backlog_ column is ordered with the highest priority items at the top.
  | Size | T-Shirt Size | Meaning |
  |:----:|:------------:|:--------|
  | 1 | XXS | Almost no difficulty or risk |
  | 2 | XS | A very small amount of difficulty or risk |
  | 3 | S | A little difficulty or risk |
  | 5 | M | Some difficulty or some risk |
  | 8 | L | Some difficulty and some risk |
  | 13 | XL | Difficulty or risky |
  | 21 | XXL | Very difficult or risky |
3. When the team has chosen an issue to start work on, it gets moved to the _Todo_ column
4. When an issue is in progress, it gets moved to the _In Progress_ column
5. When an issue has some work done for it and feedback is requested but it's not ready for final review, it gets moved to the _Draft_ column
6. When an issue is ready for, and in, final review, it gets moved to the _In Review_ column. Issues that will be resolved with code into the codebase should use ZenHub to connect their Pull Request to the issue, and not move the issue by hand
7. When an issue is resolved, either through a Pull Request or by other means, it will be moved to the _Closed_ column