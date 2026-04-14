damo266d.aar is a plugin of VCAT(https://github.com/Video-Codec-Acid-Test-VCAT/vcat-d.git) for benchmarking the performance of damo266d decoder.
You can follow the build instructions of VCAT to integrate damo266d into VCAT with an additional patch
1. cd vcat-d directory
2. copy damo266d.aar to decoder-plugins/ directory, if it doesn't exist, create one
3. apply patch 0001-allow-to-choose-sw-decoders-other-than-vvdec-dav1d.patch
4. ./gradlew :app:assembleRelease

