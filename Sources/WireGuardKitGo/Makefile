# SPDX-License-Identifier: MIT
#
# Copyright (C) 2018-2019 Jason A. Donenfeld <Jason@zx2c4.com>. All Rights Reserved.

# These are generally passed to us by xcode, but we set working defaults for standalone compilation too.
ARCHS ?= x86_64 arm64
PLATFORM_NAME ?= macosx
SDKROOT ?= $(shell xcrun --sdk $(PLATFORM_NAME) --show-sdk-path)
# When called from Xcode, CONFIGURATION_BUILD_DIR will be set to the build products directory
# For standalone builds, use $(CURDIR)/out
CONFIGURATION_BUILD_DIR ?= $(CURDIR)/out
CONFIGURATION_TEMP_DIR ?= $(CURDIR)/.tmp

export PATH := $(PATH):/usr/local/bin:/opt/homebrew/bin
export CC ?= clang
LIPO ?= lipo
DESTDIR ?= $(CONFIGURATION_BUILD_DIR)
BUILDDIR ?= $(CONFIGURATION_TEMP_DIR)/wireguard-go-bridge

CFLAGS_PREFIX := $(if $(DEPLOYMENT_TARGET_CLANG_FLAG_NAME),-$(DEPLOYMENT_TARGET_CLANG_FLAG_NAME)=$($(DEPLOYMENT_TARGET_CLANG_ENV_NAME)),) -isysroot $(SDKROOT) -arch
GOARCH_arm64 := arm64
GOARCH_x86_64 := amd64
GOOS_macosx := darwin
GOOS_iphoneos := ios
GOOS_iphonesimulator := ios

build: $(DESTDIR)/libwg-go.a
version-header: $(DESTDIR)/wireguard-go-version.h

# Never let the go command switch to a downloaded toolchain when go.mod asks for a newer Go than the
# installed one: the switch re-points GOROOT at the download and silently drops the runtime patch
# below. Fail loudly instead; the fix is to upgrade the installed Go (`brew upgrade go`).
# Make 3.81 (macOS) doesn't export variables into $(shell), so it's repeated on the call below.
export GOTOOLCHAIN := local

REAL_GOROOT := $(shell GOTOOLCHAIN=local go env GOROOT 2>/dev/null)
# The patched GOROOT copy is stamped with the Go version, so upgrading Go re-copies and re-patches
# it. With a plain stamp, a build folder from the previous Go kept its old standard library and the
# new compiler failed against it (e.g. "package crypto/mldsa is not in std").
# The runtime patches are prerequisites too, so adding or changing one re-copies and re-patches it
# as well. Without that, an existing build folder kept building with the old set of patches.
REAL_GOVERSION := $(shell GOTOOLCHAIN=local go env GOVERSION 2>/dev/null)
export GOROOT := $(BUILDDIR)/goroot
GOROOT_STAMP := $(GOROOT)/.prepared-$(REAL_GOVERSION)
$(GOROOT_STAMP): $(wildcard goruntime-*.diff)
	[ -n "$(REAL_GOROOT)" ]
	mkdir -p "$(GOROOT)"
	rsync -a --delete --exclude=pkg/obj/go-build "$(REAL_GOROOT)/" "$(GOROOT)/"
	cat goruntime-*.diff | patch -p1 -f -N -r- -d "$(GOROOT)"
	touch "$@"

define libwg-go-a
$(BUILDDIR)/libwg-go-$(1).a: export CGO_ENABLED := 1
$(BUILDDIR)/libwg-go-$(1).a: export CGO_CFLAGS := $(CFLAGS_PREFIX) $(ARCH)
$(BUILDDIR)/libwg-go-$(1).a: export CGO_LDFLAGS := $(CFLAGS_PREFIX) $(ARCH)
$(BUILDDIR)/libwg-go-$(1).a: export GOOS := $(GOOS_$(PLATFORM_NAME))
$(BUILDDIR)/libwg-go-$(1).a: export GOARCH := $(GOARCH_$(1))
$(BUILDDIR)/libwg-go-$(1).a: $(GOROOT_STAMP) go.mod
	go build -tags=ios,with_gvisor -ldflags=-w -trimpath -v -o "$(BUILDDIR)/libwg-go-$(1).a" -buildmode c-archive
	rm -f "$(BUILDDIR)/libwg-go-$(1).h"
	@if [ "$(PLATFORM_NAME)" = "iphonesimulator" ]; then \
		$(CC) $(CFLAGS_PREFIX) $(1) -c darwin_stubs.c -o "$(BUILDDIR)/darwin_stubs-$(1).o"; \
		ar -r "$(BUILDDIR)/libwg-go-$(1).a" "$(BUILDDIR)/darwin_stubs-$(1).o"; \
		ranlib "$(BUILDDIR)/libwg-go-$(1).a"; \
		rm -f "$(BUILDDIR)/darwin_stubs-$(1).o"; \
	fi
endef
$(foreach ARCH,$(ARCHS),$(eval $(call libwg-go-a,$(ARCH))))

$(DESTDIR)/wireguard-go-version.h: go.mod $(GOROOT_STAMP)
	 sed -E -n 's/.*golang\.zx2c4\.com\/wireguard +v[0-9.]+-[0-9]+-([0-9a-f]{8})[0-9a-f]{4}.*/#define WIREGUARD_GO_VERSION "\1"/p' "$<" > "$@"

$(DESTDIR)/libwg-go.a: $(foreach ARCH,$(ARCHS),$(BUILDDIR)/libwg-go-$(ARCH).a)
	@mkdir -vp "$(DESTDIR)"
	$(LIPO) -create -output "$@" $^

clean:
	rm -rf "$(BUILDDIR)" "$(DESTDIR)/libwg-go.a" "$(DESTDIR)/wireguard-go-version.h"

install: build

.PHONY: clean build version-header install
