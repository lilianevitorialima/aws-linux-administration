AWS Linux Administration

Sobre o projeto
Este projeto documenta atividades práticas realizadas em uma instância Amazon EC2 com Amazon Linux, abordando administração de sistemas, monitoramento de recursos, gerenciamento de serviços, análise de logs e manutenção de pacotes.

O objetivo foi desenvolver conhecimentos fundamentais de infraestrutura em nuvem e administração Linux em ambiente AWS, utilizando ferramentas nativas do sistema operacional para monitoramento, troubleshooting e gerenciamento operacional.

Cenário
Uma instância Amazon EC2 foi provisionada para simular atividades comuns executadas por administradores de sistemas e profissionais de Cloud Computing, incluindo acesso remoto seguro, monitoramento de processos, gerenciamento de serviços e análise de logs.

Atividades Realizadas
Acesso remoto seguro
Conexão via SSH
Autenticação por chave criptográfica
Acesso administrativo ao ambiente Linux
Gerenciamento de Processos
Utilização do comando ps
Filtragem de processos com grep
Exportação de informações para arquivos de auditoria
Monitoramento com top
Gerenciamento de Serviços
Verificação do status de serviços
Inicialização de serviços utilizando systemctl
Validação operacional do Apache HTTP Server
Monitoramento
Análise de CPU e memória
Monitoramento local com top
Visualização de métricas via AWS CloudWatch
Gerenciamento de Software
Atualização do sistema com yum
Consulta de histórico de atualizações
Instalação da AWS CLI
Análise de Logs
Revisão de logs de autenticação
Consulta de histórico de logins
Troubleshooting básico de acessos
Tecnologias Utilizadas
AWS EC2
Amazon Linux
AWS CloudWatch
AWS CLI
SSH
Linux
Bash
Apache HTTP Server
Yum Package Manager
Competências Desenvolvidas
Linux Administration
Cloud Computing
Infrastructure Monitoring
Process Management
Service Administration
Log Analysis
Troubleshooting
System Maintenance

Evidências
1. Acesso Remoto Seguro via SSH
Foi estabelecida conexão segura com uma instância Amazon EC2 utilizando autenticação baseada em chave privada (.ppk) através do protocolo SSH.

Conexão SSH

2. Gerenciamento de Processos
Utilização dos comandos ps, grep e tee para listar processos ativos, filtrar informações e registrar a saída para auditoria.

Processos Linux

3. Monitoramento de Recursos com Top
Monitoramento em tempo real dos processos do sistema, utilização de CPU, memória e carga operacional da instância.

Top Linux

4. Consulta de Opções e Versão do Top
Validação dos parâmetros e opções disponíveis da ferramenta top, utilizada para monitoramento e troubleshooting de desempenho.

Top Help

5. Simulação de Carga na CPU
Execução de teste de estresse para geração de carga na CPU, permitindo avaliar o comportamento da instância durante cenários de maior utilização de recursos.

CPU Stress

6. Gerenciamento de Serviços Linux
Verificação inicial do serviço Apache HTTP Server identificado como inativo.

HTTPD Inativo

Inicialização e validação operacional do serviço utilizando o comando systemctl.

HTTPD Ativo

7. Monitoramento com AWS CloudWatch
Acompanhamento das métricas da instância Amazon EC2 através do AWS CloudWatch, incluindo utilização de CPU para validação do comportamento observado localmente.

CloudWatch CPU

8. Análise de Logs de Segurança
Investigação de registros de falha de autenticação SSH por meio dos arquivos de log do sistema.

Falhas de Autenticação

Consulta ao histórico de logins utilizando o utilitário lastlog.

Histórico de Logins

9. Gerenciamento de Pacotes e Atualizações
Verificação de atualizações de segurança disponíveis utilizando o gerenciador de pacotes Yum.

Atualizações de Segurança

Instalação e validação do pacote Apache HTTP Server.

Instalação HTTPD

Consulta ao histórico de alterações e atualizações do sistema.

Histórico Yum

10. Preparação para AWS CLI
Validação dos pré-requisitos necessários para instalação da AWS CLI, incluindo Python 3 e Pip.

Python3

Pip3

11. Instalação da AWS CLI
Descompactação do pacote oficial da AWS CLI.

Descompactação AWS CLI

Execução do instalador e configuração da AWS CLI na instância Amazon Linux.

Instalação AWS CLI

System Maintenance
Evidências
