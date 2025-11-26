# Reproduction steps

## helmfile `1.2.1` panics

```
$ /tmp/helmfile-1.2.1 -f helmfile.d template > /dev/null
Building dependency release=without-transformers, chart=/tmp/helmfile-bug-reproduction/chart
Templating release=without-transformers, chart=/tmp/helmfile-bug-reproduction/chart
panic: BUG: please file an github issue for this unhandled error: *errors.errorString: [exit status 1

        COMMAND:
          helm pull ../chart --untar -d /tmp/chartify55594344/with-transformers

        OUTPUT:
          Error: repo .. not found]

goroutine 38 [running]:
github.com/helmfile/helmfile/cmd.toCLIError(0xc000472b40?, {0x5afe620?, 0xc0007e0d60?})
        /home/runner/work/helmfile/helmfile/cmd/root.go:38 +0x268
github.com/helmfile/helmfile/cmd.NewTemplateCmd.func1(0xc001036800?, {0x51f5319?, 0x4?, 0x51f540d?})
        /home/runner/work/helmfile/helmfile/cmd/template.go:29 +0x117
github.com/spf13/cobra.(*Command).execute(0xc001038f08, {0xc000b88d00, 0x2, 0x2})
        /home/runner/go/pkg/mod/github.com/spf13/cobra@v1.10.1/command.go:1015 +0xb02
github.com/spf13/cobra.(*Command).ExecuteC(0xc001022008)
        /home/runner/go/pkg/mod/github.com/spf13/cobra@v1.10.1/command.go:1148 +0x465
github.com/spf13/cobra.(*Command).Execute(0xc00078e780?)
        /home/runner/go/pkg/mod/github.com/spf13/cobra@v1.10.1/command.go:1071 +0x13
main.main.func1()
        /home/runner/work/helmfile/helmfile/main.go:29 +0x69
created by main.main in goroutine 1
        /home/runner/work/helmfile/helmfile/main.go:21 +0xcf
```

## Templating release without transformers works
```
$ /tmp/helmfile-1.2.1 -l name=without-transformers template > /dev/null
Building dependency release=without-transformers, chart=/tmp/helmfile-bug-reproduction/chart
Templating release=without-transformers, chart=/tmp/helmfile-bug-reproduction/chart
```

## Templating single release file works
```
$ /tmp/helmfile-1.2.1 -f helmfile.d/with-transformers.yaml template > /dev/null
Building dependency release=with-transformers, chart=/tmp/chartify872310869/with-transformers
Templating release=with-transformers, chart=/tmp/chartify872310869/with-transformers
```

## helmfile `1.1.9` works
```
$ /tmp/helmfile-1.1.9 template > /dev/null
Building dependency release=with-transformers, chart=/tmp/chartify372211850/with-transformers
Templating release=with-transformers, chart=/tmp/chartify372211850/with-transformers
Building dependency release=without-transformers, chart=../chart
Templating release=without-transformers, chart=../chart
```

# Environment

```
$ helm version
version.BuildInfo{Version:"v3.19.2", GitCommit:"8766e718a0119851f10ddbe4577593a45fadf544", GitTreeState:"clean", GoVersion:"go1.24.9"}
```

```
$ /tmp/helmfile-1.1.9 version

▓▓▓ /tmp/helmfile-1.1.9

  Version              1.1.9
  Git Commit           4a1c53c
  Build Date           30 Oct 25 20:00 +07 (3 weeks ago)
  Commit Date          30 Oct 25 10:22 +07 (3 weeks ago)
  Dirty Build          no
  Go version           1.24.6
  Compiler             gc
  Platform             linux/amd64

  │ A new release is available: 1.1.9 → v1.2.1
  │ https://github.com/helmfile/helmfile/releases/tag/v1.2.1
```
```
$ /tmp/helmfile-1.2.1 version

▓▓▓ /tmp/helmfile-1.2.1

  Version              1.2.1
  Git Commit           570ee3a
  Build Date           23 Nov 25 17:40 +07 (3 days ago)
  Commit Date          23 Nov 25 16:32 +07 (3 days ago)
  Dirty Build          no
  Go version           1.25.4
  Compiler             gc
  Platform             linux/amd64
```
