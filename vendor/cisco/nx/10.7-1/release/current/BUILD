# YANG Models
# Export YANG files for DTX model generation

filegroup(
    name = "yang_files",
    srcs = glob(["*.yang"]),
    visibility = ["//visibility:public"],
)

# Individual YANG files for selective dependency
exports_files(glob(["*.yang"]), visibility = ["//visibility:public"])
