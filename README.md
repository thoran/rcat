# rcat

Recursively cat files with headers.

## Usage

```
rcat [directory] [PATTERN]
rcat [directory] --include PATTERN [PATTERN ...]
rcat [directory] --exclude PATTERN [PATTERN ...]
```

## Examples

```sh
rcat                                    # All files in current directory, recursively
rcat lib                                # All files in lib/
rcat lib '*.rb'                         # Only .rb files in lib/
rcat lib --include '*.rb' '*.gemspec'   # Multiple patterns
rcat . --exclude '*.log' '*.lock'       # Exclude specific patterns
rcat lib '*.rb' > project.txt           # Capture to file
```

## Output

Each file is printed with a header and a trailing blank line:

```
=== ./lib/foo.rb ===
class Foo
end

=== ./lib/bar.rb ===
class Bar
end

```

Files are sorted alphabetically by path.

## Default exclusions

### Binary files

```
.DS_Store
*.png, *.jpg, *.jpeg, *.gif, *.webp, *.ico, *.svg
*.pdf
*.zip, *.tar, *.gz, *.tgz, *.bz2, *.xz, *.7z
*.gem, *.jar, *.exe, *.dmg, *.pkg
*.o, *.so, *.dylib, *.a
*.sqlite3, *.db
*.woff, *.woff2, *.ttf, *.eot
*.mp3, *.mp4, *.m4a, *.m4v, *.wav, *.flac
```

### Common generated text files

```
*.lock, yarn.lock, package-lock.json, Gemfile.lock
*.min.js, *.min.css
*.map
*.log
.gitignore, .gitattributes, .gitmodules
.editorconfig, .eslintcache
```

### Common directories

```
.bundle, .cache, .git, .next, .nuxt, .venv,
__pycache__, build, coverage, dist, node_modules, tmp, vendor, venv
```

## Installation

```sh
cp rcat /usr/local/bin/
chmod +x /usr/local/bin/rcat
```

## Requirements

POSIX `sh`, `find`, `sort`, `cat`.
