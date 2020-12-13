# Packaging and creating a release

Once you have fixed various bugs, added features and inadvertently created new bugs to fix in the future, it's time to make a release.

## Getting the latest build

Both Linux and Windows use a .yml file to create a build. Both .yml files upload the build directly to github, which you can access from Actions or from the green checkmark next to the latest commit.

![Access builds](https://user-images.githubusercontent.com/44495572/102017562-62e8fd80-3d70-11eb-9844-7559dcc349e8.png)

You can also add a new branch to the .yml file to test your build.

![Add branch to build](https://user-images.githubusercontent.com/44495572/102017531-3cc35d80-3d70-11eb-8264-19ec84f61cc3.png)

## Creating a release

Navigate to the [[releases|../releases]] and go to "Draft a new release"

![Draft a new release](https://user-images.githubusercontent.com/44495572/102017369-49938180-3d6f-11eb-8320-70d0c2ee4998.png)

Fill all the necessary fields and attach the build you want to use

![Attach build](https://user-images.githubusercontent.com/44495572/102017414-85c6e200-3d6f-11eb-89a7-82dd5c053475.png)

Publish the release!

## Making it public

Releases are meant to be a easy way for people to use our program.

Release guidelines to be written.
