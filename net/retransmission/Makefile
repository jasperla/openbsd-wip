asset:  transmission-4.2.0-dev+r9f54cc6ce6-nightly.20261208.tar.xz


COMMENT-main=	fork of net/transmission
COMMENT-gtk=	fork of net/transmission with GTK interfaces
COMMENT-qt=	fork of net/transmission with Qt interface

REV=		r9f54cc6ce6
DATE=		20261208
DISTNAME=	transmission-4.2.0-dev+${REV}-nightly.${DATE}
FOLDER=		transmission-4.2.0-dev+${REV}

SITES=		https://github.com/retransmission/retransmission/releases/download/nightly/
SITES+=		https://jggimi.net/distfiles/

WRKSRC=		${WRKOBJDIR}/${DISTNAME}/${FOLDER}
WRKDIST=	${WRKSRC}

VER=		4.2.0pre${DATE}

PSEUDO_FLAVORS=	no_gtk no_qt
FLAVOR?=

.if !empty(FLAVOR)
.  if ${FLAVOR:Mno_gtk}
WRKSRC=		${WRKOBJDIR}/${DISTNAME}-no_gtk/${FOLDER}
.  endif
.  if ${FLAVOR:Mno_qt}
WRKSRC=		${WRKOBJDIR}/${DISTNAME}-no_qt/${FOLDER}
.  endif
.  if ${FLAVOR} == "no_gtk no_qt"
WRKSRC=		${WRKOBJDIR}/${DISTNAME}-no_gtk-no_qt/${FOLDER}
.  endif
.  if ${FLAVOR} == "no_qt no_gtk"
WRKSRC=		${WRKOBJDIR}/${DISTNAME}-no_gtk-no_qt/${FOLDER}
.  endif
.endif

PKGNAME-main=	retransmission-${VER}
PKGNAME-gtk=	retransmission-gtk-${VER}
PKGNAME-qt=	retransmission-qt-${VER}

CATEGORIES=	net

HOMEPAGE=	https://retransmission.org/

MAINTAINER=	Josh Grosse <josh@jggimi.net>

DEBUG_PACKAGES=${BUILD_PACKAGES}

# GPLv2+
PERMIT_PACKAGE=	Yes

EXTRACT_SUFX=	.tar.xz

MULTI_PACKAGES=	-main -gtk -qt

# gnu++17
COMPILER =	base-clang ports-gcc

.include <bsd.port.arch.mk>

WANTLIB-main += ${COMPILER_LIBCXX} archive c crypto curl intl m miniupnpc
WANTLIB-main += natpmp psl simdutf ssl z

WANTLIB-gtk += ${COMPILER_LIBCXX} archive atk-1.0 atkmm-1.6 c cairo
WANTLIB-gtk += cairo-gobject cairomm-1.0 crypto curl gdk-3 gdk_pixbuf-2.0
WANTLIB-gtk += gdkmm-3.0 gio-2.0 giomm-2.4 glib-2.0 glibmm-2.4 gobject-2.0
WANTLIB-gtk += gtk-3 gtkmm-3.0 harfbuzz intl m miniupnpc natpmp pango-1.0
WANTLIB-gtk += pangocairo-1.0 pangomm-1.4 psl sigc-2.0 simdutf ssl
WANTLIB-gtk += z

WANTLIB-qt += ${COMPILER_LIBCXX} GL Qt6Core Qt6DBus Qt6Gui Qt6Network
WANTLIB-qt += Qt6Svg Qt6Widgets archive c crypto curl intl m miniupnpc
WANTLIB-qt += natpmp psl simdutf ssl z

MODULES +=		devel/cmake \
			textproc/intltool

BUILD_DEPENDS +=	devel/fmt

LIB_DEPENDS-common +=	archivers/libarchive \
			net/curl \
			net/libpsl \
			net/miniupnp/libnatpmp \
			net/miniupnp/miniupnpc>=1.9 \
			textproc/simdutf

LIB_DEPENDS-main =	${LIB_DEPENDS-common}

LIB_DEPENDS-gtk +=	${LIB_DEPENDS-common} \
			devel/pango \
			x11/gtk3mm \
			x11/gtk+3

LIB_DEPENDS-qt +=	${LIB_DEPENDS-common} \
			${MODQT_LIB_DEPENDS} \
			x11/qt6/qtsvg

RUN_DEPENDS-gtk +=	${PKGNAME-main}:${BUILD_PKGPATH} \
			devel/desktop-file-utils \
			x11/gtk+4,-guic

RUN_DEPENDS-qt +=	${PKGNAME-main}:${BUILD_PKGPATH} \
			devel/desktop-file-utils

MODCMAKE_POLICY_VERSION_OVERRIDE = Yes

CONFIGURE_ARGS +=	-DENABLE_CLI=ON \
			-DENABLE_TESTS=OFF \
			-DRUN_CLANG_TIDY=OFF

# XXX sees ports libevent2 but picks base libevent expecting a single .so.*
# use the bundle until upstream cmake code gets fixed
CONFIGURE_ARGS +=	-DUSE_SYSTEM_EVENT2=OFF

.if ${BUILD_PACKAGES:M-gtk}
CONFIGURE_ARGS +=	-DENABLE_GTK=ON \
			-DUSE_GTK_VERSION=3
.else
CONFIGURE_ARGS +=	-DENABLE_GTK=OFF
.endif

.if ${BUILD_PACKAGES:M-qt}
MODULES +=		x11/qt6
# XXX =6 finds "Qt6", =5 fails to find "Qt", but Qt6 is preferred, anyway
CONFIGURE_ARGS +=	-DENABLE_QT=ON \
			-DUSE_QT_VERSION=6
.else
CONFIGURE_ARGS +=	-DENABLE_QT=OFF
.endif

.include <bsd.port.mk>
