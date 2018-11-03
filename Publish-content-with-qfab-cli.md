### How to publish content to an existing library using the qfab-cli tool
Download qfab-cli and the supporting scripts: 

http://www.eluv.io/dl/mac/qfab_cli.tgz
http://www.eluv.io/dl/scripts-ondemand.tgz

Unzip the tools. Locate the library id and the contract address for a sample content object in the library.

Example usage to publish a video "news.mp4" to the library with id ilib6bPNxKquEsYEmDtDdykqTY and content object contract 0x648993d3ef21edad216dbab1437cc941dfa34e23 :

```
qfab_cli submit video --library ilib6bPNxKquEsYEmDtDdykqTY --name "Sample News" --library --description "Demonstration only" --source ~/Desktop/MEDIA/ADS/news.mp4" --image ~/Desktop/news-image.png --scriptsdir ./ondemand  --type avmaster2000.imf --caddr 0x648993d3ef21edad216dbab1437cc941dfa34e23  --url http://q1.contentfabric.io 
``` 