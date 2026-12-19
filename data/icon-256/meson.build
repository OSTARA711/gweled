custom_target('org.ostara711.gweled_256.png',
  input: '../org.ostara711.gweled.svg',
  output: 'org.ostara711.gweled.png',
  command: [
    rsvg_convert,
    '-w', '256', '-h', '256',
    '-o', '@OUTPUT@',
    '@INPUT@'
  ],
  install: true,
  install_dir: join_paths(datadir, 'icons', 'hicolor', '256x256', 'apps')
)
