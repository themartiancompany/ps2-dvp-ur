# SPDX-License-Identifier: AGPL-3.0

#    -----------------------------------------------------
#    Copyright © 2024, 2025, 2026  Pellegrino Prevete
#
#    All rights reserved
#    -----------------------------------------------------
#
#    This program is free software: you can redistribute
#    it and/or modify it under the terms of the
#    GNU Affero General Public License as published by
#    the Free Software Foundation, either version 3 of
#    the License, or (at your option) any later version.
#
#    This program is distributed in the hope that it
#    will be useful, but WITHOUT ANY WARRANTY;
#    without even the implied warranty of
#    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
#    See the GNU Affero General Public License for
#    more details.
#
#    You should have received a copy of the
#    GNU Affero General Public License
#    along with this program.
#    If not, see <https://www.gnu.org/licenses/>.

# Maintainers:
#   Truocolo
#     <truocolo@aol.com>
#     <truocolo@0x6E5163fC4BFc1511Dbe06bB605cc14a3e462332b>
#   Pellegrino Prevete (dvorak)
#     <pellegrinoprevete@gmail.com>
#     <dvorak@0x87003Bd6C074C713783df04f36517451fF34CBEf>

# shellcheck disable=SC2034
# _target="arm-none-eabi"
if [[ ! -v "_git_service" ]]; then
  _git_service="github"
fi
if [[ ! -v "_ns" ]]; then
  _ns="themartiancompany"
  _ns="ps2dev"
fi
_platform="ps2"
_base="toolchain"
_module=dvp
_bu="binutils"
pkgname="${_platform}-${_module}"
pkgver=1.0
_pkgver="v${pkgver}"
pkgrel=1
_pkgdesc=(
  "Tools used in the creation of"
  "homebrew software for "
  "the Sony PlayStation® 2"
  "videogame system."
)
pkgdesc="${_pkgdesc[*]}"
arch=(
  'aarch64'
  'arm'
  'armv7l'
  'armv8l'
  'i686'
  'mips'
  'pentium4'
  'powerpc'
  'x86_64'
)
license=(
  'BSD'
)
if [[ ! -v "_http" ]]; then
  _http="https://${_git_service}.com"
fi
_repo_name="${_platform}${_base}-${_module}"
url="${_http}/${_ns}/${_repo_name}"
_local="ssh://git@127.0.0.1:/home/git"
depends=(
  "${_module}-${_bu}"
)
_ps2_toolchain_optdepends=(
  "ps2-toolchain:"
    "you are probably installing this"
    "because of that package."
)
source=()
optdepends=(
  "${_ps2_toolchain_optdepends[*]}"
)


# shellcheck disable=SC2154
build() {
  echo \
    "metapackage"
}

# shellcheck disable=SC2154
package() {
  echo \
    "metapackage"
}
