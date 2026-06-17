sudo apt update
sudo apt-get install zstd
curl -fsSL https://ollama.com/install.sh | sh
ollama serve

*********************************
ollama pull llama3.2:3b
ollama run llama3.2:3b
**********************************
ollama run gemma4:31b
