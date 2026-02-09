# frozen_string_literal: true
require 'rake'

desc "Builds the site for deployment"
task :build do
  puts "==> Building Jekyll site..."
  sh 'bundle exec jekyll build --trace'
end

desc "Serves the site locally"
task :serve do
  puts "==> Building and serving site locally..."
  sh 'bundle exec jekyll serve --trace --livereload'
end

desc "Creates a new post"
task :new_post, [:title] do |t, args|
  abort("Missing title argument: rake new_post['Post Title']") unless args[:title]
  title = args[:title]
  slug = title.downcase.strip.gsub(' ', '-').gsub(/[^a-z0-9-]/, '')
  filename = File.join("_posts", "#{Time.now.strftime('%Y-%m-%d')}-#{slug}.md")

  if File.exist?(filename)
    abort("#{filename} already exists!")
  else
    File.open(filename, 'w') do |file|
      file.puts "---"
      file.puts "layout: post"
      file.puts "title: \"#{title}\""
      file.puts "date: #{Time.now.strftime('%Y-%m-%d %H:%M:%S %z')}"
      file.puts "---"
      file.puts "\n<!-- Post content goes here -->"
    end
    puts "Created new post: #{filename}"
  end
end

task :default => [:serve]

