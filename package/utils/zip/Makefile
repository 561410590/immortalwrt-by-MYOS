#
# Copyright (C) 2007-2016 OpenWrt.org
#
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=zip
PKG_REV:=30
PKG_VERSION:=3.0

PKG_SOURCE:=$(PKG_NAME)$(PKG_REV).tar.gz
PKG_SOURCE_URL:=@SF/infozip
PKG_HASH:=f0e8bb1f9b7eb0b01285495a2699df3a4b766784c1765a8f1aeedf63c0806369

PKG_LICENSE:=BSD-4-Clause
PKG_LICENSE_FILES:=LICENSE
PKG_CPE_ID:=cpe:/a:zip_project:zip

PKG_RELEASE:=1
PKG_BUILD_DIR:=$(BUILD_DIR)/zip$(PKG_REV)
PATCH_DIR:=$(TOPDIR)/tools/zip/patches

include $(INCLUDE_DIR)/package.mk

define Package/zip
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=Info-ZIP archive creator
endef

define Build/Compile
	+$(MAKE) $(PKG_JOBS) -C $(PKG_BUILD_DIR) -I. -f unix/Makefile \
		CC="$(TARGET_CC)" BIND="$(TARGET_CC)" \
		CFLAGS="$(TARGET_CPPFLAGS) $(TARGET_CFLAGS) -I. -DUNIX -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64 -DSYMLINKS" \
		LFLAGS1="$(TARGET_LDFLAGS)" LFLAGS2="" zip
endef

define Package/zip/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/zip $(1)/usr/bin/
endef

$(eval $(call BuildPackage,zip))
