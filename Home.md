# Useful Links:
- Repository KanBan Board: https://github.com/orgs/ISIS3510-Team12/projects/4/views/12

# Team Agreements

These agreements may help the team stay organized, review work clearly, and merge changes smoothly.

These are only suggestions, so the team is welcome to change them or add new ideas if another way feels better.

## Communication

As teammates, we already know what each person will be working on.

- Share progress on your assigned task.
- If you feel blocked or need help, feel free to share it.
- Do not be scared to ask questions; no one knows everything.
- Let the team know when changing shared files or workflows.

## Weekly Meetups

- Two team meetups during the week can be useful to check progress.
- As a proposal, Wednesday and Friday after 6 PM could be good times.

## AI Responsibility

- AI can be helpful for learning, understanding concepts, and clearing up doubts.
- We should make sure we understand the code we submit.
- If something is unclear, we can always ask each other and learn together.

## Flow of Work

1. Create the issue or task.
2. Create a branch from `develop`.
3. Work on the change and push progress.
4. Open a pull request to `develop`.
5. Get approval in the pull request.
6. Merge into `develop`.
7. Merge from `develop` into `main` when the team agrees it is ready. The pull request to `main` represents the stable release for the sprint.

## Branch Naming

Use short branch prefixes followed by a clear description:

```text
prefix/short-description
```

Keep branch names lowercase and use hyphens between words.

- `feat/...` for new features.
- `fix/...` for bug fixes or corrections.
- `docs/...` for documentation changes.
- `chore/...` for maintenance, tooling, or dependency updates.
- `refactor/...` for code cleanup that does not change behavior.
- `test/...` for adding or updating tests.

```text
feat/add-login
fix/build-error
docs/update-readme
chore/update-gradle
refactor/navigation
test/add-workflow-tests
```

## Branch Protection

- The `main` and `develop` branch will be protected.
- Changes should be merged into `develop` first, after approval in the pull request.
- After changes are approved and ready, a Pull Request (PR) should be opened from develop into main to create the stable release for the sprint.

## Commit Names

Commit names are optional but recommended. Use the same short prefix style:

```text
feat: add login
fix: resolve build error
docs: update readme
chore: update gradle
refactor: simplify navigation
test: add workflow tests
```

## Issues

- Use short, clear issue titles.
- Add screenshots, logs, or steps when useful.
- Link the issue in the pull request.

## Pull Requests

- Keep pull requests focused.
- Explain what changed and how it was tested.

## Code Reviews

- Resolve comments after addressing them.

## Syncing Work

- Pull before starting.
- Push your branch often.

## Before Merging

- Make sure the app builds.
- Run relevant checks.
- Update with the base branch.
