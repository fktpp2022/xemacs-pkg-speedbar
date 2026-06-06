# speedbar - Provides a separate frame with convenient references.
cmake_minimum_required(VERSION 3.16)

if(NOT DEFINED XEMACS_PKG_INSTALL_PREFIX)
  project(xemacs-pkg-speedbar VERSION 1.32 LANGUAGES NONE)
  list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/../../cmake")
  find_package(XEmacs REQUIRED)
  include(XEmacsPackage)
  set(XEMACS_PKG_INSTALL_PREFIX "share/xemacs/xemacs-packages")
  set(XEMACS_PKG_SOURCE_DIR_speedbar "${CMAKE_CURRENT_SOURCE_DIR}" CACHE INTERNAL "")
endif()

xemacs_add_package(
  NAME speedbar
  VERSION 1.32
  PKG_TYPE regular
  CATEGORY standard
  REQUIRES xemacs-base edebug cedet-common
  MAINTAINER "XEmacs Development Team <xemacs-beta@xemacs.org>"
  AUTHOR_VERSION 1.0pre4

  ELCS
    bigclock.elc dframe.elc rpm.elc sb-ant.elc sb-gud.elc sb-html.elc
    sb-image.elc sb-info.elc sb-rmail.elc sb-texinfo.elc sb-w3.elc
    speedbar.elc

  PRELOADS -l speedbar.el

  STANDARD_DOCS
)
