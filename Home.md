How to build: 
https://github.com/BeamMW/beam/wiki/How-to-build


For MacOS, your CMake might not be able to find openssl / boost (required by "pow/equihash.cpp").

- How To specify openssl include directory
use "-DOPENSSL_ROOT_DIR", e.g. "-DOPENSSL_ROOT_DIR=/usr/local/opt/openssl/include"

- To CMake to automatically find boost:
`brew install boost-python`
and probably turn on "-DBoost_DEBUG=ON" for debuging if needed.
