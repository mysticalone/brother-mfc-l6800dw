# Maintainer: Mysticalone <joe@example.com>
_brotheru='MFC-L6800DW'
_brotherl="${_brotheru,,}"     # mfc-l6800dw
_brotherlnd="${_brotherl//-/}" # mfcl6800dw
_brotherund="${_brotheru//-/}" # MFCL6800DW

pkgname="brother-${_brotherl}"
pkgver=3.5.1
pkgrel=1
pkgdesc="LPR and CUPS driver for the Brother ${_brotheru} printer"
arch=("i686" "x86_64")
url="https://support.brother.com/g/b/producttop.aspx?c=us&lang=en&prod=mfcl6800dw_us"
license=('LicenseRef-brother')
depends=('cups' 'ghostscript' 'psutils' 'a2ps' 'sed' 'grep' 'avahi')
depends_x86_64=('lib32-glibc')
optdepends=('brscan4: scanner support')

source=(
  "https://download.brother.com/welcome/dlf102650/mfcl6800dwcupswrapper-${pkgver}-${pkgrel}.i386.deb"
  "https://download.brother.com/welcome/dlf102650/mfcl6800dwlpr-${pkgver}-${pkgrel}.i386.deb"
  "lpdwrapper.path-fix.patch"
  "lpdfilter.path-fix.patch"
)
sha256sums=('f13a3c051f6e653a447e637350f8d11ed200fa99e40c7b3b4e6a9c9d2eaffe25'
            '5eb9cd68923189dbd9ea855d0a9a9d16754aaef1148f25f5c7f0c0e04bdb729b'
            '84f1edbfd09daf8175df117815d587bdc13f81ac84eb821cde5486c88ecba7ea'
            '17e96a2be4f6e63a2ecabe8cd62ff5a1570fb949a364b0aa516a85b5b3d1559d')

prepare() {
  # Create extraction dir
  mkdir -p "${srcdir}/temp"
  
  # Extract data.tar.gz from each .deb into separate folders
  bsdtar -xf "${_brotherlnd}lpr-${pkgver}-${pkgrel}.i386.deb" -O data.tar.gz | bsdtar -xf - -C "${srcdir}/temp"
  bsdtar -xf "${_brotherlnd}cupswrapper-${pkgver}-${pkgrel}.i386.deb" -O data.tar.gz | bsdtar -xf - -C "${srcdir}/temp"
  
  # Patch the ldwrapper file
  patch -p0 -i "lpdwrapper.path-fix.patch"
  
  # Patch the lpdfilter file
  patch -p0 -i "lpdfilter.path-fix.patch"
  
}

package() {
  # Create destination directory
  install -d "${pkgdir}/usr/share/brother/${_brotherund}"
  
  # Move debian files to appropriate Arch directories
  mv "${srcdir}/temp/opt/brother/Printers/${_brotherund}/"* "${pkgdir}/usr/share/brother/${_brotherund}/"
  
  # Create spool directory
  install -d "${pkgdir}/var/spool/lpd/${_brotherund}"

  # Set lpdwrapper as executable
  chmod +x "${pkgdir}/usr/share/brother/${_brotherund}/cupswrapper/lpdwrapper"

  # Create CUPS directories and symlinks
  install -d "${pkgdir}/usr/lib/cups/filter"
  install -d "${pkgdir}/usr/share/cups/model"

  ln -sf "/usr/share/brother/${_brotherund}/cupswrapper/brother-MFCL6800DW-cups-en.ppd" \
         "${pkgdir}/usr/share/cups/model/brother-${_brotherund}.ppd"

  ln -sf "/usr/share/brother/${_brotherund}/cupswrapper/lpdwrapper" \
         "${pkgdir}/usr/lib/cups/filter/brother_lpdwrapper_${_brotherund}"
}
