Welcome to the sylkie wiki!

# Building

It is recommended that `sylkie` is build with json and seccomp support.
A few examples of the installation of these dependencies are listed below.

## Dependencies

### Ubuntu

```
# apt-get install libjson-c-dev libseccomp-dev cmake3
```

### Arch Linux

```
# pacman -S json-c libseccomp
```

### Gentoo

```
# emerge --ask json-c libseccomp
```

## Build Options

|Option          |Description                           |Default|
|----------------|--------------------------------------|-------|
|ENABLE\_JSON    |Build sylkie with json support        |ON     |
|ENABLE\_SECCOMP |Build sylkie with seccomp support     |ON     |
|BUILD\_DOCS     |Build sylkie doxygen docs             |OFF    |
|BUILD\_TESTS    |Build the test suite (requires gtest) |OFF    |

## Build Types

|Type          |Description                    |
|--------------|-------------------------------|
|Release       |Standard release build         |
|Debug         |Standard build with debug info |
|ASAN          |Address sanitized build        |


Build types can be defined with `-DCMAKE_BUILD_TYPE=<build type>`. For
example the following would configure an address sanitized build.

```
mkdir build
cd ./build
cmake -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=ASAN ..
make
sudo make install
```

# Advanced Usage

# FAQ

## Why write this?

Learning is fun. I didn't know much about The ND protocol so I read
[RFC 4861](https://tools.ietf.org/html/rfc4861) and this seemed like
a good way to learn by practice.

## How can I protect my IPv6 network from common address spoofing attacks?

[RFC 3971](https://tools.ietf.org/html/rfc3971)
