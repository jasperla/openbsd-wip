COMMENT=	re-connectable remote shell

V=		7.1.1
GH_ACCOUNT=	MisterTea
GH_PROJECT=	EternalTerminal
GH_TAGNAME=	et-v$V
PKGNAME=	eternalterminal-$V

CATEGORIES=	net

# https://github.com/MisterTea/EternalTerminal
HOMEPAGE=	https://mistertea.github.io/EternalTerminal/

# Apache 2.0
PERMIT_PACKAGE= Yes

WANTLIB += ${COMPILER_LIBCXX} absl_base absl_city absl_civil_time
WANTLIB += absl_debugging_internal absl_decode_rust_punycode absl_demangle_internal
WANTLIB += absl_demangle_rust absl_examine_stack absl_graphcycles_internal
WANTLIB += absl_hardening absl_hash absl_int128 absl_kernel_timeout_internal
WANTLIB += absl_leak_check absl_log_entry absl_log_globals absl_log_internal_check_op
WANTLIB += absl_log_internal_fnmatch absl_log_internal_format
WANTLIB += absl_log_internal_globals absl_log_internal_log_sink_set
WANTLIB += absl_log_internal_message absl_log_internal_nullguard
WANTLIB += absl_log_internal_proto absl_log_internal_structured_proto
WANTLIB += absl_log_severity absl_log_sink absl_malloc_internal
WANTLIB += absl_raw_logging_internal absl_source_location absl_spinlock_wait
WANTLIB += absl_stacktrace absl_str_format_internal absl_strerror
WANTLIB += absl_strings absl_strings_internal absl_symbolize absl_synchronization
WANTLIB += absl_throw_delegate absl_time absl_time_zone absl_tracing_internal
WANTLIB += absl_utf8_for_code_point absl_vlog_config_internal
WANTLIB += c crypto execinfo m protobuf sodium ssl utf8_range
WANTLIB += utf8_validity util z

DEBUG_PACKAGES=	${BUILD_PACKAGES}

# C++20
COMPILER=	base-clang ports-gcc

MODULES=	devel/cmake

LIB_DEPENDS=	devel/gflags \
		devel/protobuf \
		security/libsodium

CONFIGURE_ARGS=	-DDISABLE_VCPKG=ON \
		-DDISABLE_TELEMETRY=ON \
		-DCMAKE_INSTALL_PREFIX=${TRUEPREFIX}

post-install:
	${INSTALL_DATA_DIR} ${PREFIX}/share/examples/eternalterminal
	${INSTALL_DATA} ${WRKSRC}/etc/et.cfg ${PREFIX}/share/examples/eternalterminal/

.include <bsd.port.mk>
