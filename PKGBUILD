pkgname=python-tomlkit
pkgver=0.14.0
pkgrel=1
pkgdesc="Style-preserving TOML library for Python"
arch=('x86_64')
url="https://github.com/sdispater/tomlkit"
license=('MIT')
depends=('python')
makedepends=(
    'python-build'
    'python-installer'
    'python-wheel'
    'python-poetry-core'
)
source=(https://github.com/python-poetry/tomlkit/releases/download/${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(cf00efca415dbd57575befb1f6634c4f42d2d87dbba376128adb42c121b87064)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build -wn
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
