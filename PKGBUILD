pkgname=libffi
pkgver=3.5.2
pkgrel=1
pkgdesc="Portable foreign function interface library"
arch=('x86_64')
url="https://sourceware.org/libffi/"
license=('MIT')
depends=('glibc')
source=(https://github.com/libffi/libffi/releases/download/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(f3a3082a23b37c293a4fcd1053147b371f2ff91fa7ea1b2a52e335676bac82dc)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        --with-gcc-arch=native
        ${configure_options}
    )

    ./configure "${configure_args[@]}"
    
    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
