Provisioning an Offline-PrivateGPT as RAG-powered application has become easy in nowadays. The following recipe uses langchain-rag from Ollama, see https://github.com/ollama/ollama/tree/main/examples/langchain-python-rag-privategpt.


First, install Photon OS on WSL2: https://github.com/dcasota/photonos-scripts/wiki/Photon-OS-on-WSL2

Login to Photon OS on WSL2.
```
# change here
$ROOTLESS_USER="dcaso"
$distroname="Ph5"
wsl -d $distroname -u $ROOTLESS_USER -e /bin/bash
```

Configure langchain-python-rag-privategpt.
```
cd $HOME
sudo tdnf install python3-devel git
git clone https://github.com/ollama/ollama.git
cd ~/ollama/examples/langchain-python-rag-privategpt
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip3 install pyproject.toml
pip3 install chroma-hnswlib
pip3 install pybind
pip install -r requirements.txt

ollama pull llama2-uncensored
```

Create the `source_documents` directory, store all your PDF documents in it and run `ingest.py`.
```
mkdir source_documents
cd source_documents

# download all PDF documents
curl https://www.ensi.ch/de/wp-content/uploads/sites/2/2021/10/ENSI-G23_D_Ausgabe_2021-10.pdf -o ENSI-G23_D_Ausgabe_2021-10.pdf

cd ..
python ingest.py
```

That's all. Now start `python privateGPT.py`.


![image](https://github.com/dcasota/ollama-scripts/assets/14890243/7e5e65df-14da-4b44-8b28-3b8923fbf616)


