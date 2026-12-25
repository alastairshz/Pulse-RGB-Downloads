# Pulse RGB para Windows

**Versão experimental · Windows 10 e 11 x64 · Compatibilidade limitada**

O Pulse sincroniza a iluminação de dispositivos específicos com o áudio do computador. Confira o modelo e a conexão antes de instalar. Outros modelos, inclusive da mesma marca, podem não aparecer no painel.

| Dispositivo | Conexão e suporte |
| --- | --- |
| AULA F75 | Iluminação via USB. Consulta de bateria via 2,4 GHz em teste. |
| GameSir Cyclone 2 | XInput. Indicador de bateria em teste. |
| ASUS Atlas Shark RTX 5070 | Iluminação lateral experimental, exclusiva desse modelo. |
| Gigabyte Radeon RX 7600 Gaming OC 8G | Experimental, sem validação física. Requer OpenRGB com servidor SDK local na porta 6742 e modo Direct. |
| ASUS TUF Gaming B550M-Plus | Saída ARGB de 5 V com Aura habilitado. Modo direto testado no firmware AULA3-AR42. A ativação pode afetar os demais LEDs Aura. |
| Equalizador | Equalizer APO opcional. A partir da v1.2.0, instalação assistida dentro do Pulse. |

## Instalação

**[Baixar o instalador do Pulse RGB para Windows x64](https://github.com/alastairshz/Pulse-RGB-Downloads/releases/latest/download/PulseRGB-Setup.exe)**

Feche outros programas que disputem o controle dos mesmos LEDs. Execute **PulseRGB-Setup.exe**. O início minimizado com o Windows é opcional. O executável ainda não possui assinatura digital Authenticode.

O Pulse consulta o GitHub ao iniciar. Em **Atualizações**, confirme o download e a reinicialização quando houver uma nova versão. Não é necessário ter conta, GitHub CLI ou Python. A verificação de integridade usa SHA-256. As preferências ficam no computador.

[Consultar versões e arquivos](https://github.com/alastairshz/Pulse-RGB-Downloads/releases)

## Equalizador e iluminação

No Pulse 1.2.0 ou mais recente, abra **Equalizador**. Se faltar o Equalizer APO, o Pulse baixa o instalador x64 do [projeto oficial](https://sourceforge.net/projects/equalizerapo/files/1.4.2/) e valida o SHA-256 antes de abri-lo. Confirme a permissão do Windows e marque as saídas desejadas no Seletor de Dispositivos. Pode haver uma interrupção do áudio ou pedido de reinicialização. O Pulse mantém os filtros anteriores e cria backup antes de vincular o config.txt. Para desfazer o vínculo, remova a linha Include: PulseRGB-EQ.txt ou restaure o backup se não tiver feito outras alterações.

Mantenha apenas um aplicativo controlando cada dispositivo RGB. Efeitos reativos podem provocar flashes. Se você tem sensibilidade à luz, prefira cor fixa. O controle das fans atua apenas na iluminação, sem mudar a rotação.

## Código e licença

O Pulse RGB é distribuído sob GNU GPL versão 3, sem garantia. Baixe **PulseRGB-Source-vX.Y.Z.zip** nos arquivos da versão desejada para obter o código correspondente, as instruções de compilação, a licença e os avisos de terceiros. Os arquivos automáticos “Source code” do GitHub referem-se à página de distribuição. Projeto independente, sem vínculo oficial com os fabricantes.
