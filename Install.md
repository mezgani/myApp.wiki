# Install

RubyGems Environment:
  - RUBYGEMS VERSION: 3.4.3
  - RUBY VERSION: 3.2.0 (2022-12-25 patchlevel 0) [x86_64-darwin21]
  - INSTALLATION DIRECTORY: /Users/mezgani/.gem
  - USER INSTALLATION DIRECTORY: /Users/mezgani/.gem/ruby/3.2.0
  - RUBY EXECUTABLE: /Users/mezgani/.rbenv/versions/3.2.0/bin/ruby
  - GIT EXECUTABLE: /usr/bin/git
  - EXECUTABLE DIRECTORY: /Users/mezgani/.gem/bin
  - SPEC CACHE DIRECTORY: /Users/mezgani/.gem/specs
  - SYSTEM CONFIGURATION DIRECTORY: /Users/mezgani/.rbenv/versions/3.2.0/etc
  - RUBYGEMS PLATFORMS:
     - ruby
     - x86_64-darwin-21
  - GEM PATHS:
     - /Users/mezgani/.gem/ruby/3.2.0
  - GEM CONFIGURATION:
     - :update_sources => true
     - :verbose => true
     - :backtrace => true
     - :bulk_threshold => 1000
  - REMOTE SOURCES:
     - https://rubygems.org/
  - SHELL PATH:
     - /Users/mezgani/.rbenv/shims
     - /usr/bin
     - /bin



***

git clone https://www.github.com/mezgani/myApp.git
\
cd myApp\
bundle install\
vim config/database.yml\
rail db:create\
rail db:migrate\
rail db:seed\
/bin/dev&
