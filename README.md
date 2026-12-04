# Check Point NTP Automation

![Python](https://img.shields.io/badge/Python-3.6%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Check Point](https://img.shields.io/badge/Check_Point-Firewall-EA1D2C?style=for-the-badge)
![Paramiko](https://img.shields.io/badge/Library-Paramiko-3776AB?style=for-the-badge)
![Cybersecurity](https://img.shields.io/badge/Cybersecurity-Security-000000?style=for-the-badge&logo=hackthebox&logoColor=white)
![SSH](https://img.shields.io/badge/Protocol-SSH-005571?style=for-the-badge&logo=openssh&logoColor=white)
![NTP](https://img.shields.io/badge/Protocol-NTP-FF6600?style=for-the-badge)
![Gaia](https://img.shields.io/badge/OS-Check_Point_Gaia-EA1D2C?style=for-the-badge)
![Automation](https://img.shields.io/badge/Automation-Network-6A0DAD?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Multiplatform-0078D6?style=for-the-badge)
![Network Security](https://img.shields.io/badge/Network-Security-217346?style=for-the-badge)
![DevOps](https://img.shields.io/badge/DevOps-Automation-F05032?style=for-the-badge)
![Ethical Use](https://img.shields.io/badge/Usage-Authorized_Only-red?style=for-the-badge)
![bl4ckhawklabs](https://img.shields.io/badge/Developed_by-bl4ckhawklabs-000000?style=for-the-badge&logo=github&logoColor=white)
## Sobre o projeto

Script desenvolvido em Python para automatizar a alteração e a verificação da configuração de servidores NTP (Network Time Protocol) em firewalls Check Point, utilizando conexões SSH por meio da biblioteca Paramiko.

O objetivo é reduzir intervenções manuais e facilitar atividades operacionais de administração de firewalls e infraestrutura de segurança.

## Funcionalidades

-   Conexão remota via SSH com autenticação por usuário e senha.
-   Porta SSH configurável, com valor padrão de 9922.
-   Coleta interativa dos parâmetros de conexão e do servidor NTP.
-   Envio de comando para alteração da configuração NTP.
-   Exibição da saída e dos erros retornados pelo comando de alteração.
-   Consulta da configuração após a tentativa de alteração.
-   Tratamento básico de exceções e tentativa de encerramento da conexão.

## Tecnologias utilizadas

  Tecnologia         Finalidade
  ------------------ -------------------------------------
  Python 3           Linguagem de programação
  Paramiko           Comunicação SSH
  time               Intervalo de espera entre operações
  Check Point Gaia   Ambiente de destino pretendido
  NTP                Sincronização de horário

## Pré-requisitos

-   Python 3 instalado.
-   Biblioteca Paramiko instalada.
-   Conectividade com a interface de gerenciamento do firewall.
-   Serviço SSH habilitado e porta liberada para a origem autorizada.
-   Credenciais com permissões para consultar e alterar a configuração NTP.
-   Ambiente de shell compatível com os comandos Gaia Clish utilizados.
-   Validação prévia da sintaxe dos comandos na versão Gaia de destino.

## Instalação

Acesse o diretório em que o script foi salvo e instale a dependência:

``` bash
python -m pip install paramiko
```

Opcionalmente, utilize um ambiente virtual:

``` bash
python -m venv .venv
```

Windows (PowerShell):

``` powershell
.\.venv\Scripts\Activate.ps1
```

Linux:

``` bash
source .venv/bin/activate
```

Após ativar o ambiente, execute novamente a instalação do Paramiko.

## Como executar

Considerando que o script foi salvo como `alterar_ntp.py`:

``` bash
python alterar_ntp.py
```

Informe os parâmetros solicitados:

  Parâmetro   Descrição                        Exemplo
  ----------- -------------------------------- --------------
  Host        IP ou hostname do firewall       192.0.2.10
  Usuário     Conta autorizada                 admin
  Senha       Senha da conta                   Não divulgar
  Novo NTP    IP ou hostname do servidor NTP   192.0.2.20
  Porta       Porta SSH do equipamento         22

Pressione Enter no campo da porta para utilizar o valor padrão. Os endereços apresentados são fictícios e destinados à documentação.

### Exemplo de saída esperada

``` text
Conectando ao Check Point em 192.0.2.10 na porta 9922...
Alterando servidor NTP...
Verificando a configuração do servidor NTP...
Servidor NTP alterado para: 192.0.2.20
Conexão fechada.
```

Exemplo ilustrativo, condicionado à aceitação dos comandos pelo equipamento. A mensagem de sucesso representa apenas a identificação textual do servidor na saída da consulta.

## Comandos utilizados

O script envia literalmente os seguintes comandos:

``` text
set ntp servers <novo_ntp>
show ntp servers
```

**Atenção:** a sintaxe de alteração não foi validada em um firewall real. Em versões do Gaia, a configuração pode exigir comandos como `set ntp server primary <servidor> version 4`. Confirme a sintaxe, o estado do serviço NTP e o contexto de execução no equipamento antes de utilizar o script. Dependendo do shell, pode ser necessário invocar o Clish explicitamente.

## Fluxo de execução

1.  Solicita os parâmetros de acesso.
2.  Estabelece uma sessão SSH.
3.  Envia o comando de alteração NTP.
4.  Aguarda dois segundos e lê a saída padrão e a saída de erro.
5.  Consulta os servidores NTP configurados.
6.  Verifica se o endereço informado aparece na resposta.
7.  Tenta encerrar a conexão SSH.

## Segurança e limitações conhecidas

A versão atual deve ser considerada uma ferramenta em desenvolvimento, não homologada para produção.

-   `AutoAddPolicy()` aceita automaticamente chaves SSH desconhecidas, expondo a conexão ao risco de interceptação. Recomenda-se utilizar chaves previamente verificadas e `RejectPolicy()`.
-   A senha é digitada com `input()` e fica visível no terminal. Recomenda-se `getpass.getpass()`.
-   O servidor NTP é interpolado diretamente no comando. Valide rigorosamente IPs e hostnames para evitar injeção de comandos.
-   O script não executa `save config`; portanto, não garante persistência após reinicialização.
-   A verificação por substring não comprova sincronização efetiva, nem garante que a alteração foi bem-sucedida.
-   Não há validação do código de retorno dos comandos SSH, timeout explícito ou validação adequada da porta.
-   Caso ocorra uma exceção antes da criação do objeto `client`, o bloco `finally` pode gerar outro erro ao tentar fechá-lo.
-   Não há backup, rollback automático, suporte a múltiplos dispositivos ou tratamento específico de clusters.

Execute somente em equipamentos autorizados, preferencialmente em laboratório antes de uma janela de mudança em produção. Registre a configuração anterior e valide a sincronização e a persistência após a alteração.

## Roadmap

-   [ ] Adequar os comandos às versões suportadas do Gaia.
-   [ ] Implementar verificação segura de chaves SSH.
-   [ ] Ocultar a digitação da senha e permitir autenticação por chave.
-   [ ] Validar parâmetros e códigos de retorno.
-   [ ] Implementar timeouts e tratamento robusto de exceções.
-   [ ] Configurar servidores primário e secundário.
-   [ ] Implementar persistência controlada da configuração e validação de sincronismo.
-   [ ] Adicionar backup e rollback.
-   [ ] Adicionar suporte a inventário de múltiplos firewalls.
-   [ ] Implementar logs de auditoria sem exposição de credenciais.
-   [ ] Criar testes automatizados e documentação de compatibilidade.

## Autoria

**Marcel Cleisson Pereira - mantenedor desde repositóro**

Projeto de automação de redes, infraestrutura e segurança da informação.

## Licença

Licença ainda não definida pelo autor. A disponibilização do código não implica autorização automática para redistribuição ou uso comercial.

## Aviso

Ferramenta independente, sem vínculo oficial com a Check Point Software Technologies. Utilize exclusivamente em ambientes nos quais possua autorização administrativa.
