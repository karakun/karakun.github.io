source "https://rubygems.org"

# The site is built by GitHub Actions and deployed to cyon, not built by
# GitHub Pages. So we pin Jekyll and its plugins directly instead of using
# the github-pages gem, which forces safe mode and disables _plugins/.
# Versions match what github-pages 232 used, so the output stays the same.
gem "jekyll", "3.10.0"
gem "kramdown-parser-gfm", "~> 1.1"

group :jekyll_plugins do
  gem "jekyll-feed", "~> 0.17"
  gem "jekyll-paginate", "~> 1.1"
  gem "jekyll-seo-tag", "~> 2.8"
end

# Windows does not include zoneinfo files, so bundle the tzinfo-data gem
gem "tzinfo-data", platforms: [:mingw, :mswin, :x64_mingw, :jruby]

# Performance-booster for watching directories on Windows
gem "wdm", "~> 0.1.0" if Gem.win_platform?

# No longer default gems since Ruby 3.4; Jekyll 3.10 and its
# dependencies still require them
gem "base64"
gem "bigdecimal"
gem "csv"
gem "logger"

# Needed by `jekyll serve` on Ruby 3+
gem "webrick", "~> 1.7"
