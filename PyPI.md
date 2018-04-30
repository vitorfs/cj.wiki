# Releasing a New Version

First, update the version on `setup.py`.

Generate the distribution files:

```
python setup.py sdist
```

Pre-sign the distribution files using `gpg`:

```
gpg --detach-sign -a dist/cj-x.x.x.tar.gz
```

Upload the new distribution using `twine`:

```
twine upload dist/cj-x.x.x.tar.gz dist/cj-x.x.x.tar.gz.asc
```

## Resources

* [Twine](https://twine.readthedocs.io/en/latest/)
* [GnuPG](https://www.gnupg.org/index.html)
* [Python Packaging User Guide](https://packaging.python.org/tutorials/distributing-packages/)