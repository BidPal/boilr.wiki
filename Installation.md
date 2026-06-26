### Building from Source
Make sure you have setup a Go >= 1.7 development environment and the `GOPATH`
environment variable is configured
(see [official docs](https://golang.org/doc/code.html#GOPATH) for instructions)
and your `PATH` includes `$GOPATH/bin`.

Then use the following command
```bash
go install github.com/BidPal/boilr@latest
```

If this fails, you may need to run
```bash
GODEBUG=http2client=0 go install github.com/BidPal/boilr@latest
```

The binary will be installed into `$GOPATH/bin`.