To roll between different release versions we recommend the following:
 * Removing the build configuration caches that was left by ```stimela pull``` and ```stimela build``` steps. This can be accomplished by removing the ```${HOME}/.stimela``` configuration directory.
 * Removing the ```${HOME}/.udocker``` intermediary products and image cache
 * Removing the ```${HOME}/.singularity``` intermediary products cache

You can now follow [[Installation]] for checking out your development branch or release version.