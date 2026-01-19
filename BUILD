load("@rules_python//python:defs.bzl", "py_library")
load("@rules_python//python:pip.bzl", "compile_pip_requirements")

compile_pip_requirements(
    name = "requirements",
    src = "requirements.in",
    generate_hashes = True,
    requirements_txt = "requirements.txt",
)

py_library(
    name = "tfds",
    deps = [
        "@tfds_pip_deps//tensorflow_datasets",
    ],
)
