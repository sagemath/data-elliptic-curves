project('elliptic-curve-databases', version: '0.8.3', meson_version: '>=1.13.0')

python = import('python').find_installation(pure: true)
python.install_sources(
  'src/elliptic_curve_databases/__init__.py',
  subdir: 'elliptic_curve_databases',
)
install_subdir(
  'src/elliptic_curve_databases/data',
  install_dir: python.get_install_dir() / 'elliptic_curve_databases',
  exclude_directories: ['__pycache__'],
)
