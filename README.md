# README

## protobuf
Follow instructions from `ProtoBuf_readme.txt`:

Linux: to build and run C++ application under Linux the following software is required: Protobuf for Linux library
To install the above run the following commands:
    apt-get install protobuf-compiler

"Protobuf for Linux" library installation details are here: https://protobuf.dev/installation/)

To generate C++ proto file for Linux, goto "source" directory and run:
    protoc --proto_path=./proto --experimental_allow_proto3_optional --cpp_out=./cppclient/client/protobufUnix proto/*.proto

## libbid 
install `libbid.so` in IBJts/source/cppclient/client/lib

```
wget http://www.netlib.org/misc/intel/IntelRDFPMathLib20U2.tar.gz
tar xzf IntelRDFPMathLib20U2.tar.gz
cd IntelRDFPMathLib20U2/LIBRARY
```

Follow instructions from `Intel_lib_build.txt`:

=========================================================================================
HoW to build Intel Decimal Floating Point Library under Linux (shared object - libbid.so)
=========================================================================================

1) Extract [Intel Decimal Floating Point Library] (https://www.intel.com/content/www/us/en/developer/articles/tool/intel-decimal-floating-point-math-library.html) 
to some directory

2) In IntelRDFPMathLib20U2/LIBRARY modify "makefile":
a)
Line 370:
change
BID_LIB = $(LIB_DIR)/libbid.$A
to
BID_LIB = $(LIB_DIR)/libbid.so

b)
Line 377:
change
	$(AR_CMD) $(AR_OUT)$@ $^
to
	gcc -o $@ $^ -shared

c) 
Line 112:
change
_CFLAGS_OPT := 
to
_CFLAGS_OPT := -fPIC


2) In IntelRDFPMathLib20U2/LIBRARY execute the following commands:
make CC=gcc CALL_BY_REF=0 GLOBAL_RND=0 GLOBAL_FLAGS=0 UNCHANGED_BINARY_FLAGS=0
rm *.o

Note: in the sample above all build flags are set to 0. See IntelRDFPMathLib20U2/README for details.

3EPosixClientSocketPlatform.cpp
) As result there is libbid.so library generated. You can use it with TestCppClient.

## Make & Run
```
cd IBJts
mkdir build
cd build
cmake ..
make -j
./bin/TestCppClient
```



