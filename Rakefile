# frozen_string_literal: true

# vi: et lbr sw=2 ts=2 tw=79 wrap
# SPDX-FileCopyrightText: 2020-2026 David Rabkin
# SPDX-License-Identifier: 0BSD

require 'rake/testtask'

task default: %w[test]

desc 'Build the gem'
task :build do
  sh 'gem build transcode.gemspec'
end

desc 'Build the GitHub Pages site into _site'
task :docs do
  mkdir_p '_site'
  cp '.github/pages/favicon.svg', '_site/favicon.svg'
  sh 'asciidoctor',
     '--attribute', 'docinfo=private',
     '--attribute', 'docinfodir=.github/pages',
     '--attribute', 'pages-build',
     '--out-file', '_site/index.html',
     'README.adoc'
end

desc 'Run RuboCop'
task :lint do
  sh 'rubocop'
end

desc 'Run the test suite'
Rake::TestTask.new(:test) do |t|
  t.pattern = 'test/test_*.rb'
end
