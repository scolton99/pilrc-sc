# Maintainer:  Spencer Colton <me@scolton.tech>

pkgname='pilrc-sc'
pkgver='3.2'
pkgrel='2'
pkgdesc='PilRC (Pilot Resource Compiler)'
arch=('x86_64')
license=('GPL-2.0-only' 'LGPL-2.1-only' 'GPL-3.0-only' 'LGPL-3.0-only')
depends=('lib32-gtk')
options=('!libtool' 'staticlibs' '!buildflags' 'debug' '!strip')
source=("pilrc-$pkgver.tar.gz::https://master.dl.sourceforge.net/project/pilrc/pilrc/3.2/pilrc-3.2.tar.gz?viasf=1"
  '0000-fix-srcdir.patch' 'fonts.patch')
sha512sums=('6f86c703ef5c40587f86882d8b60836eb8675ee100197e0ffd16f0493887754db899e80f84dda924b2ec775d77236896d2cf4ce0c0e58d665510fad6552f645b'
            '46fec33c4479bbd3a87fdc46932e3085794e6dd9bae24ab61cb0bf17da4830815265c5465776eb9d67140f3729b52f606e54f0054ebe3755e6ed8e6032c3a888'
            '8333b8136a84c4fac025353e6fe2aa31a123b374c0c6a55429c562631cc7b304128ebdc37b0e5499a50a9b344fc49e9ab8cb9ec394b5b3d1ddacf8582bd75696')

prepare() {
  patch -p0 -i 0000-fix-srcdir.patch

  cd "pilrc-$pkgver"
  patch -Np1 -i ../fonts.patch
}

build() {
  mkdir -p "$srcdir/build"
  cd "$srcdir/build"

  options=(
    "--prefix=/usr"
    '--enable-pilrcui'
  )

  CFLAGS="-std=gnu89 -m32"

  CFLAGS="$CFLAGS" \
    ../pilrc-"$pkgver"/unix/configure \
    "${options[@]}"

  CFLAGS="$CFLAGS" \
    make -j1
}

package() {
  cd "$srcdir/build"
  make DESTDIR="$pkgdir" MAKEINFO=true -j1 install
}
