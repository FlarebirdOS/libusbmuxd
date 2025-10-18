pkgname=libusbmuxd
pkgver=2.1.1
pkgrel=1
pkgdesc="Client library to multiplex connections from and to iOS devices"
arch=('x86_64')
url="https://libimobiledevice.org/"
license=(
    'GPL-2.0-or-later'
    'LGPL-2.1-or-later'
)
depends=(
    'gcc-libs'
    'glibc'
    'libimobiledevice-glue'
    'libplist'
)
makedepends=(
    'git'
)
source=(git+ssh://git@github.com/libimobiledevice/libusbmuxd.git#tag=${pkgver})
sha256sums=(a51c3c7eece80991f3372da4e8f3ac4f128dc2f8b7fd387b83643c1dd96ca9b3)

prepare() {
    cd ${pkgname}

    autoreconf -fi
}

build() {
    cd ${pkgname}

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}

    make DESTDIR=${pkgdir} install
}
