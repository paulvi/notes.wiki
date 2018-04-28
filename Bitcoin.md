Bitcoin Core		https://bitcoin.org/en/download	https://github.com/bitcoin/bitcoin
Bitcoin Cash		https://download.bitcoinabc.org/		
Bitcoin Classic 
Bitcoin Unlimited
Bitcoin Private 	https://btcprivate.org/	https://github.com/BTCPrivate/bitcoin-private-full-node-wallet

Mess begins
https://bitcore.io/guides/bitcoin/ -> https://github.com/bitpay/bitcoin -> https://bitpay.com/
https://bitcore.io/guides/full-node/ -> npm install -g bitcore


https://bitcoin.org/en/full-node -> sudo apt-add-repository ppa:bitcoin/bitcoin


https://bitcoin.org/en/bitcoin-core/help#documentation ->:
- https://en.bitcoin.it/wiki/Running_Bitcoin

https://github.com/mmgen/mmgen/wiki/Install-Bitcoind - recommend to use offline computer

bitcoin-cli -datadir=regtest -regtest
error: too few parameters (need at least command)

bitcoind -datadir=regtest -regtest -server


bitcoin-cli -datadir=regtest -regtest -rpcwait

https://bitcoin.org/en/developer-examples
https://bitcoin.org/en/developer-reference#remote-procedure-calls-rpcs

https://bitcoin.org/en/developer-examples#testing-applications
Set rpcpassword= in C:\Users\xd\AppData\Roaming\Bitcoin\bitcoin.conf

>bitcoin-cli -datadir=regtest -regtest -rpcwait getblockhash 0
0f9188f13cb7b2c71f2a335e3a4fc328bf5beb436012afca590b1a11466e2206
