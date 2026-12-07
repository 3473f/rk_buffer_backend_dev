ARG ROS_DISTRO=lyrical
FROM ros:${ROS_DISTRO}-ros-base

ARG USERNAME=ros
ARG USER_UID=1000
ARG USER_GID=${USER_UID}

ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8

RUN apt-get update && apt-get install -y --no-install-recommends \
        bash-completion \
        build-essential \
        ccache \
        clang-format \
        clang-tidy \
        cmake \
        gdb \
        git \
        less \
        lld \
        ninja-build \
        openssh-client \
        python3-colcon-common-extensions \
        python3-colcon-mixin \
        python3-pip \
        python3-pytest \
        ros-dev-tools \
        sudo \
        unzip \
        wget \
    && rm -rf /var/lib/apt/lists/*

# RGA, NPU and MPP libraries
ARG RADXA_REPO=https://radxa-repo.github.io
RUN set -eux; mkdir /tmp/debs; cd /tmp/debs; \
    fetch() { curl -fsSL -O "${RADXA_REPO}/$1"; echo "$2  $(basename "$1")" | sha256sum -c -; }; \
    fetch rk3588-bookworm/pool/main/libr/librga/librga2_2.2.0-1_arm64.deb ca4f18666f6c5d5290c7e41e5901350ecf76530f24364e37b81fa6be4ab5f344; \
    fetch rk3588-bookworm/pool/main/libr/librga/librga-dev_2.2.0-1_arm64.deb 49885e2423bff2cdcfd319c0e76259e46d6d13e3d26c057cf988653600a4043d; \
    fetch rk3588-bookworm/pool/main/m/mpp/librockchip-mpp1_1.5.0-1_arm64.deb 6a00cd23eb8ac59bc0e338ad0f88d61757a16c95d183b2983c86535e2a0fd378; \
    fetch rk3588-bookworm/pool/main/m/mpp/librockchip-mpp-dev_1.5.0-1_arm64.deb f0edadc4a295cbf7e08fd9f46bea5954d4a129e0efe309ebb3e7f1f267c861c0; \
    fetch bookworm/pool/main/r/rknn2/rknpu2-rk3588_2.3.0-1_arm64.deb 73b370244e00d6a0266e328d2fd832ea14cc2afc2d0670a0a31fefa1c75dc541; \
    apt-get update; apt-get install -y --no-install-recommends ./*.deb; \
    cd /; rm -rf /tmp/debs /var/lib/apt/lists/*

# Pre-install all rosdep dependencies of the workspace
COPY --parents src/**/package.xml /tmp/deps/
RUN apt-get update \
    && (rosdep init 2>/dev/null || true) \
    && rosdep update --rosdistro "${ROS_DISTRO}" \
    && rosdep install --rosdistro "${ROS_DISTRO}" --from-paths /tmp/deps/src \
         --ignore-src --default-yes --as-root apt:true \
    && rm -rf /tmp/deps /var/lib/apt/lists/*

# Non-root user matching the host UID/GID
RUN set -eux; \
    if getent passwd "${USER_UID}" >/dev/null; then \
        old_user="$(getent passwd "${USER_UID}" | cut -d: -f1)"; \
        old_group="$(getent group "${USER_GID}" | cut -d: -f1 || true)"; \
        if [ -n "${old_group}" ] && [ "${old_group}" != "${USERNAME}" ]; then groupmod -n "${USERNAME}" "${old_group}"; fi; \
        if [ "${old_user}" != "${USERNAME}" ]; then usermod -l "${USERNAME}" -d "/home/${USERNAME}" -m "${old_user}"; fi; \
    else \
        getent group "${USER_GID}" >/dev/null || groupadd --gid "${USER_GID}" "${USERNAME}"; \
        useradd --uid "${USER_UID}" --gid "${USER_GID}" -m -s /bin/bash "${USERNAME}"; \
    fi; \
    usermod -s /bin/bash -aG video "${USERNAME}"; \
    echo "${USERNAME} ALL=(root) NOPASSWD:ALL" > "/etc/sudoers.d/${USERNAME}"; \
    chmod 0440 "/etc/sudoers.d/${USERNAME}"

USER ${USERNAME}
WORKDIR /home/${USERNAME}

RUN rosdep update --rosdistro "${ROS_DISTRO}" \
    && colcon mixin add default \
         https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml \
    && colcon mixin update default \
    && mkdir -p "/home/${USERNAME}/.ccache" \
    && { \
        echo "source /opt/ros/${ROS_DISTRO}/setup.bash"; \
        echo "[ -f \${ROS_WS}/install/setup.bash ] && source \${ROS_WS}/install/setup.bash"; \
        echo "source /usr/share/colcon_argcomplete/hook/colcon-argcomplete.bash"; \
        echo "export CCACHE_DIR=\$HOME/.ccache"; \
        echo "export CMAKE_C_COMPILER_LAUNCHER=ccache CMAKE_CXX_COMPILER_LAUNCHER=ccache CMAKE_CUDA_COMPILER_LAUNCHER=ccache"; \
       } >> "/home/${USERNAME}/.bashrc"

ENV ROS_DISTRO=${ROS_DISTRO} \
    ROS_WS=/ros2_ws
CMD ["bash"]
