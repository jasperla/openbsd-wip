USE_WXNEEDED =	Yes

COMMENT =	video editor

V =		26.11.15

DIST_TUPLE =	github mltframework shotcut 0aa8d786f0e5e5b3f705603b0735385b9494a55a .
PKGNAME =	shotcut-${V}pl20261223

CATEGORIES =	multimedia

HOMEPAGE =	https://www.shotcut.org/

MAINTAINER =	Josh Grosse <josh@jggimi.net>

# GPLv3+
PERMIT_PACKAGE =	Yes

WANTLIB += ${COMPILER_LIBCXX} GL Qt6Charts Qt6Core Qt6DBus Qt6Gui
WANTLIB += Qt6Multimedia Qt6Network Qt6OpenGL Qt6OpenGLWidgets
WANTLIB += Qt6Qml Qt6Quick Qt6QuickControls2 Qt6QuickWidgets Qt6Sql
WANTLIB += Qt6WebSockets Qt6Widgets Qt6Xml X11 c fftw3 m mlt++-7
WANTLIB += mlt-7 xkbcommon

MODULES =		devel/cmake \
			x11/qt6

BUILD_DEPENDS =		audio/jack \
			devel/sdl2 \
			x11/qt6/qtwebsockets

RUN_DEPENDS =		audio/jack \
			devel/desktop-file-utils \
			devel/sdl2 \
			misc/shared-mime-info \
			multimedia/mlt7,-gpl2 \
			multimedia/pipewire/pipewire,-main \
			x11/gtk+4,-guic \
			x11/qt6/qtwebsockets

LIB_DEPENDS =		math/fftw3 \
			multimedia/mlt7,-main \
			x11/qt6/qtdeclarative \
			x11/qt6/qtcharts \
			x11/qt6/qtwebsockets \
			x11/qt6/qtmultimedia

NO_TEST =		Yes

CONFIGURE_ARGS +=	-DCMAKE_INSTALL_MANDIR=${PREFIX}/man/
CONFIGURE_ARGS +=	-DSHOTCUT_VERSION=${V}

DEBUG_PACKAGES =	${BUILD_PACKAGES}

.include <bsd.port.mk>
