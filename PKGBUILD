pkgname=(
    prrte
    prrte-docs
)
pkgbase=prrte
pkgver=3.0.12
pkgrel=1
pkgdesc="PMIx Reference RunTime Environment"
arch=('x86_64')
url="https://github.com/openpmix/prrte"
license=('BSD-3-Clause')
makedepends=(
    'glibc'
    'hwloc'
    'libevent'
    'openpmix'
    'perl'
)
# prrte does not support LTO https://github.com/openpmix/prrte/pull/1998
options=('!lto')
source=(https://github.com/openpmix/prrte/releases/download/v${pkgver}/${pkgname}-${pkgver}.tar.gz
    prte-mca-params.conf
    prrte-ssh)
sha256sums=(843813bfbcfe7a5a6a3ba8ad273b7b657100fdc396d4efede92f4d366a55432f
    67dac93c532a56ec5f16eb8430530f131c6d8c345c4a91ea60b9abea50bd5fd5
    07802099ae4e29eb6ff009ce20749770b4b92a90500a0918253fa81e290d2ec2)

prepare() {
    cd ${pkgname}-${pkgver}

    ./autogen.pl

    # append our options to the system config file
    cat ${srcdir}/prte-mca-params.conf >> src/etc/prte-mca-params.conf
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --prefix=/usr
        --sysconfdir=/etc/prrte
        ${configure_options}
    )

    # set environment variables for reproducible build
    # see https://docs.prrte.org/en/latest/release-notes.html
    export HOSTNAME=buildhost
    export USER=builduser

    ./configure "${configure_args[@]}"

    make V=1
}

package_prrte() {
    depends=(
        'glibc'
        'hwloc'
        'libevent'
        'openpmix'
    )
    backup=(
        etc/prrte/prte-default-hostfile
        etc/prrte/prte-mca-params.conf
        etc/prrte/prte.conf
    )

    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install

    # avoid a conflict with putty which also provides pterm: https://gitlab.archlinux.org/archlinux/packaging/packages/prrte/-/issues/1
    mv ${pkgdir}/usr/bin/{,prrte-}pterm
    mv ${pkgdir}/usr/share/man/man1/{,prrte-}pterm.1

    # install our dummy ssh wrapper
    install -vDm 755 ${srcdir}/prrte-ssh -t ${pkgdir}/usr/bin/

    _pick ${pkgbase}-docs ${pkgdir}/usr/share/{doc,prte/rst}
}

package_prrte-docs() {
    pkgdesc+=" - documentation"

    mv -v ${pkgname}/* ${pkgdir}
}
