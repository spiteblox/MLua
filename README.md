# MLua

Every push to `main` that changes `mlua.zip` builds `mlua-sys` with vendored Lua
5.4 and publishes the packaged Rust crate as a `mlua-sys-package` workflow
artifact. You can also start the build manually from the Actions tab. Download
the artifact from the completed workflow run.