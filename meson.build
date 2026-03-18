project('bectl', 'c', version: '0.1.0')
add_project_arguments('-D_LARGEFILE64_SOURCE', '-D_FILE_OFFSET_BITS=64', language: 'c')

subdir('libbe')

libbe_dep = declare_dependency(
  include_directories: libbe_inc,
  link_with: libbe,
)

subdir('bectl')
