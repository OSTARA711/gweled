custom_target('org.ostara711.gweled_128.png',
  input: '../org.ostara711.gweled.svg',
  output: 'org.ostara711.gweled.png',
  command: [
    rsvg_convert,
    '-w', '128', '-h', '128',
    '-o', '@OUTPUT@',
    '@INPUT@'
  ],
  install: true,
  install_dir: join_paths(datadir, 'icons', 'hicolor', '128x128', 'apps')
)
