## Using the Bootstrap Databases 

### Classic Bootstrap
Even `Fast Sync` - the process of downloading a state trie snapshot from the peer network - can take considerable time, anywhere from about seven hours to a few days depending on the network state, the quality of the network connection and the hardware used to store the data. 

In order to shorten the time needed to get a mantis client up to date with the most recent block in the network we provide a bootstrap zip file containing a mantis database pre loaded with a recent version of the chain. 

Download the [mantis-boot-classic-latest.zip](https://s3-eu-west-1.amazonaws.com/iohk.mantis.bootstrap/mantis-boot-classic-latest.zip) classic bootstrap database and generate a checksum for this file using 

`sha512sum mantis-boot-classic-latest.zip`

OR on Windows

`CertUtil -hashfile mantis-boot-classic-latest.zip SHA512` 

OR on MacOS

`shasum -a 512 mantis-boot-classic-latest.zip`

The result should read 

`a2f4a053be4c3e962372f9a5647e8f9c6b6c1f426bfb46a82ee2ea8d207f7c5e6860a90a318df64a8af0ae7af6724c4c7e21197e415944d907d8d0099a49958b  mantis-boot-classic-latest.zip`

On Linux unzip this to the datadir folder. Assuming the default `$HOME/.mantis/leveldb`, first REMOVE all the existing files in the 'leveldb' folder, then ... 
```
cd ~/.mantis/leveldb
unzip ~/mantis-boot-classic-latest.zip
```

On MacOS use `tar xzvf mantis-boot-classic-latest.zip`

On Windows extract the files by right clicking on the zip file and using `Extract All...`

This should database snapshot create files in the folder `~/.mantis/leveldb`.

Start the client (using `bin/mantis` or `bin\mantis.bat` on Windows) and the client will begin to process transactions and blocks at the point the database snapshot was taken reducing the time needed to sync to the most recent block to an hour rather than eight hours ... 
