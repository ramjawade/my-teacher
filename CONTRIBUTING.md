# Contributing to My Teacher

Thank you for helping. Small, focused changes are the easiest to review.

## Where things are

```
my-teacher/
├── .claude-plugin/
│   ├── plugin.json         Name, version and description
│   └── marketplace.json    Lets people install from this repository
├── skills/
│   └── <skill-name>/
│       └── SKILL.md        What Claude does for that skill
├── CHANGELOG.md
├── LICENSE
└── README.md
```

## Make a change

1. Create a branch and edit the files.
2. Try the plugin in a real lesson: `claude --plugin-dir .`
3. Check it: `claude plugin validate . --strict`
4. Add a line to `CHANGELOG.md`. For a release, also change `version` in `plugin.json` and the version badge in `README.md`.
5. Open a pull request that says what changes for the learner.

## Writing skills

- Use plain words and short sentences.
- Ask only about what a lesson has taught.
- Never print an answer in the same message as its question.
- Mark invented numbers as examples.
