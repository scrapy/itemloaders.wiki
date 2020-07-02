New versions are published automatically to PyPi

* `master` branch must succeed in Travis CI
* Update `setup.py` with the new version `x.y.z`
* Commit the change `git commit -am "Release x.y.z"`
* Tag the commit `git tag vx.y.z`
* Push `git push origin master vx.y.z`