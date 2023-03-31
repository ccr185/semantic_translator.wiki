## Running from the Docker container
The semantic translator is provided to you as a docker container that you can run locally.

There is no particular requirement beyond having a working installation of [[Docker|https://www.docker.com/]] that allows one to expose a port locally.

Under linux/OSX it suffices to run:

```sh
$ docker pull ccorre20/semantic_translator
$ docker run -it -p 5000:5000 ccorre20/semantic_translator
```

The second command allows you to run your application interactively in the terminal. You may kill it by pressing ^C in the interactive session. You can also view debug information and any issues directly in this terminal.

## Running Locally

Another option for running the translator is by cloning the repository and installing the dependencies and then running the flask server directly. Two `requirements.txt` files are made available in the repository and could be used to set up either pip or a conda environment (though this remains untested). Another way forward is (with a clean pip environment and python v3.10+) to install the core dependencies as follows:
```sh
$ pip install flask minizinc swiplserver pydantic networkx pyhumps textx
```
Then the application can be run with the following command:
```
$ flask run
```