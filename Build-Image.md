
Build the ***Docker Image*** without using ***cached*** versions of previous image build stages.

```bash
sudo docker build -f php-5-6-apache.Dockerfile --target php-5-6-build --no-cache -t php-5-6-web-server:latest .
```

**N.B.**

- Using `-f php-5-6-apache.Dockerfile`

    To specify the *filename* to ***build*** otherwise it is expected to be named `Dockerfile`.

- Using `--target php-5-6-build`

    To select the ***build target stage***[^multi_stage_builds_note] from the *Dockerfile*.

[^multi_stage_builds_note]: Used mostly in ***Multi Stage*** image builds.
