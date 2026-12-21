COMMENT =	a collection of curses-based console games

DIST_TUPLE +=	github abakh nbsdgames v6.0.3 .

CATEGORIES =	games

MAINTAINER =	izzy Meyer <izder456@disroot.org>

# Creative Commons
PERMIT_PACKAGE =	Yes

WANTLIB += c curses m

BUILD_DEPENDS +=	misc/findutils

MAKE_FLAGS =		GAMES_DIR=${TRUEPREFIX}/bin MAN_DIR=${TRUEPREFIX}/man/man6 

USE_GMAKE =		Yes

DEBUG_PACKAGES =	${BUILD_PACKAGES}

pre-configure:
	ln -fs ${LOCALBASE}/bin/gfind ${WRKDIR}/bin/find

ALL_TARGET =		all

.include <bsd.port.mk>
