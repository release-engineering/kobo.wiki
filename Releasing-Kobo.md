# Upstream release

1. Create a commit updating release notes and version in setup.py.

Example: https://github.com/release-engineering/kobo/commit/597412cd4b843ddc57a50d8ebc88a77660588b3e

2. Tag the commit as kobo-<version> and push the tag.

3. Upload the release to PyPI

Create and upload a source tarball using `setup.py sdist`. Make sure you are doing this while the release tag is checked out.

Example:

```
git checkout kobo-0.9.0
python setup.py sdist
twine upload dist/kobo-0.9.0.tar.gz
```

# Fedora/EPEL release

1. Update dist-git for Fedora, EPEL

Using fedpkg.  `ssh://pkgs.fedoraproject.org/rpms/kobo`

Work in `master` branch initially.

Use kobo-<version>.tar.gz from pypi.

Example session:

```
fedpkg new-sources kobo-0.7.0.tar.gz
rpmdev-bumpspec kobo.spec
vim kobo.spec
# set proper Version, Release, changelog
git add -p
git commit
git push -v
```

Then merge & push to each other branch relevant for release.

2. fedpkg build

For each relevant branch.

```
for b in f25 f26 f27 master; do git checkout $b && fedpkg build; done
```

3. Create bodhi updates

https://bodhi.fedoraproject.org/updates/new , one update per target Fedora/EPEL version.