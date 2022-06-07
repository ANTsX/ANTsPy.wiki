**NOTE: remember to create the appropriate `git tag` when releasing.**

# OSX

use `pyenv`

https://www.chrisjmendez.com/2017/08/03/installing-multiple-versions-of-python-on-your-mac-using-homebrew/


install multiply python versions

```bash
for x in 3.6.12 3.7.12 3.8.12 3.9.8; do
  pyenv install -v  $x 
done
```

then it's straightforward to change python versions

```bash
eval "$(pyenv init -)"
pyenv global 3.5.2
pyenv local 3.5.2
```

then build the wheel as usual and upload.

for example run this script:

```bash
#!/bin/bash
py=$1
pyenv virtualenv $py pyenv${py}
source ~/.pyenv/versions/pyenv${py}/bin/activate
python3 --version
mkdir ANTsPy${py}
cd ANTsPy${py}
git clone https://github.com/ANTsX/ANTsPy.git
cd ANTsPy
python3 -m pip install --upgrade pip
python3 -m pip install twine 
python3 -m pip install wheel cmake twine
python3 setup.py bdist_wheel
python3 -m twine upload -u USERNAME -p PASSWORD dist/*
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

docker run -it --rm quay.io/pypa/manylinux_2_24_x86_64 /bin/bash

or

docker run -it --rm quay.io/pypa/manylinux1_x86_64 /bin/bash

use `docker ps` to find name of container

use `docker cp ` to copy cmake to container


## ANTsPy

clone it 

```bash
git clone https://github.com/ANTsX/ANTsPy.git
```

## build wheels for various platforms

see `cat ~/.pypirc `

```bash
pyguys="/opt/python/cp310-cp310/bin/python3  /opt/python/cp37-cp37m/bin/python3  /opt/python/cp39-cp39/bin/python3
/opt/python/cp36-cp36m/bin/python3   /opt/python/cp38-cp38/bin/python3"

git clone https://github.com/glennrp/libpng.git libpng
cd libpng
./configure --enable-maintainer-mode 
make 
make install
cd ..

PLAT=manylinux_2_24_x86_64

export TWINE_USERNAME=__token__
# also export your unique API token
export TWINE_PASSWORD=pypi-FIXMEOTHERSTUFFHERE
ct=100
for PYBIN in /opt/python/cp*/bin/python3 ; do
  ${PYBIN} -m pip install --upgrade pip
  ${PYBIN} -m pip install twine cryptography==2.9.1 cmake
  mkdir build${ct}
  cd build${ct}
  git clone https://github.com/ANTsX/ANTsPy.git
  cd ANTsPy
  ${PYBIN} setup.py install
  find build/ -name "*.so"|xargs strip
  ${PYBIN} setup.py sdist bdist_wheel doctor-wheel
  auditwheel repair dist/*whl --plat $PLAT
  /opt/_internal/cpython-3.${XX}*/bin/doctor-wheel wheelhouse/*whl
  ${PYBIN} -m twine upload wheelhouse/*
  ${PYBIN} -m twine upload dist/*tar.gz
  cd /
  let ct=$ct+1
done
```


advice from here https://github.com/pypa/python-manylinux-demo/blob/master/travis/build-wheels.sh

and https://github.com/pypa/python-manylinux-demo/blob/master/.travis.yml


## use clang


```bash
export TWINE_USERNAME=FIXME
export TWINE_PASSWORD=FIXME
PLAT=manylinux_2_24_x86_64
apt-get update
apt-get upgrade -y
apt-get install wget

apt-get update
apt-get install -y software-properties-common
apt-get install -y apt-transport-https

wget -O - https://apt.llvm.org/llvm-snapshot.gpg.key | apt-key add -
apt-add-repository "deb http://apt.llvm.org/stretch/ llvm-toolchain-stretch main"

apt-get update
apt-get upgrade -y
apt-get install --allow-unauthenticated -y clang clang-format clang-tidy
update-alternatives --install /usr/bin/cc cc /usr/bin/clang 90
update-alternatives --install /usr/bin/c++ c++ /usr/bin/clang++ 90
update-alternatives --install /usr/bin/cpp cpp /usr/bin/clang++ 90

git clone https://github.com/glennrp/libpng.git libpng
cd libpng
./configure --enable-maintainer-mode 
make 
make install
cd ..

ct=100
for XX in 9 8 7 ; do
  cd /
  PYBIN=`ls /opt/python/cp3${XX}-cp3${XX}*/bin/python3`
  ${PYBIN} -m pip install --upgrade pip
  ${PYBIN} -m pip install twine cryptography==2.9.1
  ${PYBIN} -m pip install cmake  doctor-wheel
  mkdir build${ct}
  cd build${ct}
  git clone https://github.com/ANTsX/ANTsPy.git
  cd ANTsPy
  ${PYBIN} setup.py install
  find build/ -name "*.so"|xargs strip
  ${PYBIN} setup.py sdist bdist_wheel
  auditwheel repair dist/*whl --plat $PLAT
  ${PYBIN} -m twine upload wheelhouse/*
  ${PYBIN} -m twine upload dist/*tar.gz
  cd /
  let ct=$ct+1
done

```


## CENTOS builds


```bash
export TWINE_USERNAME=FIXME
export TWINE_PASSWORD=FIXME

PLAT=manylinux2014_x86_64

git clone https://github.com/glennrp/libpng.git libpng
cd libpng
./configure --enable-maintainer-mode
make
make install
cd ..

ct=101
for XX in 6 9 8 7 ; do
  cd /
  PYBIN=`ls /opt/python/cp3${XX}-cp3${XX}*/bin/python3`
  ${PYBIN} -m pip install --upgrade pip
  ${PYBIN} -m pip install twine cryptography==2.9.1
  ${PYBIN} -m pip install cmake  doctor-wheel
  mkdir build${ct}
  cd build${ct}
  git clone https://github.com/ANTsX/ANTsPy.git
  cd ANTsPy
  ${PYBIN} -m pip install .
  find build/ -name "*.so"|xargs strip
  ${PYBIN} setup.py sdist bdist_wheel
  auditwheel repair dist/*whl --plat $PLAT
  ${PYBIN} -m twine upload wheelhouse/*
  if [[ $ct -eq 100 ]] ; then
    ${PYBIN} -m twine upload dist/*tar.gz
  fi
  cd /
  let ct=$ct+1
done
```




## CENTOS builds: manylinux1_x86_64


```bash
export TWINE_USERNAME=FIXME
export TWINE_PASSWORD=FIXME

PLAT=manylinux1_x86_64

git clone https://github.com/glennrp/libpng.git libpng
cd libpng
./configure --enable-maintainer-mode
make
make install
cd ..

yum -y install libffi-devel

ct=100
for XX in 9 8 7 6 ; do
  cd /
  PYBIN=`ls /opt/python/cp3${XX}-cp3${XX}*/bin/python3`
  ${PYBIN} -m pip install --upgrade pip
  ${PYBIN} -m pip install twine cryptography==2.9.1
  ${PYBIN} -m pip install cmake  doctor-wheel
  mkdir build${ct}
  cd build${ct}
  git clone https://github.com/ANTsX/ANTsPy.git
  cd ANTsPy
  ${PYBIN} -m pip install .
  ${PYBIN} setup.py sdist bdist_wheel
  auditwheel repair dist/*whl --plat $PLAT
  ${PYBIN} -m twine upload wheelhouse/*
  if [[ $ct -eq 100 ]] ; then
    ${PYBIN} -m twine upload dist/*tar.gz
  fi
  cd /
  let ct=$ct+1
done
```


## ubuntu manylinux (supposed to be futureproof)

```sh
#
# manylinux_2_24_x86_64
# docker run -it --rm quay.io/pypa/manylinux_2_24_x86_64 /bin/bash
#
git clone https://github.com/glennrp/libpng.git libpng
cd libpng
./configure --enable-maintainer-mode
make
make install
cd ..

ct=100
for XX in  9 8 7 6 ; do
  cd /
  PYBIN=`ls /opt/python/cp3${XX}-cp3${XX}*/bin/python3`
  ${PYBIN} -m pip install --upgrade pip
  ${PYBIN} -m pip install twine cryptography==2.9.1
  ${PYBIN} -m pip install cmake  doctor-wheel
  ${PYBIN} -m pip install scipy numpy
  mkdir build${ct}
  cd build${ct}
  git clone https://github.com/ANTsX/ANTsPy.git
  cd ANTsPy
  ${PYBIN} -m pip install .
  find build/ -name "*.so"|xargs strip
  ${PYBIN} setup.py sdist bdist_wheel
  auditwheel repair dist/*whl
  ${PYBIN} -m twine upload wheelhouse/*
  if [[ $ct -eq 100 ]] ; then
    ${PYBIN} -m twine upload dist/*tar.gz
  fi
  cd /
  let ct=$ct+1
done
```
