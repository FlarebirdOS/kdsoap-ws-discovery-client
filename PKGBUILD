pkgname=kdsoap-ws-discovery-client
pkgver=0.4.0
pkgrel=1
pkgdesc="WS-Discovery client library based on KDSoap"
arch=('x86_64')
url="https://caspermeijn.gitlab.io/kdsoap-ws-discovery-client"
license=(
    'CC0-1.0'
    'GPL-3.0-or-later'
)
depends=(
    'gcc-libs'
    'glibc'
    'kdsoap'
    'qt6-qtbase'
)
makedepends=(
    'cmake'
    'doxygen'
    'extra-cmake-modules'
    'qt6-qtdoc'
    'qt6-qttools'
)
source=(https://download.kde.org/stable/kdsoap-ws-discovery-client/${pkgname}-${pkgver}.tar.xz)
sha256sums=(2cd247c013e75f410659bac372aff93d22d71c5a54c059e137b9444af8b3427a)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D CMAKE_SKIP_INSTALL_RPATH=ON
        -D BUILD_QCH=ON
        -D QT_MAJOR_VERSION=6
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
