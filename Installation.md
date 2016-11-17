## Requires
- Python
- [Docker](https://www.docker.com/products/overview)

### **Step 1**: Install stimela
- **system wide install**
```
$ pip install stimela (broken for now)
```
or
```
$ pip install git+git://github.com/sphemakh/Stimela
```
- **Specific user**

```
$ pip install --user stimela (broken for now)
```
or 
```
$ pip install --user git+git://github.com/sphemakh/Stimela
```
Then add **$HOME/.local** binaries and python libraries to the PATH and PYTHONPATH. For my bash shell I add these lines to my *$HOME/.bashrc* file
```
export PATH=$HOME/.local/bin:$PATH
export PYTHONPATH=$HOME/.local/lib/python2.7/site-packages:$PYTHONPATH
```

or (virtual environment)

```
$ mkdir stimela_venv
$ cd stimela_venv
$ virtualenv stimela
$ cd stimela
$ source bin/activate
$ pip install git+git://github.com/sphemakh/Stimela
```

### **Step 2**: Pull base images

```
$ stimela pull
```

### **Step 3**: Build executor images
```
$ stimela build
```