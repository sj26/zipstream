# ZipStream

**Zipstream is retired. Use [ZipKit](https://github.com/julik/zip_kit) instead.**

ZipKit writes ZIP archives without seeking, streams large file contents in chunks, and supports ZIP64. In a Rails app, replace `.zipstream` views with ZipKit's `zip_kit_stream` controller helper. See the [ZipKit Rails guide](https://github.com/julik/zip_kit#diving-in-send-some-large-csv-reports-from-rails).

## Historical usage

Zipstream wrote ZIP archives to a stream. Its legacy Rails integration provided a view handler for `index.zipstream`, a Ruby file with a `zip` object:

```ruby
@entries.each do |entry|
  zip.write "entry-#{entry.id}.txt", entry.to_s
end
```

The view was rendered implicitly from:

```ruby
class EntriesController
  def index
    @entries = Entry.all
  end
end
```

## Caveats

Keep in mind that this will use one of your workers/threads/processes until the file is completely downloaded. We are using an iterated rack body which streams so if rack/web servers handle this nicely then you might be in luck.

Tested with Rails 3.1 on REE 1.8.7 and MRI 1.9.3.

Zipstream buffers each file before it writes the entry. Use ZipKit for large files or modern Rails apps.

## Thanks

Inspired by Rails Builder templates and http://pablotron.org/software/zipstream-php/

## License

Copyright (c) 2011 Samuel Cochran (sj26@sj26.com). Released under the MIT License, see [LICENSE][license] for details.

  [license]: LICENSE
