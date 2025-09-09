pkgname=xorg-xwud
pkgver=1.0.7
pkgrel=1
pkgdesc="X Window System image undumping utility"
arch=('x86_64')
url="https://xorg.freedesktop.org/"
license=('MIT')
groups=('xorg-apps' 'xorg')
depends=(
    'glibc'
    'libx11'
)
makedepends=('xorg-util-macros')
source=(https://www.x.org/pub/individual/app/${pkgname#*-}-${pkgver}.tar.xz)
sha256sums=(e55cbedab36d7a5f671abf8e594888afc48caa116d51d429ea53ea317ec0c61e)

build() {
    cd ${pkgname#*-}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname#*-}-${pkgver}

    make DESTDIR=${pkgdir} install
}
