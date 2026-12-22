LIB=GraphicChipsEngine
NINJA=-DCMAKE_MAKE_PROGRAM=$(shell which ninja)
COMPILER=-DCMAKE_C_COMPILER=$(shell which gcc)
CUDA=-DCMAKE_CUDA_COMPILER=/usr/local/cuda-12.8/bin/nvcc
CONFIG=cmake --preset=vcpkg
BUILD=cmake --build build

all:	${LIB}
	${BUILD}

${LIB}:
	${CONFIG} ${CUDA} ${NINJA} ${COMPILER}

rm:
	rm -r build