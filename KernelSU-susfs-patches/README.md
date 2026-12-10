# KernelSU-Next SUSFS patches

The KernelSU-Next submodule stays pinned to the official repository
(https://github.com/KernelSU-Next/KernelSU-Next, tag v1.1.1). The SUSFS
changes on the KernelSU side are kept here as ordinary patch files so the
kernel repo never points at a personal fork.

Apply them to the submodule before building:

    cd KernelSU-Next
    git am ../KernelSU-susfs-patches/*.patch

Or without git history:

    cd KernelSU-Next
    git apply ../KernelSU-susfs-patches/*.patch

Each patch corresponds to one file, in the same order as the commits on the
KernelSU-Next fork branch `susfs-wayne`.
