The `cavestory` snap package has been replaced by the `nxengine-evo` package.

To install the new package, run:

```bash
sudo snap install nxengine-evo
```

To migrate your settings and saved games, you can run the following:

```bash
cp -r ~/snap/cavestory/current/.local/share/nxengine/ \
   ~/snap/nxengine-evo/current/.local/share/nxengine
```

To remove the old package, run:

```bash
sudo snap remove cavestory
```
