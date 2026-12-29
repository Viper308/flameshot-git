# Maintainer: 4G3NT <zoolduel@gmail.com>
# Contributor: odolol <https://github.com/odolol>
# shellcheck disable=SC2034,SC2154,SC2164

pkgname=flameshot-git
_pkgname=flameshot
pkgver=r2026.26f9fc30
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
sha512sums=(
	'SKIP'
	'984d6bb3f2a48d9cf017e76037cd8039da1e0ac8cc3e58d39a2eb80861c4a66148802697cf1514dbdd1770554bd56b081565fdfe5b64b44e546d1cc3545a8980'
	'8009745d39760aacef442038ef9dcd548468838e70d43b4916e1bde94897cf1ef34a67386c89137a66936d888d592b4e66cbaa35c263d6e6e45f9918c333f991'
	'9775b15074d71bc65e2e8be00fba8152728f99a891d65ee4ce9df89cad0738277032bef47fd47ca7b0b3eea0c3daeb21be23474bb1c78c8382aa05fd3e37ce8f'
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

	cmake -B build -S .               \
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
	rm -rf "${pkgdir}/usr/include/QtColorWidgets/"         \
		"${pkgdir}/usr/include/kdsingleapplication-qt6/"   \
		"${pkgdir}/usr/lib/cmake/KDSingleApplication-qt6/" \
		"${pkgdir}/usr/lib/cmake/QtColorWidgets/"          \
		"${pkgdir}/usr/lib/libQtColorWidgets.a"            \
		"${pkgdir}/usr/lib/libkdsingleapplication-qt6.a"   \
		"${pkgdir}/usr/lib/pkgconfig/QtColorWidgets.pc"
	rmdir "${pkgdir}/usr/include/" "${pkgdir}/usr/lib/"{cmake,pkgconfig}
}
