**NOTE: remember to create the appropriate `git tag` when releasing.**

# OSX

use `pyenv`

https://www.chrisjmendez.com/2017/08/03/installing-multiple-versions-of-python-on-your-mac-using-homebrew/


install multiply python versions

```
for x in 3.6.12 3.7.12 3.8.12 3.9.8; do
  pyenv install -v  $x 
done
```

then it's straightforward to change python versions

```
eval "$(pyenv init -)"
pyenv global 3.5.2
pyenv local 3.5.2
```

then build the wheel as usual and upload.

for example:

```
myversions=3.9.1
myversions=`pyenv versions | grep 3`
for py in $myversions; do
#  rm -r -f ~/Downloads/temp # careful!!
  mkdir ~/Downloads/temp
  cd ~/Downloads/temp
  mkdir ANTsPy$py
  cd ANTsPy$py
  git clone https://github.com/ANTsX/ANTsPy.git
  cd ANTsPy
  pyenv local  $py
  python3 -m pip install --upgrade pip
  python3 -m pip install twine
  python3 -m pip install wheel cmake twine
  python3 setup.py bdist_wheel
  python3 -m twine upload -u USERNAME -p PASSW dist/*
  cd
done
```

# LINUX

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

```
wget https://github.com/Kitware/CMake/archive/v3.10.3.zip
docker cp  v3.10.3.zip 97075fc69b16:/
```

then follow https://cmake.org/install/ ie cd into cmake source directory and:

```
unzip v3.10.3.zip
cd CMake-3.10.3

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

see `cat ~/.pypirc `

```
yum install gcc libffi-devel python-devel openssl-devel

yum install libpng-devel

export TWINE_USERNAME=__token__
# also export your unique API token
export TWINE_PASSWORD=pypi-FIXMEOTHERSTUFFHERE
ct=100
PLAT=manylinux1_x86_64
for PYBIN in /opt/python/cp*/bin/python3 ; do
  ${PYBIN} -m pip install --upgrade pip
  ${PYBIN} -m pip install twine cryptography==2.9.1
  mkdir build${ct}
  cd build${ct}
  git clone https://github.com/ANTsX/ANTsPy.git
  cd ANTsPy
  ${PYBIN} setup.py install
  ${PYBIN} setup.py sdist bdist_wheel
  auditwheel repair dist/*whl --plat $PLAT
  ${PYBIN} -m twine upload wheelhouse/*
  ${PYBIN} -m twine upload dist/*tar.gz
  cd /
  let ct=$ct+1
done
```


advice from here https://github.com/pypa/python-manylinux-demo/blob/master/travis/build-wheels.sh

and https://github.com/pypa/python-manylinux-demo/blob/master/.travis.yml
