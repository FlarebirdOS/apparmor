pkgname=apparmor
pkgver=4.1.2
pkgrel=1
pkgdesc="Mandatory Access Control (MAC) using Linux Security Module (LSM)"
arch=('x86_64')
url="https://gitlab.com/apparmor/apparmor"
license=(
    'GPL-2.0-only'
    'LGPL-2.0-only'
    'LGPL-2.1-only'
)
depends=(
    'audit'
    'bash'
    'gcc-libs'
    'glibc'
    'linux-pam'
    'python'
    'python-legacy-cgi'
)
makedepends=(
    'apache'
    'autoconf-archive'
    'git'
    'libxcrypt'
    'python-setuptools'
    'ruby'
    'swig'
)
backup=(
    etc/apparmor/easyprof.conf
    etc/apparmor/logprof.conf
    etc/apparmor/notify.conf
    etc/apparmor/parser.conf
    etc/apparmor/severity.db
)
source=(git+https://gitlab.com/apparmor/apparmor.git#tag=v${pkgver})
sha256sums=(8e847f80f57e0ef8c90743e920907a5da8d26d86c796692cd540eb57a81c100a)

prepare() {
    cd ${pkgname}/libraries/libapparmor

    autoreconf -fiv
}

build() {
    cd ${pkgname}

    local configure_args=(
        --with-perl
        --with-python
        --with-ruby
        ${configure_options}
    )

    # export required perl executable locations
    export MAKEFLAGS+=" POD2MAN=/usr/bin/pod2man"
    export MAKEFLAGS+=" POD2HTML=/usr/bin/pod2html"
    export MAKEFLAGS+=" PODCHECKER=/usr/bin/podchecker"
    export MAKEFLAGS+=" PROVE=/usr/bin/prove"

    (
        cd libraries/libapparmor

        ./configure "${configure_args[@]}"

        make
    )

    make -C binutils
    make -C parser
    make -C profiles
    make -C utils
    make -C changehat/pam_apparmor
    make -C changehat/mod_apparmor
    make -C utils/vim
}

package() {
    cd ${pkgname}

    make -C libraries/libapparmor DESTDIR=${pkgdir} install
    make -C changehat/pam_apparmor DESTDIR=${pkgdir}/usr install
    make -C changehat/mod_apparmor DESTDIR=${pkgdir} install
    make -C binutils DESTDIR=${pkgdir} SBINDIR=${pkgdir}/usr/sbin USR_SBINDIR=${pkgdir}/usr/bin install
    make -C parser -j1 DESTDIR=${pkgdir} SBINDIR=${pkgdir}/usr/sbin USR_SBINDIR=${pkgdir}/usr/bin APPARMOR_BIN_PREFIX=${pkgdir}/usr/lib/apparmor install install-systemd
    make -C profiles DESTDIR=${pkgdir} install
    make -C utils DESTDIR=${pkgdir} SBINDIR=${pkgdir}/usr/sbin USR_SBINDIR=${pkgdir}/usr/bin BINDIR=${pkgdir}/usr/bin VIM_INSTALL_PATH=${pkgdir}/usr/share/vim/vimfiles/syntax install

    # set file mode to allow the perl library to be stripped:
    # https://gitlab.com/apparmor/apparmor/issues/34
    find ${pkgdir}/usr/lib64/perl5/ -type f -iname "*.so" -exec chmod 755 {} \;

    # remove empty core_perl directory:
    # https://gitlab.com/apparmor/apparmor/issues/40
    rm -rv ${pkgdir}/usr/lib64/perl5/*/core_perl
    # move ruby bindings to vendor_ruby:
    # https://gitlab.com/apparmor/apparmor/issues/35
    mv -v ${pkgdir}/usr/lib64/ruby/{site,vendor}_ruby
    # adding files below /etc/apparmor.d to backup array
    cd ${pkgdir}
    # trick extract_function_variable() in makepkg into not detecting the
    # backup array modification and adding remaining configuration files
    [[ /usr/bin/true ]] && backup=( ${backup[@]} $(find etc/${pkgname}.d/ -type f | LC_ALL=C sort) )

}
