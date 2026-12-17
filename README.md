# 📺 Lista de Canais Enigma2 — Cabo

Lista de canais atualizada para **Cabo** em recetores **Enigma2**.

## 🚀 Instalação e Atualização via Telnet / SSH

Executa o comando completo abaixo no terminal da box (PuTTY) para instalar ou atualizar a lista automaticamente:

    wget --no-check-certificate -O /tmp/lista.zip "https://github.com" && unzip -oq /tmp/lista.zip -d /tmp/ && rm -f /etc/enigma2/lamedb /etc/enigma2/*.tv /etc/enigma2/*.radio && mv -f /tmp/Lista-de-Canais-Enigma2-Cabo-main/*.xml /etc/tuxbox/ 2>/dev/null; cp -f /tmp/Lista-de-Canais-Enigma2-Cabo-main/lamedb /tmp/Lista-de-Canais-Enigma2-Cabo-main/bouquets.* /tmp/Lista-de-Canais-Enigma2-Cabo-main/userbouquet.* /tmp/Lista-de-Canais-Enigma2-Cabo-main/blacklist /etc/enigma2/ 2>/dev/null; rm -rf /tmp/lista.zip /tmp/Lista-de-Canais-Enigma2-Cabo-main && wget -qO - "http://127.0.0"
