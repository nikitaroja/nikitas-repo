# Nikita's Repo

Public iOS APT repository for jailbreak packages.

Compatible with package managers that support standard APT sources, including Cydia, Zebra, Sileo, and others.

## Add the repository

Add this source to your package manager:

```text
https://nikitaroja.github.io/nikitas-repo/
```

Use the full URL, including `https://` and the final `/`.

## Upload a `.deb` package

1. Copy the `.deb` file to the repository root (next to this README).
2. In a terminal opened in the repository folder, run:

   ```sh
   git add your-package.deb
   git commit -m "Add your-package"
   git push
   ```

   Replace `your-package.deb` and the commit message with your package filename/name.
3. Wait for the **Publish APT repository** workflow to finish in the repository's **Actions** tab. It generates the APT indexes and publishes the package. Then refresh the source in your package manager.

You can upload multiple `.deb` files in one commit. Each package must contain valid Debian control metadata (such as `Package`, `Version`, and `Architecture`). Check it with:

```sh
dpkg-deb -I your-package.deb
```

Use a new package version when publishing an update. GitHub blocks individual files larger than 100 MiB; Git LFS files are not directly served as installable APT packages, so larger packages need another host.

## How publishing works

GitHub Actions scans `.deb` files in the repository root, generates the `Packages`, `Packages.gz`, and `Packages.bz2` indexes, then publishes them with the packages to GitHub Pages. Do not edit the generated indexes manually.
