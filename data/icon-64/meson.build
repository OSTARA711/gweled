custom_target('org.ostara711.gweled_64.png',
  input: '../org.ostara711.gweled.svg',
  output: 'org.ostara711.gweled.png',
  command: [
    rsvg_convert,
    '-w', '64', '-h', '64',
    '-o', '@OUTPUT@',
    '@INPUT@'
  ],
  install: true,
  install_dir: join_paths(datadir, 'icons', 'hicolor', '64x64', 'apps')
)
