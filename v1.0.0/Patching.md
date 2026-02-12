# I. Patching

When updating to a newer version of **Charadex: RP**, it is assumed that you created your project by forking. This allows Github's version control to determine what's a change, what's a conflict, and what isn't.

## Updating Versions

1. Check the release notes for all versions between your current version and the most recent update, just in case there are any pitfalls.
1. Create a pull request from the version of **Charadex: RP** you want to apply into your project.

> [!DANGER]
> Do not create a pull request from your project into **Charadex: RP**. It won't be approved, but also you probably don't want all your customization given to everyone else!

3. Check conflicts and merge in the update!
1. If there's a major version update that requires spreadsheet changes, those will be noted in the release notes.

## Installing Features

You can add features that others develop to your branch.

1. Check out the feature's `README.md` information before installing.
1. Create a pull request from that feature's branch into your own project.
1. Check for conflicts and merge in the feature!
1. Perform any customization required by that feature.

## II. Contributing

You can create features that others can use, if you like!

1. Create a new fork from the **Charadex: RP** project. This will be your 'development' fork.
1. It is recommended that you keep `main` in-step with the vanilla **Charadex: RP** project and leave it unchanged.

Before starting work...

1. Create (or adopt) the issue for your development as either a bug fix or a feature request.
1. Create a branch for the issue. Name it with a descriptive name for your feature or bug fix.
  - Did you know you can branch off a branch? This will probably be useful for your development.
1. Comment on the issue with a link to your branch.

Bug fixes will be merged into **Charadex: RP**'s `main` branch, and the development branch can be deleted afterwards.

Features will be added to a directory of features and will be useable by others... up until the point that you decide you'd like to delete them. Please document the feature's info in your branch's `README.md` file.