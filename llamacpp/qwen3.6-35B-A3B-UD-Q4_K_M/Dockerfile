FROM rocm/dev-ubuntu-24.04:10.2.0-full

ARG LLAMA_CPP_VERSION=v1.1.0

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    cmake \
    git \
    libcurl4-openssl-dev \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /src

RUN git clone \
    --depth 1 \
    --branch ${LLAMA_CPP_VERSION} \
    https://github.com/ggml-org/llama.cpp.git \
    llama.cpp \
    && test "$(git -C llama.cpp rev-parse --short=7 HEAD)" = "1715275"

WORKDIR /src/llama.cpp

RUN HIPCXX="$(hipconfig -l)/clang" \
    HIP_PATH="$(hipconfig -R)" \
    cmake -S . -B build \
      -DGGML_HIP=ON \
      -DGPU_TARGETS=gfx1100 \
      -DCMAKE_BUILD_TYPE=Release \
      -DLLAMA_CURL=ON \
      -DLLAMA_BUILD_SERVER=ON \
      -DLLAMA_BUILD_TESTS=OFF \
      -DLLAMA_BUILD_EXAMPLES=OFF \
    && cmake --build build \
      --parallel 8 \
    && cmake --install build --prefix /opt/llama.cpp

ENV PATH="/opt/llama.cpp/bin:${PATH}"
ENV LD_LIBRARY_PATH="/opt/llama.cpp/lib"

ENTRYPOINT ["llama-server"]

WORKDIR /workspace
