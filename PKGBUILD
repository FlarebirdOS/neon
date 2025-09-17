pkgname=neon
pkgver=0.35.0
pkgrel=1
pkgdesc="HTTP/1.1 and WebDAV client library"
arch=('x86_64')
url="https://notroj.github.io/neon/"
license=('LGPL-2.0-or-later')
depends=(
    'ca-certificates'
    'expat'
    'glibc'
    'krb5'
    'openssl'
    'zlib'
)
makedepends=(
    'docbook-xsl'
    'xmlto'
)
source=(https://notroj.github.io/neon/${pkgname}-${pkgver}.tar.gz)
sha256sums=(1467afb73f35e3f5d0e9fd70628c14cba266a65e2a1fb6e3f945ee3385c8595b)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --enable-shared
        --disable-static
        --with-ssl=openssl
        --with-ca-bundle=/etc/pki/tls/certs/ca-bundle.crt
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
    make docs compile-gmo
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
