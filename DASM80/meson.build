project('dasm80', 'c',
  version: '1.41-beta.1',
  default_options: [
    'warning_level=2',
    'c_std=c99'
  ]
)

# Source files
sources = files(
  'DASM80.c',
  'disasZ80.c',
  'memZ80.c'
)

# Compiler arguments
c_args = []

# Platform-specific configuration
if host_machine.system() == 'windows'
  # Windows-specific defines
  c_args += [
    '-D_CRT_SECURE_NO_WARNINGS',
    '-D_CRT_SECURE_CPP_OVERLOAD_STANDARD_NAMES=1',
  ]
  # On Windows with MSVC, conio.h is available
  if meson.get_compiler('c').get_id() == 'msvc'
    c_args += ['-D_WIN32_WINNT=0x0501']
  endif
else
  # On non-Windows platforms, we may need to handle _getch() and _fileno()
  # These are typically available on most Unix-like systems
  c_args += ['-D_POSIX_C_SOURCE=200809L']
endif

# Build the executable
executable('dasm80',
  sources,
  c_args: c_args,
  install: true
)
