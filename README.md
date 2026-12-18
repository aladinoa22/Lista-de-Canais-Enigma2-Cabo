# 📺 Lista de Canais Enigma2 — Cabo

Lista de canais atualizada para **Cabo** em recetores **Enigma2**.

## 🚀 Instalação e Atualização via Telnet / SSH

Executa o comando completo abaixo no terminal da box (PuTTY) para instalar ou atualizar a lista automaticamente:

 LINK=$(printf "%s://%s/%s/%s/%s" "https" "github.com" "aladinoa22" "Lista-de-Canais-Enigma2-Cabo" "archive/refs/heads/main.zip")
DIR="/tmp/Lista-de-Canais-Enigma2-Cabo-main"

wget --no-check-certificate -O /tmp/lista.zip "$LINK" && \
unzip -oq /tmp/lista.zip -d /tmp/ && \
rm -f /etc/enigma2/lamedb /etc/enigma2/*.tv /etc/enigma2/*.radio && \
cp -f "$DIR"/*.xml /etc/tuxbox/ 2>/dev/null; \
cp -f "$DIR"/lamedb "$DIR"/bouquets.* "$DIR"/userbouquet.* "$DIR"/blacklist /etc/enigma2/ 2>/dev/null; \
rm -rf /tmp/lista.zip "$DIR" && \
reboot
