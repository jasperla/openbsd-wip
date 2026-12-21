COMMENT =	a collection of curses-based console games

DIST_TUPLE +=	github abakh nbsdgames v6.0.3 .

CATEGORIES =	games

MAINTAINER =	izzy Meyer <izder456@disroot.org>

# Creative Commons
PERMIT_PACKAGE =	Yes

WANTLIB += c curses m

BUILD_DEPENDS +=	misc/findutils

MAKE_FLAGS +=		GAMES_DIR=${PREFIX}/bin \
			MAN_DIR=${PREFIX}/man/man6 \
			SCORES_DIR=${PREFIX}/share/nbsdgames

USE_GMAKE =		Yes

DEBUG_PACKAGES =	${BUILD_PACKAGES}

pre-configure:
	ln -fs ${LOCALBASE}/bin/gfind ${WRKDIR}/bin/find

ALL_TARGET =		all
INSTALL_TARGET =	install scorefiles manpages

.include <bsd.port.mk>
