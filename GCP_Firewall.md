**Passo 1: Acesse a Console do Google Cloud**

1. Acesse a [Console do Google Cloud](https://console.cloud.google.com/).

2. No painel de controle, navegue até "Compute Engine" no menu do lado esquerdo. Selecione "Instâncias de VM" para ver suas instâncias.

**Passo 2: Selecionando sua Instância de VM**

1. Na lista de instâncias, localize a instância VM para a qual deseja adicionar regras de firewall. Clique no nome da instância para selecioná-la.

**Passo 3: Editando as Configurações da Instância de VM**

1. Na página de detalhes da instância VM, clique no botão "Editar" na parte superior para editar as configurações da instância.

**Passo 4: Configurando Regras de Firewall**

1. Role para baixo na página de edição da instância até a seção "Firewall". Aqui você pode adicionar regras de firewall.

2. Clique em "Adicionar regra de firewall" para criar uma nova regra.

**Passo 5: Configurando a Regra de Firewall**

Agora, você precisa configurar a regra de firewall com as portas e os protocolos corretos.

1. **Nome da regra**: Escolha um nome significativo para a regra. Por exemplo, "Portas do Servidor de Jogo".

2. **Alvos**: Deixe essa opção em "Todas as instâncias na rede" para aplicar a regra a todas as instâncias na rede.

3. **Origens IP**: Deixe o valor padrão como "Intervalo de IPs" e digite `0.0.0.0/0` para permitir o tráfego de qualquer origem (não é a configuração mais segura, mas permite a conexão de qualquer lugar). Se você desejar restringir o tráfego a origens específicas, você pode configurar intervalos de IPs apropriados aqui.

4. **Protocolos e portas**: Defina o protocolo como "tcp" (para portas TCP). Em "Portas", digite `7171,7172,2344` para permitir tráfego nas portas 7171, 7172 e 2344. Isso é adequado para um servidor típico do jogo Tibia. Se você estiver executando outros serviços que requerem portas diferentes, ajuste as portas conforme necessário.

5. **Ação**: Escolha "Permitir" para permitir o tráfego nas portas especificadas.

6. **Prioridade**: Deixe o valor padrão. A prioridade determina a ordem em que as regras são aplicadas, com números menores tendo prioridade sobre números maiores.

7. **Marcas de destino**: Deixe em branco, a menos que você tenha necessidades específicas de marcação de pacotes.

8. **Direção da regra**: Mantenha como "Entrada" se deseja permitir o tráfego de entrada para sua instância VM. Se você também deseja permitir o tráfego de saída, crie uma regra separada com a direção "Saída" e as mesmas configurações de porta.

9. Após configurar todas as opções, clique em "Salvar" para criar a regra de firewall.

**Passo 6: Salvar as Configurações da Instância**

Depois de criar a regra de firewall, role para a parte inferior da página de edição da instância e clique em "Salvar" para aplicar as alterações nas configurações da instância.

Isso conclui a configuração das regras de firewall para permitir o tráfego nas portas 7171, 7172 e 2344 em sua instância VM do Google Cloud. Certifique-se de revisar e testar suas configurações para garantir que o servidor do jogo seja acessível da maneira desejada.