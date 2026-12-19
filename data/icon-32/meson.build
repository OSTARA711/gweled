custom_target('org.ostara711.gweled_32.png',
  input: '../org.ostara711.gweled.svg',
  output: 'org.ostara711.gweled.png',
  command: [
    rsvg_convert,
    '-w', '32', '-h', '32',
    '-o', '@OUTPUT@',
    '@INPUT@'
  ],
  install: true,
  install_dir: join_paths(datadir, 'icons', 'hicolor', '32x32', 'apps')
)
