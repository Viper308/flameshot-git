# Maintainer: 4G3NT <zoolduel@gmail.com>
# Contributor: odolol <https://github.com/odolol>
# shellcheck disable=SC2034,SC2154,SC2164

pkgname=flameshot-git
_pkgname=flameshot
pkgver=r2406.00167c5b
pkgrel=1
pkgdesc="Powerful yet simple to use screenshot software"
arch=('i686' 'x86_64' 'aarch64' 'armv7h')
url="https://github.com/flameshot-org/flameshot"
license=('GPL-3.0-or-later')
depends=('qt6-svg' 'hicolor-icon-theme' 'kguiaddons')
makedepends=('qt6-tools' 'cmake' 'git')
optdepends=(
	'gnome-shell-extension-appindicator: for system tray icon if you are using Gnome'
	'xdg-desktop-portal: for wayland support, you will need the implementation for your wayland desktop environment'
	'qt6-imageformats: for additional export image formats (e.g. tiff, webp, and more)'
)
provides=(flameshot)
conflicts=(flameshot)
source=(
	"git+https://github.com/flameshot-org/flameshot.git"
	0001-smart-erase.patch
	0002-scrolling-capture.patch
	0003-Fix-scrolling-capture.patch
)
sha256sums=(
	'SKIP'
	'eb30efc65a07d868530e87c4a79300620670ba09fe4d7f25e1ae99e283bb5c96'
	'3c366c0c626bc8cf73cef5526f0fcb463ad1c6496a71fab7d0497269ebcbeba8'
	'cf58603ae178ed9f75adeca9f03e5344a7e9f91ee5c093b9e3e27ecd9fcfffc8'
)

prepare() {
	cd "${srcdir}/${_pkgname}"

	patch -p1 -i ../0001-smart-erase.patch
	patch -p1 -i ../0002-scrolling-capture.patch
	patch -p1 -i ../0003-Fix-scrolling-capture.patch
}

pkgver() {
	cd "${srcdir}/${_pkgname}"

	printf "r%s.%s" "$(git rev-list --count HEAD)" "$(git rev-parse --short HEAD)"
}

build() {
	cd "${srcdir}/${_pkgname}"

	cmake -B build -S .                   \
		-DCMAKE_BUILD_TYPE=None       \
		-DCMAKE_INSTALL_PREFIX=/usr   \
		-DUSE_WAYLAND_CLIPBOARD=ON    \
		-DDISABLE_UPDATE_CHECKER=ON   \
		-DUSE_KDSINGLEAPPLICATION=OFF \
		-DENABLE_SCROLL_CAPTURE=ON    \
		-Wno-dev
	cmake --build build -j # -j is here is used to build with all cpu threads
}

package() {
	cd "${srcdir}/${_pkgname}"

	DESTDIR="${pkgdir}" cmake --install build

	# Remove vendored static builds of shared libraries (used for single application, which we disable)
	# See https://github.com/flameshot-org/flameshot/blob/v13.0.0/packaging/rpm/fedora/flameshot.spec#L64-L70
	rm -rf "${pkgdir}/usr/include/QtColorWidgets/"             \
		"${pkgdir}/usr/include/kdsingleapplication-qt6/"   \
		"${pkgdir}/usr/lib/cmake/KDSingleApplication-qt6/" \
		"${pkgdir}/usr/lib/cmake/QtColorWidgets/"          \
		"${pkgdir}/usr/lib/libQtColorWidgets.a"            \
		"${pkgdir}/usr/lib/libkdsingleapplication-qt6.a"   \
		"${pkgdir}/usr/lib/pkgconfig/QtColorWidgets.pc"
	rmdir "${pkgdir}/usr/include/" "${pkgdir}/usr/lib/"{cmake,pkgconfig}
}
