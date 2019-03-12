## Getting Started with the APIs
To start using the content fabric, we suggest reading over the following:

- JavsScript library documentation: https://eluv-io.github.io/elv-client-js/ElvClient.html
- JavaScript library: https://github.com/eluv-io/elv-client-js

- The [Developer's Guide](https://github.com/eluv-io/calhacks/wiki/Developer-Guide) for an architectural overview of the fabric and blockchain APIs.
- Surveying the Comprehensive REST API docs for the Content Fabric:
[http://eluv.io/api](http://eluv.io/api)
- Download the [Eluvio Continnuum Application](http://www.eluv.io/dl/Continuum_v0.046.zip) to get a taste for what an application do with the fabric.
- Review the [Eluvio Client JS README](https://github.com/eluv-io/elv-client-js/blob/master/README.md) and code, an implementation of all client side APIs in JavaScript
- Read How to Publish Content to the Fabric with qfab-cli
- Review the [Sample Applications](https://github.com/eluv-io/Samples) in the Samples repo and the [Eluvio Fabric Browser](https://github.com/eluv-io/elv-fabric-browser) for references.
- Finally, if you would like to create custom bitcode, review the [README in the Bitcode repio](https://github.com/eluv-io/content-bitcode/blob/master/README.md) and be sure to download the Docker container with the toolkit to build and deploy bitcode to the test fabric.



## Command line `qfab_cli`

Download
- Mac: www.eluv.io/dl/mac/qfab-mac.tgz
- Linux: www.eluv.io/dl/linux/qfab-installer.sh

Retrieve the Ethereum from a wallet file

```
./qfab_cli eth decrypt --keyfile /mydata/keystore/UTC--2019-03-08T04-13-37.524830869Z--a576095d1a8a7f2575f1022852fec8a107c7c809 --password test -o-
```

Publish a simple audio content object

```
./qfab_cli files upload --library ilibmYiLCtFumEbkx2sfiDJYpUXYrzh /mydata/Safari_Sunset_Rhythm_Scott_background_vocals_MP3.mp3
```

To play the media:
```
http://q.contentfabric.io/q/hq__QmULYiKL5t6cbVfppk36gUpXC2LA6tpnZat5fBjgivYiTT/files/Safari_Sunset_Rhythm_Scott_background_vocals_MP3.mp3
```

