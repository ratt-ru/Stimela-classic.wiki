To roll between different versions we recommend the following.
 * Removing the build configuration caches that was left by ```stimela pull``` and ```stimela build``` steps. This can be accomplished by removing the ```${HOME}/.stimela``` configuration directory.
 * Removing the ```${HOME}/.udocker``` intermediary products and image cache
 * Removing the ```${HOME}/.singularity``` intermediary products cache
