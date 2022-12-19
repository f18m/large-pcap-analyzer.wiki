# Updating version

Change the OLD_VERSION in NEW_VERSION inside:
* configure.ac
* update the copyright year inside larte-pcap-analyzer.cpp
* update the CHANGELOG file
Then run 'autogen.sh'


# Ubuntu snap release process:

The simpler release process uses Snapcraft/Github integration and requires:
1) create a new release tarball in Github so that the URL:
     https://github.com/f18m/large-pcap-analyzer/archive/NEW_VERSION.tar.gz
   becomes available
2) log into Snapcraft at https://snapcraft.io/large-pcap-analyzer/listing
   go to "Builds" and hit the "Trigger new build" button.

# COPR release process:

1) log into https://copr.fedorainfracloud.org/coprs/f18m/large-pcap-analyzer/builds/
2) hit the new 
