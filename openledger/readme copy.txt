1-bash:
python3 -m venv .env && source .env/bin/activate && python -m pip install -r requirements.txt

2-software architucture:
openledger/
│
├──holder.py #user responsibility
├──chain.py #chain responsibility
├──ledger.json # the ledger of integirty
└──user generated json files (a wallet or transaction)

how it works:
1-you run the holder.py independently. use it to 
a-genererate a key pair crypto
b-scan the balance of any public key 
c-math out a hashed trancation json to feed chain.py whom maintains the ledger

2-you run the chain.py and feed it the transaction json 
hint:check a commented output for the first wallet of 50btc