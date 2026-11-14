# libfprint-chipsailing-cs9711-testing-git

**Testing branch.** This builds the `cs9711-testing-init-cancel` branch of
[thankarezos/libfprint-CS9711](https://github.com/thankarezos/libfprint-CS9711/tree/cs9711-testing-init-cancel)
for the Chipsailing CS9711 fingerprint reader on Arch Linux and EndeavourOS (x86_64).
It is not published to AUR. For the stable package, use the
[`main` branch](https://github.com/thankarezos/cs9711-fingerprint-aur) or
`libfprint-chipsailing-cs9711-git` on AUR.

On top of the `cs9711-rebase` driver, the testing branch adds:

- the simulated thermal model is disabled
- init reads are no longer cancelled; cancellation is reported after init completes
- cleanup fixes for cancelled scans

## Installation

Install the build tools:

```sh
sudo pacman -S --needed base-devel git
```

Build and install the package from the `testing` branch:

```sh
git clone -b testing https://github.com/thankarezos/cs9711-fingerprint-aur.git cs9711-fingerprint-aur-testing
cd cs9711-fingerprint-aur-testing
makepkg -si
sudo pacman -S fprintd
```

This package conflicts with stock `libfprint`, `libfprint-chipsailing-cs9711-git`
and the older `cs9711-fingerprint-git` package. Accept pacman's prompt to remove
the conflicting package during installation. You do not need to remove `fprintd`
first.

Only the CS9711 driver is included. Other fingerprint readers that depend on
stock libfprint will not be supported by this package.

## Verify your fingerprint

```sh
fprintd-verify
```

If you have not enrolled a finger yet, run `fprintd-enroll` first.

## Updates

This package is not on AUR, so `yay -Syu` will not update it. From your
checkout:

```sh
git pull --ff-only
makepkg -Csi
```

The build fetches the latest commits from `cs9711-testing-init-cancel`.

## Return to the stable package

```sh
yay -S libfprint-chipsailing-cs9711-git
```

or build the `main` branch of this repository with `makepkg -si`. Accept removal
of `libfprint-chipsailing-cs9711-testing-git` when prompted.

## Return to stock libfprint

```sh
sudo pacman -S libfprint
```

Stock libfprint may not support the CS9711 sensor.
