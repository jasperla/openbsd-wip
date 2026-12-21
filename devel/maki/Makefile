# ring-v0.17 does not support this arch
NOT_FOR_ARCHS =	sparc64

COMMENT =	efficient AI coding agent extendable by Lua plugins

GH_ACCOUNT =	tontinton
GH_PROJECT =	maki
GH_TAGNAME =	v0.8.0

# Rust crates downloaded via git
CROSSTERM =	94ed7154e35d24a2f643c61760e1eb05b8ca9e63
SYNTECT =	01df275f6f25da670e5ba5b7128cb89d03795119
DIST_TUPLE +=	github crossterm-rs crossterm ${CROSSTERM} ../crossterm
DIST_TUPLE +=	github tontinton syntect ${SYNTECT} ../syntect

CATEGORIES =	devel

# https://github.com/tontinton/maki/
HOMEPAGE = 	https://maki.sh/

MAINTAINER =	Laurent Cheylus <foxy@free.fr>

# MIT
PERMIT_PACKAGE=	Yes

WANTLIB =	${MODCARGO_WANTLIB} ${COMPILER_LIBCXX} m

MODULES =	devel/cargo

CONFIGURE_STYLE =	cargo

RUN_DEPENDS =		shells/bash

# Don't use system lib for zstd
# Otherwise issue with tree-sitter system lib (no support for WASM needed by maki)
MODCARGO_CRATES_KEEP +=	zstd-sys

SEPARATE_BUILD=	Yes

# Disable self update/rollback
MAKE_ENV +=	MAKI_DISABLE_UPDATE=1

# Remove workaround for build with 'no-execute-only'
post-extract:
	rm ${WRKSRC}/build.rs

# Build with profile for Fat LTO: made the UI hot paths about 8% faster and the
# binary 8% smaller
do-build:
	${MODCARGO_CARGO_RUN} build --manifest-path ${MODCARGO_CARGOTOML} \
	--profile release-lto

do-install:
	${INSTALL_PROGRAM} ${MODCARGO_TARGET_DIR}/release-lto/maki ${PREFIX}/bin/

.include "crates.inc"

.include <bsd.port.mk>
