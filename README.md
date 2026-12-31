# .github

Shared GitHub defaults for the [Dundee Data Meetup](https://ddm.scot) organisation.

This is a special repository that GitHub recognises by name. It lets us maintain community health files, such as security policies, contributing guidelines and issue templates, in one place rather than copying them into every repository.

## How GitHub applies it

- If a repository in the organisation doesn't have its own version of a supported file, GitHub uses the default from here.
- If a repository has its own version, that takes precedence. Any valid issue templates or issue template configuration in a repository's own `.github/ISSUE_TEMPLATE` folder replace all of the default ones.
- Defaults don't appear in the other repositories' file browsers, Git history or clones.
- This repository must stay public for the defaults to work.
- Licences aren't inherited. Each repository needs its own `LICENSE` file.

## Documentation

- [Creating a default community health file](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file), including the supported file types
- [About .github directories and repositories](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-dot-github-directories-and-repositories)
- [Customising your organisation's profile](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/customizing-your-organizations-profile)
