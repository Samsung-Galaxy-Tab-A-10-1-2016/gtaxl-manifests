# Manifest for building LineageOS 20.0 for gtaxlwifi, gtaxllte, gtanotexlwifi, and gtanotexllte

`gtaxlwifi` is the codename for the WiFi-only variant of the Samsung Galaxy Tab A 10.1" (2016), with model SM-T580.

`gtaxllte` is the codename for the LTE variant of the Samsung Galaxy Tab A 10.1" (2016), with model SM-T585, and also with SM-T585N0, SM-T585C, and SM-T587 for Korea, China, and Turkey respectively.

`gtanotexlwifi` is the codename for the WiFi-only variant of the Samsung Galaxy Tab A 10.1" (2016) **with S-Pen**, with model SM-P580, and also with SM-P583 for China.

`gtanotexllte` is the codename for the LTE variant of the Samsung Galaxy Tab A 10.1" (2016) **with S-Pen**, with models SM-P585, SM-P585M, SM-P585Y, SM-P585N0, SM-P587, and SM-P588C.

Some extremely basic instructions:

These instructions assume that you have a good Linux build environment prepared with all prerequisite dependencies installed. If not, you should be able to find out how to prepare a build environment, and what dependencies you should have installed for your specific Linux distribution, by searching elsewhere.

1. Make a new directory for LineageOS 20.0 sources and enter it:
```
mkdir lineage-20.0
cd lineage-20.0
```

2. Initialize repo in this directory with Lineage's android.git repository:
```
repo init -u https://github.com/LineageOS/android.git -b lineage-20.0 --git-lfs
```

3. Clone this repository to .repo/local_manifests for the manifest, gtaxl.xml, containing the repositories needed to build for these devices:
```
git clone https://github.com/K9100ii/gtaxl-manifests.git -b lineage-20.0 .repo/local_manifests
```

4. Sync all of the repositories in manifests (including LineageOS manifests):
```
repo sync --force-sync --no-tags --no-clone-bundle -c
```

5. Forks from LineageOS repositories will become out-of-date from new changes since I (@K9100ii) have moved on from LineageOS 20.0 completely, and won't be updating them anymore. Before building, you'll need to go through gtaxl.xml, and, for forks that have remove-project lines with names starting with "LineageOS/", update (rebase) them from upstream repositories. For example, for frameworks/base (note that the second and third commands only need to be ran once per repository):
```
cd frameworks/base
git remote add lineage https://github.com/LineageOS/android_frameworks_base
git config pull.rebase true
git pull lineage lineage-20.0
cd ../..
```

6. Finally, build as you would like. For example, for an unsigned, recovery-installable, package for gtaxlwifi, use the following commands:
```
. build/envsetup.sh
lunch lineage_gtaxlwifi-userdebug
mka otapackage
```

7. For building signed builds with your own release-keys, Lineage's wiki page here should have all of the information that you should need: https://wiki.lineageos.org/signing_builds
