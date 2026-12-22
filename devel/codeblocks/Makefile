# manual CI post-25.03
BROKEN-alpha=	sqvm.cpp:394:1: internal compiler error: Segmentation fault
COMMENT=	Code::Blocks C/C++ IDE

#V=		25.03
#
#DISTNAME=	codeblocks_${V}
#PKGNAME=	codeblocks-${V}
#WRKSRC=		${WRKDIR}/codeblocks_${V}
#
#EXTRACT_SUFX=	.tar.xz

DIST_TUPLE =    github jggimi codeblocks 5f41f378f48f11833f7278926c9c3247c04b998d .
SVN_REV = 	14100
SVN_DATE =	2026-12-22
SUBST_VARS +=	SVN_REV SVN_DATE
V =             25.03pl${SVN_REV}
PKGNAME =       codeblocks-${V}


#SITES=		${SITE_SOURCEFORGE:=codeblocks/Sources/${V}/}

DEBUG_PACKAGES=${BUILD_PACKAGES}

SHARED_LIBS +=  codeblocks           0.1      # 0.1
SHARED_LIBS +=  wxchartctrl          0.1      # 0.1
SHARED_LIBS +=  wxflatnotebook       0.1      # 0.1
SHARED_LIBS +=  wxcustombutton       0.1      # 0.1
SHARED_LIBS +=  wximagepanel         0.1      # 0.1
SHARED_LIBS +=  wxspeedbutton        0.1      # 0.1
SHARED_LIBS +=  wxkwic               0.1      # 0.1
SHARED_LIBS +=  wxled                0.1      # 0.1
SHARED_LIBS +=  wxsmithlib           0.1      # 0.1
SHARED_LIBS +=  wxmathplot           0.1      # 0.1

CATEGORIES=	devel x11
DPB_PROPERTIES= parallel

MAINTAINER=	Josh Grosse <josh@jggimi.net>
HOMEPAGE=	https://www.codeblocks.org/

# GPLv3
PERMIT_PACKAGE=	Yes

WANTLIB += ${COMPILER_LIBCXX} ICE Lerc SDL2 SM X11 XRes Xau Xcomposite
WANTLIB += Xcursor Xdamage Xdmcp Xext Xfixes Xi Xinerama Xrandr
WANTLIB += Xrender Xss Xtst Xxf86vm atk-1.0 atk-bridge-2.0 atspi
WANTLIB += bz2 c cairo cairo-gobject crypto curl curses dbus-1
WANTLIB += enchant-2 epoll-shim epoxy execinfo expat ffi fontconfig
WANTLIB += freetype fribidi gcrypt gdk-3 gdk_pixbuf-2.0 gio-2.0
WANTLIB += glib-2.0 gmodule-2.0 gobject-2.0 gpg-error graphite2
WANTLIB += gspell-1 gthread-2.0 gtk-3 harfbuzz hunspell-1.7 iconv
WANTLIB += icudata icuuc intl jpeg lzma m mspack nghttp2 nghttp3
WANTLIB += ngtcp2 ngtcp2_crypto_libressl notify pango-1.0 pangocairo-1.0
WANTLIB += pangoft2-1.0 pcre2-32 pcre2-8 pixman-1 png samplerate
WANTLIB += secret-1 sndio ssl tiff usbhid util wayland-client
WANTLIB += wayland-cursor wayland-egl wx_baseu-3.2 wx_baseu_net-3.2
WANTLIB += wx_baseu_xml-3.2 wx_gtk3u_aui-3.2 wx_gtk3u_core-3.2
WANTLIB += wx_gtk3u_html-3.2 wx_gtk3u_propgrid-3.2 wx_gtk3u_qa-3.2
WANTLIB += wx_gtk3u_richtext-3.2 wx_gtk3u_xrc-3.2 xcb xcb-render
WANTLIB += xcb-shm xkbcommon z zstd

BUILD_DEPENDS=  archivers/zip \
                devel/boost

LIB_DEPENDS=	archivers/bzip2 \
		textproc/hunspell \
		x11/wxWidgets

RUN_DEPENDS=	devel/desktop-file-utils \
		misc/shared-mime-info \
		x11/gtk+4,-guic

# C++17
COMPILER =		base-clang ports-gcc

USE_GMAKE=		Yes
AUTOCONF_VERSION=	2.71
AUTOMAKE_VERSION=	1.15
BUILD_DEPENDS +=	${MODGNU_AUTOCONF_DEPENDS} \
			${MODGNU_AUTOMAKE_DEPENDS} \
			devel/libtool

CONFIGURE_STYLE=autoreconf
AUTORECONF=	./bootstrap

CXXFLAGS +=	-std=c++17
CONFIGURE_ENV=	CPPFLAGS="-I${X11BASE}/include -I${LOCALBASE}/include" \
		LDFLAGS="-L/usr/lib -L${X11BASE}/lib -L${LOCALBASE}/lib"
CONFIGURE_ARGS=	--with-contrib-plugins=all,-FileManager
CONFIGURE_ARGS += --enable-debug

post-patch:
	cd ${WRKSRC} && \
	${SUBST_CMD} src/plugins/compilergcc/compilergcc.cpp bootstrap && \
	rm update_revision.sh

post-install:
	find ${PREFIX}/share/codeblocks -type f -perm 444 \
		-exec chmod 644 '{}' +
	rm ${PREFIX}/lib/codeblocks/plugins/*.{a,la}

.include <bsd.port.mk>
