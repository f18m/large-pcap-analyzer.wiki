# Updating version

* run ./update_version.sh
* update the copyright year inside large-pcap-analyzer.cpp
* update the CHANGELOG file
* run 'autogen.sh'
* in github: hit the "draft new release" button and release a git tag + github release

# Ubuntu snap release process:

The simpler release process uses Snapcraft/Github integration and requires:
1) create a new release tarball in Github so that the URL:
     https://github.com/f18m/large-pcap-analyzer/archive/NEW_VERSION.tar.gz
   becomes available
2) log into Snapcraft at https://snapcraft.io/large-pcap-analyzer/listing; then go to "Builds" and hit the "Trigger new build" button.
3) once the builds are done, go to the "Releases" page and drag-drop the <NEW-VERSION> row from the "Revisions available to release" to the "Releases available to install"

# COPR release process:

1) log into https://copr.fedorainfracloud.org/coprs/f18m/large-pcap-analyzer/builds/
2) hit the "Rebuild" button netxt to the "large-pcap-analyzer" Package
