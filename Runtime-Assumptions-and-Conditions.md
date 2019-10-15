## When no more connections are available?

It waits for the configured timeout and then returns an error: https://docs.rs/r2d2/0.8.5/r2d2/struct.Builder.html#method.connection_timeout

The default is 30s.

There is also an idle timeout for the pooled connections. They will close if not used. Default is 10min.