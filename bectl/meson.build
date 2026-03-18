bectl_deps = [
  dependency('libzfs'),
  dependency('libzfsbootenv'),
  dependency('libkmod'),
  libbe_dep
]

bectl_srcs = [
  'bectl.c',
  'bectl_jail.c',
  'bectl_list.c',
]

install_man('bectl.8')

executable('bectl', bectl_srcs,
  include_directories: libbe_inc,
  dependencies: bectl_deps,
  install: true
)
