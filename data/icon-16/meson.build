custom_target('org.ostara711.gweled_16.png',
  input: '../org.ostara711.gweled.svg',
  output: 'org.ostara711.gweled.png',
  command: [
    rsvg_convert,
    '-w', '16', '-h', '16',
    '-o', '@OUTPUT@',
    '@INPUT@'
  ],
  install: true,
  install_dir: join_paths(datadir, 'icons', 'hicolor', '16x16', 'apps')
)
