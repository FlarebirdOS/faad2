pkgname=faad2
pkgver=2.11.2
pkgrel=1
pkgdesc="Freeware Advanced Audio (AAC) Decoder"
arch=('x86_64')
url="https://github.com/knik0/faad2"
license=('GPL-2.0-or-later')
depends=('glibc')
makedepends=('cmake')
source=(https://github.com/knik0/faad2/archive/${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(3fcbd305e4abd34768c62050e18ca0986f7d9c5eca343fb98275418013065c0e)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D BUILD_SHARED_LIBS=ON
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
