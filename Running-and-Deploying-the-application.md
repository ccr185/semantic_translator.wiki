The semantic translator is provided to you as a docker container that you can run locally.

There is no particular requirement beyond having a working installation of [[Docker|https://www.docker.com/]] that allows one to expose a port locally.

Under linux/OSX it suffices to run:

```bash
$ docker pull ccorre20/semantic_translator
$ docker run -it -p 5000:5000 ccorre20/semantic_translator
```

The second command allows you to run your application interactively in the terminal. You may kill it by pressing ^C in the interactive session. You can also view debug information and any issues directly in this terminal.