## Impressora
### 1.  Limpar fila
**Etapas**

> 1️⃣ `Stop-Service -Name Spooler -Force `
> Parao serviço de impressão
> 2️⃣ `Remove-Item "$spoolFolder\*" -Force -Recurse -ErrorAction SilentlyContinue `
> Limpa a fila de impressão
> 3️⃣ `Start-Service -Name Spooler `
> Inicia novamente o serviço de impressão

### 2.  PDF de teste
> Baixa e abre no visualizador padrão de pdf para fazer a impressão.

## Rede
### Reiniciar conexão
**Etapas**

> 1️⃣ `ipconfig /release`
> Libera o endereço IP atual obtido do servidor DHCP.
> O computador “abre mão” do IP atual.
> Basicamente, desconecta da rede lógica.

> 2️⃣ `ipconfig /renew`
> Solicita um novo endereço IP ao servidor DHCP.
> O Windows tenta pegar um IP novo.
> Corrige problemas de conflito de IP ou perda de endereço.

> 3️⃣ `arp -d *`
> Apaga toda a tabela ARP (Address Resolution Protocol).
> A tabela ARP guarda os endereços MAC correspondentes aos IPs locais.
> Limpar essa tabela força o Windows a redescobrir os dispositivos na rede.

> 4️⃣ `nbtstat -R`
> Limpa e recarrega a tabela de nomes NetBIOS.
> Remove todos os nomes NetBIOS armazenados em cache.
> Depois, carrega novamente os nomes de servidores WINS, se existirem.

> 5️⃣ `nbtstat -RR`
> Reanuncia o nome NetBIOS do computador.
> Envia novamente ao servidor WINS (se houver) o nome do seu PC na rede.
> Útil em redes locais antigas (Windows SMB, compartilhamentos etc).

> 6️⃣ `ipconfig /flushdns`
> Limpa o cache DNS do Windows.
> Remove endereços de sites que o sistema guardou temporariamente.
> Corrige problemas como “site não encontrado” ou DNS incorreto.

> 7️⃣ `ipconfig /registerdns`
> Força o computador a registrar novamente o nome e IP no servidor DNS.
> Útil em redes corporativas, onde o computador precisa atualizar seu registro no DNS interno.