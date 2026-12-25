# Pulse RGB para Windows

**Versão experimental · Windows 10 e 11 x64 · Compatibilidade limitada**

O Pulse sincroniza a iluminação de dispositivos específicos com o áudio do computador. Confira o modelo e a conexão antes de instalar. Outros modelos, inclusive da mesma marca, podem não aparecer no painel.

| Dispositivo | Conexão e suporte |
| --- | --- |
| AULA F75 | Iluminação via USB. Consulta de bateria via 2,4 GHz em teste. |
| GameSir Cyclone 2 | XInput. Indicador de bateria em teste. |
| ASUS Atlas Shark RTX 5070 | Iluminação lateral experimental, exclusiva desse modelo. |
| Gigabyte Radeon RX 7600 Gaming OC 8G | Experimental, sem validação física. Requer OpenRGB com servidor SDK local na porta 6742 e modo Direct. |
| ASUS TUF Gaming B550M-Plus | Saída ARGB de 5 V com Aura habilitado. Resposta das fans ainda em teste. |
| Equalizador | Requer Equalizer APO configurado para a saída de áudio. |

## Instalação

**[Baixar o instalador do Pulse RGB para Windows x64](https://github.com/alastairshz/Pulse-RGB-Downloads/releases/latest/download/PulseRGB-Setup.exe)**

Feche outros programas que disputem o controle dos mesmos LEDs. Execute **PulseRGB-Setup.exe**. O início minimizado com o Windows é opcional. O executável ainda não possui assinatura digital Authenticode.

O Pulse consulta o GitHub ao iniciar. Em **Atualizações**, confirme o download e a reinicialização quando houver uma nova versão. Não é necessário ter conta, GitHub CLI ou Python. A verificação de integridade usa SHA-256. As preferências ficam no computador.

[Consultar versões e arquivos](https://github.com/alastairshz/Pulse-RGB-Downloads/releases)
