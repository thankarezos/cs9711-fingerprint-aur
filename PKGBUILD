# Maintainer: thankarezos
# Testing build of the cs9711-testing-drain-rearm branch (copy of suppressio fix/cs9711-verify: cancellation fix, thermal limit off, stale image drain, scan re-arm and finger lift delay).
pkgname=libfprint-chipsailing-cs9711-testing-git
_branch=cs9711-testing-drain-rearm
pkgver=r2098.e79b095
pkgrel=1
pkgdesc='Chipsailing CS9711 fingerprint driver based on libfprint (testing-drain-rearm branch)'
arch=('x86_64')
url='https://github.com/thankarezos/libfprint-CS9711'
license=('LGPL-2.1-or-later')
depends=('glibc' 'libgcc' 'libstdc++' 'glib2' 'libgusb' 'opencv')
makedepends=('git' 'meson' 'ninja' 'pkgconf' 'doctest' 'gobject-introspection')
optdepends=('fprintd: fingerprint enrollment and verification')
provides=('libfprint' 'libfprint-2.so' 'libfprint-chipsailing-cs9711-git')
conflicts=('libfprint' 'cs9711-fingerprint-git' 'libfprint-chipsailing-cs9711-git')
source=("libfprint-CS9711::git+https://github.com/thankarezos/libfprint-CS9711.git#branch=${_branch}")
sha256sums=('SKIP')

pkgver() {
    cd "$srcdir/libfprint-CS9711"
    printf 'r%s.%s' "$(git rev-list --count HEAD)" "$(git rev-parse --short HEAD)"
}

# No prepare(): this branch's sigfm/meson.build already accepts opencv4 or opencv5.

build() {
    arch-meson "$srcdir/libfprint-CS9711" "$srcdir/build" \
        -Ddrivers=cs9711 \
        -Dudev_rules=disabled -Dudev_hwdb=disabled \
        -Ddoc=false -Dinstalled-tests=false -Dgtk-examples=false
    meson compile -C "$srcdir/build"
}

check() {
    "$srcdir/build/libfprint/sigfm/sigfm-tests"
    meson test -C "$srcdir/build" --no-rebuild --print-errorlogs \
        fpi-device fpi-ssm fpi-assembling cs9711
}

package() {
    DESTDIR="$pkgdir" meson install -C "$srcdir/build" --no-rebuild
}
