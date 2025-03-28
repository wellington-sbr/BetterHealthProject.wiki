## Change Control Policy
Short summary:

- **What**: Establishment of the structure, format and representation for this repository.
- **Why**: The objective it is to maintain the project in the long run, archiving consistent results and clarity.
- **How**: Following the code style of the project, path requirements, the conventional commits and git flow for the created branches.
- **Who**: All the components of the 
- **What's not covered**: Syntactic changes are covered, but not semantic ones. Syntactic changes refer to code conventions, formatting, style, and structure. However, they do not include changes to the functionality of the code, nor whether it is correct or not cause depends on the objective proposed.

## General guidelines
### Structure of commits
Following the conventionak commit, the basic structure of them is : `<type>[optional scope]: <description>` e.g. `feat: allow provided config object to extend other configs`.

The way the commits must be implemented the commits are:

1. Each commit should be created only for one aspect of code. Different components can not be mixed at me moment of save the changes in the commit, e.g. adding new functionality and code reformatting.

2. Opt for small changes instead of big ones. This is especially important for those just starting to contribute to a project, because it can be really overwhelming to reviewers and yourself to manage it.

3. It's better to make the mistake of making several small changes instead of one large one.
In Git, it's very easy to combine ("squash") several commits into one if necessary (it takes seconds). For large changes, splitting is much more difficult and time-consuming, especially if the changes are unrelated.

4. When adding a new feature, a decision may arise between refactoring the code first or implementing the feature directly. Since these are separate tasks, the recommended approach is to refactor first for better clarity and maintainability, then add the feature in a separate commit. If refactoring isn’t essential beforehand, the feature can be introduced first, followed by improvements to the overall code structure.

### Description of commits
5. To make it simple, the descriptions of the commits should be consistent and specific. That's why mix changes, it's not a good praxis. Also, the description should blend well with overall project change history.

6. The style of the commits will be abstract from the conventional commits messages. To see others messages to see how are done, you can run a `git log`.

7. The more specific the message, the better. Explain what bug is fixed and what features are added, try to write it in one line.

8. Sometimes, in the commits it's necessary to make a division like "server" or "client", a module name, a directory name, or a file name, that must be implemented like, e.g.: `feat(lang): add Polish language`, to see some examples follow the p.6, if not ask some maintainer contributor.

## Change process

1. Before making changes, carefully assess their relevance and potential project benefit by consulting the project's specific guidelines. Consider opening a discussion ticket for significant modifications.

2. Be aware that a formal review process will thoroughly check compliance with the project's established guidelines.

3. Expect an iterative review process where multiple updates might be requested. The guidelines aim to streamline contributions by minimizing unnecessary revisions.

4. Emphasize starting with small, incremental changes and avoiding major refactorizations until familiar with the project. A recommended entry point is submitting a patch for a simple typo as a practical introduction to the contribution process.

## References
- [How Conventional commits works](https://www.conventionalcommits.org/en/v1.0.0/) 
- [How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/)

