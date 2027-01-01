# Maintainer: 4G3NT <zoolduel@gmail.com>
# Contributor: odolol <https://github.com/odolol>
# shellcheck disable=SC2034,SC2154,SC2164

pkgname=flameshot-git
_pkgname=flameshot
_commit=26f9fc3035328193629b3cd68f3dd899e3d10e0a
pkgver=${_commit} # Stupid nvchecker workaround
pkgrel=1
pkgdesc="Powerful yet simple to use screenshot software"
arch=('i686' 'x86_64' 'aarch64' 'armv7h')
url="https://github.com/flameshot-org/flameshot"
license=('GPL-3.0-or-later')
depends=('libgcc' 'libstdc++' 'qt6-base' 'qt6-svg' 'glibc' 'hicolor-icon-theme' 'kguiaddons')
makedepends=('qt6-tools' 'cmake' 'git')
optdepends=(
	'gnome-shell-extension-appindicator: for system tray icon if you are using Gnome'
	'grim: for wlroots wayland support'
	'xdg-desktop-portal: for wayland support, you will need the implementation for your wayland desktop environment'
	'qt6-imageformats: for additional export image formats (e.g. tiff, webp, and more)'
)
provides=(flameshot)
conflicts=(flameshot)
source=(
	"git+https://github.com/flameshot-org/${_pkgname}.git#commit=${_commit}"
	0001-smart-erase.patch
)
sha512sums=(
	'943644faf326a060c7ff939de1f2e2c95b6e4d81cd09b8640d948168c650962b375672702c2b8933d2c21105c9a93d4740d7c0c7355df4dcbbe5d16faad0f96f'
	'984d6bb3f2a48d9cf017e76037cd8039da1e0ac8cc3e58d39a2eb80861c4a66148802697cf1514dbdd1770554bd56b081565fdfe5b64b44e546d1cc3545a8980'
)

pkgver() {
	cd "${srcdir}/${_pkgname}"

	git describe --long --abbrev=7 | sed 's/\([^-]*-g\)/r\1/;s/-/./g'
}

prepare() {
	cd "${srcdir}/${_pkgname}"

	patch -p1 -i ../0001-smart-erase.patch
}

build() {
	cd "${srcdir}/${_pkgname}"

	cmake -B build -S .               \
		-DCMAKE_BUILD_TYPE=None       \
		-DCMAKE_INSTALL_PREFIX=/usr   \
		-DUSE_WAYLAND_CLIPBOARD=ON    \
		-DDISABLE_UPDATE_CHECKER=ON   \
		-DUSE_KDSINGLEAPPLICATION=OFF \
		-Wno-dev
	cmake --build build -j # -j here is used to build with all CPU threads
}

package() {
	cd "${srcdir}/${_pkgname}"

	DESTDIR="${pkgdir}" cmake --install build

	# Remove vendored static builds of shared libraries (used for single application, which we disable)
	# See https://github.com/flameshot-org/flameshot/blob/v13.0.0/packaging/rpm/fedora/flameshot.spec#L64-L70
	rm -rf "${pkgdir}/usr/include/QtColorWidgets/"         \
		"${pkgdir}/usr/include/kdsingleapplication-qt6/"   \
		"${pkgdir}/usr/lib/cmake/KDSingleApplication-qt6/" \
		"${pkgdir}/usr/lib/cmake/QtColorWidgets/"          \
		"${pkgdir}/usr/lib/libQtColorWidgets.a"            \
		"${pkgdir}/usr/lib/libkdsingleapplication-qt6.a"   \
		"${pkgdir}/usr/lib/pkgconfig/QtColorWidgets.pc"
	rmdir "${pkgdir}/usr/include/" "${pkgdir}/usr/lib/"{cmake,pkgconfig,}
}
