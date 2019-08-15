## Requires
- Python
And any of the following technologies:
- Minimalist (Python-only), pre-bundled with Stimela: [uDocker](https://indigo-dc.gitbooks.io/udocker/content/)
- or optionally [Docker](https://www.docker.com/products/overview)
- or optionally [Singularity](https://sylabs.io/docs/#singularity)

### **Step 1**: Install stimela
For the latest release
```
$ pip install stimela
```

or, the development version (not recommended)
```

$ pip install --user git+git://github.com/sphemakh/Stimela
```

or (virtual environment; **recommended**)

```
$ mkdir stimela_venv
$ cd stimela_venv
$ virtualenv stimela
$ cd stimela
$ source bin/activate
$ pip install stimela
```
### **(For uDocker support)**: Step 2: Pull base images
```
$ stimela pull
``` 
### **(For Docker support)**: Step 2: Pull base images

```
$ stimela pull -d
```

### **(For Singularity support)**: Step 2: Pull base images
Put the following export in the rc file of your favourite shell
```
export SINGULARITY_PULLFOLDER=${WORKSPACE_ROOT}/singularity_images
```
then
```
$ stimela pull -s
```

### (For Docker support only): Step 3: Build executor images
```
$ stimela build
```