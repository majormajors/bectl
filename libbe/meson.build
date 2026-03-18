libbe_deps = [
  dependency('libzfs'),
  dependency('libzfsbootenv'),
  dependency('libkmod'),
]

libbe_srcs = [
  'be.c',
  'be_access.c',
  'be_error.c',
  'be_info.c',
]

libbe_inc = include_directories('.')

libbe = shared_library(
  'be', libbe_srcs,
  include_directories: libbe_inc,
  dependencies: libbe_deps,
  install: true
)

pkg = import('pkgconfig')
pkg.generate(
  libraries: [libbe],
  version: '0.1.0',
  name: 'LibBE',
  description: 'Shared library for managing ZFS boot environments.',
  filebase: 'libbe',
  subdirs: ['libbe'],
)

install_man('libbe.3')

install_headers('be.h', subdir: 'libbe')
