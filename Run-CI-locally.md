[industrial_ci has a guide on how to configure your local environment to do this.  Come back after you have followed those instructions](https://github.com/ros-industrial/industrial_ci/blob/master/doc/index.rst#run-industrial-ci-on-local-host).

Then to run locally (this assumes you built with ros2) you need to figure out what the environment variables were set to in the CI run you want to recreate.

Use [this job](https://github.com/ros-planning/moveit2/runs/2202814511?check_suite_focus=true) as an example.  If you expand the top of the industrial_ci step you'll see this:

```
Run tylerjw/industrial_ci@clang-tidy-modified-filter
  with:
  env:
    DOCKER_IMAGE: moveit/moveit2:foxy-ci
    UPSTREAM_WORKSPACE: moveit2.repos
    AFTER_SETUP_UPSTREAM_WORKSPACE: vcs pull $BASEDIR/upstream_ws/src
    BEFORE_TARGET_TEST_EMBED: 
    AFTER_RUN_TARGET_TEST: ./.ci.prepare_codecov
    TARGET_CMAKE_ARGS: -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_CXX_FLAGS="--coverage" --no-warn-unused-cli
  
    CCACHE_DIR: /home/runner/work/moveit2/moveit2/.ccache
    BASEDIR: /home/runner/work/moveit2/moveit2/.work
    CACHE_PREFIX: foxy-ci-ccov
    CLANG_TIDY_BASE_REF: refs/heads/main
    IMAGE: foxy-ci
    CCOV: true
Running test 'source_tests'
```

To re-create this job locally you need a checkout of moveit2 at the commit you want to test.  For the sake of this example we'll say it is at `~/code/ws_moveit2/src/moveit2`.  Below is the command you want to run this locally.  Note that I'm using the `ros2 run` system because I have industrial_ci built with colcon.  If you build with catkin you can still do this (as the actual testing is done in a container and doesn't care what version of ros you built industrial_ci with) using `rosrun` like it shows in the industrial CI instructions.

```bash
ros2 run industrial_ci rerun_ci ~/code/ws_moveit2/src/moveit2 \
  DOCKER_IMAGE='moveit/moveit2:foxy-ci' \
  UPSTREAM_WORKSPACE='moveit2.repos' \
  AFTER_RUN_TARGET_TEST='./.ci.prepare_codecov' \
  TARGET_CMAKE_ARGS='-DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_CXX_FLAGS="--coverage" --no-warn-unused-cli' \
  CCACHE_DIR='.ccache'
```

Some things to note is that `AFTER_SETUP_UPSTREAM_WORKSPACE` is not needed because that is to deal with a caching detail from the caching of upstream workspaces in GitHub Actions.  Also, most of the things at the bottom are also for dealing with features of GitHub Actions.  Another thing, I didn't include `CLANG_TIDY_BASE_REF` because it doesn't mean anything unless `CLANG_TIDY` is defined.  In this case it is not and we are not doing a clang tidy build.

After this finishes (pass or fail) it will output a docker commit tag that it creates.  That will look something like this:

```
Committing container to tag: 'industrial-ci/rerun_ci/moveit2:df7d8ce97aeb'
```

You can then use that tag to open a terminal in that container and debug whatever issue you found like this:

```
docker run -it industrial-ci/rerun_ci/moveit2:df7d8ce97aeb /bin/bash
```
