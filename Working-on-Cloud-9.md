The class v1 RSpec files need a bit of change for the new versions of Ruby and RSpec that come with the SaaSbook installation.

1. In the `.rspec` configuration file, change the `--format` line to `--format documentation`.

2. In each of the tests in the `spec/` directory, change `require 'debugger'` to `require 'byebug'`.

3. In each of the tests in the `spec/` directory, add `RSpec.configure { |config| config.expect_with(:rspec) { |c| c.syntax = :should }}`.  (The `should` syntax has been deprecated.  This is a quick hack to deal with it.  I don't think this solution is perfect, but it seems to work for the short term.    Over the longer term, we should use the new RSpec format, although that may never happen for this problem.)

_I have not verified that all of the tests work correctly under the new Ruby and RSpec._