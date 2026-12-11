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
)
sha512sums=(
	'SKIP'
	'e67431fc1e6ee2d80ce7bc713e3e70144ddc44b6003a67506517480b5c202107e85882868653810b7eefd72bbb9457dcbfc58240eea0a9698dbad8bfa798e68b'
	'8009745d39760aacef442038ef9dcd548468838e70d43b4916e1bde94897cf1ef34a67386c89137a66936d888d592b4e66cbaa35c263d6e6e45f9918c333f991'
)

prepare() {
	cd "${srcdir}/${_pkgname}"

	patch -p1 -i ../0001-smart-erase.patch
	patch -p1 -i ../0002-scrolling-capture.patch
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
