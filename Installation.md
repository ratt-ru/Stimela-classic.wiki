## Requires
- Python
And any of the following technologies:
- Minimalist (Python-only), pre-bundled with Stimela: [uDocker](https://indigo-dc.gitbooks.io/udocker/content/)
  - Note that udocker does not have support for python 3.
- or optionally [podman](https://github.com/containers/libpod/blob/master/install.md) and [buildah](https://github.com/containers/buildah/blob/master/install.md) \[**recommended**\] 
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
### **(For podman support)**: Step 2: Pull base images

```
$ stimela pull -p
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