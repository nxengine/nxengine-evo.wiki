The `cavestory` snap package has been replaced by the `nxengine-evo` package.

To install the new package, run:

```bash
sudo snap install nxengine-evo
```

To migrate your settings and saved games, you need to run `nxengine-evo` at least once. 

Then you can run the following:

```bash
# Warning: this will override existing settings (if any) in `nxengine-evo`
rm -r ~/snap/nxengine-evo/current/.local/share/nxengine
cp -r ~/snap/cavestory/current/.local/share/nxengine \
   ~/snap/nxengine-evo/current/.local/share/nxengine
```

To remove the old package, run:

```bash
sudo snap remove cavestory
```
