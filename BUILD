load(
    "@com_googlesource_gerrit_bazlets//:gerrit_plugin.bzl",
    "gerrit_plugin",
    "gerrit_plugin_tests",
)

gerrit_plugin(
    name = "avatars-external",
    srcs = glob(["src/main/java/**/*.java"]),
    manifest_entries = [
        "Gerrit-PluginName: avatars-external",
        "Implementation-Title: External Avatar plugin",
        "Implementation-URL: https://gerrit-review.googlesource.com/#/admin/projects/plugins/avatars-external",
        "Gerrit-AvatarProvider: com.googlesource.gerrit.plugins.avatars.external.ExternalUrlAvatarProvider",
    ],
    resources = glob(["src/main/resources/**/*"]),
)

gerrit_plugin_tests(
    name = "avatars-external_tests",
    srcs = glob(["src/test/java/**/*.java"]),
    tags = ["avatars-external"],
    deps = [
        ":avatars-external__plugin_test_deps",
    ],
)

java_library(
    name = "avatars-external__plugin_test_deps",
    testonly = 1,
    visibility = ["//visibility:public"],
    exports = [
        ":avatars-external__plugin",
        "//lib/mockito",
    ],
)
