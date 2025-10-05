pkgname=time
pkgver=1.9
pkgrel=1
pkgdesc="Utility for monitoring a program's use of system resources"
arch=('x86_64')
url="https://www.gnu.org/software/time"
license=('GPL-3.0-only')
depends=('glibc')
source=(https://fossies.org/linux/privat/${pkgname}-${pkgver}.tar.gz)
sha256sums=(fbacf0c81e62429df3e33bda4cee38756604f18e01d977338e23306a3e3b521e)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --infodir=/usr/share/info
        ${configure_options}
    )

    # FTBFS with gcc15
    # https://savannah.gnu.org/bugs/index.php?66450
    CFLAGS+=' -std=gnu17'

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make exec_prefix=${pkgdir}/usr infodir=${pkgdir}/usr/share/info install
}
