# Pulse Core para Windows

**Versão experimental · Windows 10 e 11 x64 · Compatibilidade limitada**

O Pulse Core (antes Pulse RGB) reúne iluminação, áudio e configurações de periféricos. Em **☰ → Dispositivos compatíveis**, confira as conexões e funções por modelo. Outros modelos da mesma marca podem não ser reconhecidos.

## Periféricos

| Modelo | Recursos |
| --- | --- |
| AULA F75 | Iluminação via USB. Com o receptor de 2,4 GHz, apenas leitura de bateria. |
| GameSir Cyclone 2 | Iluminação em XInput. Bateria quando informada pelo controle. |
| Logitech G305 LIGHTSPEED | Receptor C53F. Pilha aproximada, botões, taxa de atualização e até cinco níveis de DPI. A gravação na memória integrada foi testada em simulação. |

## Áudio

| Modelo | Recursos |
| --- | --- |
| Edifier QR30 | Iluminação USB das duas caixas como uma zona, com efeitos musicais e Canvas. |
| Soundcore Life Q30 | Leitura de bateria via Bluetooth quando o Windows informa o nível. |
| FIFINE AM8 | Pulse Voice via USB. Ganho, equalização, controle de ruído e mute digital. O LED físico funciona de forma independente. |

O equalizador também funciona com outras saídas de áudio configuradas no Equalizer APO. A instalação é opcional.

## Placas e fans

| Modelo | Recursos |
| --- | --- |
| ASUS Atlas Shark RTX 5070 | Iluminação dos sete LEDs laterais via NVAPI. |
| Gigabyte Radeon RX 7600 Gaming / Gaming OC 8G | Iluminação do logotipo. Experimental, sem validação física. Requer servidor SDK do OpenRGB na porta 6742 e modo Direct. O modelo XT não é compatível. |
| ASUS TUF Gaming B550M-Plus | Saída ARGB de 5 V com Aura habilitado. Modo direto testado no firmware AULA3-AR42. A ativação pode afetar os demais LEDs Aura. |

## Instalação

**[Baixar o instalador do Pulse Core para Windows x64](https://github.com/alastairshz/Pulse-RGB-Downloads/releases/latest/download/PulseRGB-Setup.exe)**

Os nomes dos arquivos foram mantidos para compatibilidade com o atualizador. Feche outros programas que disputem o controle dos mesmos LEDs. Execute **PulseRGB-Setup.exe**. O início minimizado com o Windows é opcional. O executável ainda não possui assinatura digital Authenticode.

O Pulse consulta o GitHub ao iniciar. Em **Atualizações**, confirme o download e a reinicialização quando houver uma nova versão. Não é necessário ter conta, GitHub CLI ou Python. A verificação de integridade usa SHA-256. As preferências ficam no computador.

[Consultar versões e arquivos](https://github.com/alastairshz/Pulse-RGB-Downloads/releases)

## Equalizador e iluminação

No Pulse 1.2.0 ou mais recente, abra **Equalizador**. Se faltar o Equalizer APO, o Pulse baixa o instalador x64 do [projeto oficial](https://sourceforge.net/projects/equalizerapo/files/1.4.2/) e valida o SHA-256 antes de abri-lo. Confirme a permissão do Windows e marque as saídas desejadas no Seletor de Dispositivos. Pode haver uma interrupção do áudio ou pedido de reinicialização. O Pulse mantém os filtros anteriores e cria backup antes de vincular o config.txt. Para desfazer o vínculo, remova a linha Include: PulseRGB-EQ.txt ou restaure o backup se não tiver feito outras alterações.

Mantenha apenas um aplicativo controlando cada dispositivo RGB. Efeitos reativos podem provocar flashes. Se você tem sensibilidade à luz, prefira cor fixa. O controle das fans atua apenas na iluminação, sem mudar a rotação.

## Código e licença

O Pulse Core é distribuído sob GNU GPL versão 3, sem garantia. Baixe **PulseRGB-Source-vX.Y.Z.zip** nos arquivos da versão desejada para obter o código correspondente, as instruções de compilação, a licença e os avisos de terceiros. Os arquivos automáticos “Source code” do GitHub referem-se à página de distribuição. Projeto independente, sem vínculo oficial com os fabricantes.
