## Resources

https://github.com/joerick/cibuildwheel

https://github.com/astrofrog/autowheel

the docker images 

https://github.com/pypa/manylinux

e.g.

quay.io/pypa/manylinux1_x86_64

## run the docker image

docker run -it --rm quay.io/pypa/manylinux1_x86_64 /bin/bash

## install cmake

need a version that works on old centos 5.11

https://github.com/Kitware/CMake/releases?after=v3.11.0-rc4

use `docker ps` to find name of container

use `docker cp ` to copy cmake to container

then follow https://cmake.org/install/ ie cd into cmake source directory and:

```
 ./bootstrap
  make
  make install
```

## ANTsPy

clone it 

```
git clone https://github.com/ANTsX/ANTsPy.git
```

## build wheels for various platforms

```
PLAT=manylinux1_x86_64
export TWINE_USERNAME=__token__
# also export your unique API token
export TWINE_PASSWORD=pypi-FIXMEOTHERSTUFFHERE
ct=100
for PYBIN in /opt/_internal/cpython-3.7.6/bin/ /opt/_internal/cpython-3.8.2/bin/ /opt/_internal/cpython-3.4.10/bin/ /opt/_internal/cpython-3.5.9/bin/ /opt/_internal/cpython-3.6.10/bin/ ; do
  ${PYBIN}python -m pip install twine
  mkdir build${ct}
  cd build${ct}
  git clone https://github.com/ANTsX/ANTsPy.git
  cd ANTsPy
  ${PYBIN}python setup.py install
  ${PYBIN}python setup.py sdist bdist_wheel
  auditwheel repair dist/*whl --plat $PLAT
  twine upload wheelhouse/*
  cd ..
  let ct=$ct + 1
done
```


advice from here https://github.com/pypa/python-manylinux-demo/blob/master/travis/build-wheels.sh

and https://github.com/pypa/python-manylinux-demo/blob/master/.travis.yml

```
#!/bin/bash
set -e -x

# Install a system package required by our library
yum install -y atlas-devel

# Compile wheels
for PYBIN in /opt/_internal/cpython-3.7.6/bin/ /opt/_internal/cpython-3.8.2/bin/ /opt/_internal/cpython-3.4.10/bin/ /opt/_internal/cpython-3.5.9/bin/ /opt/_internal/cpython-3.6.10/bin/ ; do
    "${PYBIN}/pip" install -r /io/dev-requirements.txt
    "${PYBIN}/pip" wheel /io/ -w wheelhouse/
done

# Bundle external shared libraries into the wheels
for whl in wheelhouse/*.whl; do
    auditwheel repair "$whl" --plat $PLAT -w /io/wheelhouse/
done

# Install packages and test
for PYBIN in /opt/python/*/bin/; do
    "${PYBIN}/pip" install python-manylinux-demo --no-index -f /io/wheelhouse
    (cd "$HOME"; "${PYBIN}/nosetests" pymanylinuxdemo)
done
```


