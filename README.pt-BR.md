# Recuperação de iPhone com armazenamento cheio — Windows e WSL2

**Recuperação de um iPhone preso em Recovery Mode após uma falha de atualização por falta de espaço, sem Mac nem restauração de fábrica.**

![Windows](https://img.shields.io/badge/Windows-46627A)
![WSL2](https://img.shields.io/badge/WSL2-46627A)
![Recuperação bem-sucedida](https://img.shields.io/badge/Recupera%C3%A7%C3%A3o%20bem--sucedida-356B50)
![iPhone 13](https://img.shields.io/badge/iPhone%2013-555555)
[![CC BY 4.0](https://img.shields.io/badge/CC%20BY%204.0-555555)](LICENSE)

[Read in English](README.md)

Um iPhone 13 (128 GB) com menos de 200 MB livres entrou em um ciclo de Recovery Mode depois que o Apple Devices falhou ao concluir uma atualização. O log registrou um erro de prealocação do Cryptex1. O aparelho voltou a iniciar normalmente após a atualização em 5 de dezembro de 2026.

| Indicador | Antes | Depois |
| --- | --- | --- |
| iOS | 18.6.2 (antes da atualização que falhou) | 27.2.1 (24B156) |
| Dados do Sistema | 74 GB | 6 GB |
| Estado do aparelho | Preso em Recovery Mode | Iniciou normalmente |

**O dono do iPhone confirmou que não perdeu nenhum dado.** Fotos, conversas do WhatsApp, outros aplicativos e seus dados, e senhas salvas foram preservados neste aparelho.

Os Dados do Sistema diminuíram aproximadamente **91,9% (68 GB)**. O [relato da recuperação](docs/recovery-report.md) registra o resultado e as duas falhas de USB.

## Antes de começar

- Procure o erro específico `Failed preallocation due to space` para o Cryptex1 no log de atualização. O Recovery Mode por si só é insuficiente para diagnosticar o problema.
- O procedimento é experimental e pode causar perda de dados. Sempre que possível, faça e confira um backup local criptografado. Mantenha a senha e os arquivos do backup em local privado.
- Você precisa de Windows com WSL2, Ubuntu, usbipd-win, um cabo USB de dados confiável, espaço no WSL para o IPSW e as compilações e acesso à rede para consultar a assinatura da Apple. O caso usou Ubuntu 22.04 e usbipd-win 5.3.0.
- Use um IPSW compatível e atualmente assinado pela Apple, com a identidade Update. Para preservar dados, nunca use `-e` ou `--erase`. Mantenha as verificações interativas habilitadas omitindo `--no-input`. Os requisitos de Bloqueio de Ativação e código de acesso continuam válidos.

## Procedimento

Os guias detalhados estão em inglês. Execute os comandos PowerShell no Windows e os comandos Bash no Ubuntu dentro do WSL2.

1. [Compile as versões indicadas das bibliotecas, do idevicerestore com patch e do usbmuxd corrigido](docs/build.md) em uma pasta privada fora deste repositório.
2. [Confira o backup, valide o IPSW e calcule o valor do Cryptex](docs/setup.md). O valor `6357` foi usado apenas neste caso.
3. Siga o [guia dos três terminais](docs/setup.md#run-the-update). Mantenha o auto-attach no PowerShell e o usbmuxd corrigido no Ubuntu enquanto o idevicerestore executa a atualização em outro terminal do Ubuntu.
4. Quando o aparelho iniciar, confira a versão do iOS, o armazenamento e os dados que você precisa recuperar. Em seguida, [devolva o controle do USB ao Windows](docs/setup.md#return-usb-control-to-windows).

## Problemas conhecidos

- [O iPhone volta ao Recovery Mode antes de entrar em Restore Mode](docs/troubleshooting.md#restore-mode-never-appears). Confira a passagem do USB para o WSL e compare os horários dos vetos no Windows com as desconexões no Linux.
- [A atualização trava em NORData](docs/troubleshooting.md#nordata-stalls). Confira qual usbmuxd atende o socket e procure o erro de mensagem maior que o limite.
- [Falham as verificações do firmware ou do Cryptex](docs/troubleshooting.md#firmware-and-storage-checks). Confira a assinatura da Apple, a identidade Update e os valores do mesmo IPSW.

## Créditos e contribuições

- [3SENN](https://github.com/3SENN/iphone-stuck-in-recovery-full-storage) desenvolveu o método para o Cryptex, o patch do idevicerestore e o script de cálculo.
- Os [colaboradores do libimobiledevice](https://github.com/libimobiledevice) mantêm o [idevicerestore](https://github.com/libimobiledevice/idevicerestore), o [usbmuxd](https://github.com/libimobiledevice/usbmuxd) e as bibliotecas de apoio. O [PR #292 de hamagharbi](https://github.com/libimobiledevice/usbmuxd/pull/292) trata da falha de transferência USB.
- [Frans van Dorsselaer e os colaboradores do usbipd-win](https://github.com/dorssel/usbipd-win) mantêm o encaminhamento USB para o WSL2.

Abra uma issue com o identificador do modelo, as versões e builds do iOS, as versões do Windows e WSL, as revisões das ferramentas, a etapa que falhou, trechos anonimizados e o que você conseguiu verificar. Envie correções por pull request e atualize os dois READMEs quando mudar uma instrução em comum. Mantenha em privado ECID, UDID, número de série, IMEI, nonces, credenciais, backups, IPSWs e logs brutos. Ao mencionar código ou patches de terceiros, use links para os projetos de origem.

## Licença

A documentação original é licenciada sob [CC BY 4.0](LICENSE). Ferramentas, patches e scripts de terceiros seguem as licenças dos respectivos projetos.
