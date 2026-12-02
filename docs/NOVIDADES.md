# CopyTo GUI — Novidades por versão

O que mudou em cada versão, explicado para quem usa o programa. A versão mais nova fica no topo.

---

## Versão 1.9.2 (02/12/2026)

### Novidades
- Novo [guia dos providers](GUIA_PROVIDERS.md), que ajuda a escolher onde guardar suas cópias: quanto custa cada serviço, se é rápido e para quem serve. Inclui o Mega.

### Correções
- Linux: ao adicionar o provider Mega, a ação falhava quando o rclone do sistema não tinha suporte ao Mega, e o provider ficava pela metade, sem poder ser removido. Agora o CopyTo baixa automaticamente a versão oficial do rclone, que passa a ser usada por todos os providers, e desfaz a configuração se a adição falhar.
- Linux: ao excluir um provider, o CopyTo apagava do arquivo `~/.bashrc` os aliases de todos os providers, não só os do provider excluído. Agora só o atalho daquele provider é removido, e os aliases gerais só saem quando não resta nenhum provider.

### Atenção
- Se os seus aliases sumiram por causa desse problema, recrie-os com `CopyTo_Installer.sh --repair-aliases` e depois rode `source ~/.bashrc`. O status do instalador agora mostra **"⚠️ Incompletos"** quando só parte dos aliases ficou no `~/.bashrc`.
- Contas Mega com verificação em duas etapas (2FA) ainda não são suportadas.

---

## Versão 1.9.1 (01/12/2026)

### Correções
- Windows: adicionar um provider não é mais interrompido no meio enquanto você responde às perguntas. Antes, a configuração era cancelada depois de 30 segundos, mesmo com você ainda digitando.
- Windows: as perguntas da configuração dos providers "local" e "idrive_e2" agora aparecem na janela do programa.
- Windows: no provider "local", a pasta de destino agora é escolhida numa janela de seleção de pastas.
- Windows: letras acentuadas como "ç" e "Á" aparecem corretamente, em vez de um quadradinho "□".

---

## Versão 1.9.0 (30/11/2026)

### Correções
- Linux: o instalador e o programa agora funcionam em distribuições mais antigas (Ubuntu 20.04, Mint 20, Debian 11 e mais novas). Antes, nessas máquinas, o instalador não abria e o terminal mostrava `version 'GLIBC_2.34' not found`.

### Requisitos
- Linux 64 bits (x86_64) com glibc 2.31 ou mais nova. Não funciona no Alpine Linux.

---

## Versão 1.8.1 (27/11/2026)

### Correções
- Pastas com espaço no início ou no fim do nome agora sincronizam normalmente.
- Quando a pasta escolhida não existe, o programa avisa com uma mensagem clara, em vez de falhar sem explicar.

---

## Versão 1.8.0 (21/11/2026)

### Correções
- No Windows, a instalação não mostra mais uma janela sem sentido com a frase "Status Final".

---

## Versão 1.7.0 (18/11/2026)

### Novidades
- O CopyTo aparece na lista de programas instalados do Windows e pode ser removido por lá, como qualquer outro programa.
- Novo manual do usuário, com o passo a passo de instalação e uso.

### Atenção
- Para desinstalar no Windows, você pode usar **Configurações > Aplicativos** (ou **Adicionar ou remover programas**), além da opção do próprio instalador.

---

## Versão 1.6.0 (17/11/2026)

### Novidades
- Agora é possível guardar as cópias no **celular Android**, pela rede Wi-Fi de casa. Veja a seção "Guardar as cópias no celular" do manual.

---

## Versão 1.5.0 (16/11/2026)

### Novidades
- Dá para mandar sincronizar uma pasta direto do terminal ou de um atalho: `copytogui --sync-folder <conexão> [pasta]`.
- Se o programa já estiver aberto, a janela existente recebe o pedido, em vez de abrir uma segunda cópia do programa.

### Correções
- A instalação volta a incluir tudo o que é preciso para criar os atalhos do CopyTo e abrir o programa por eles.

---

## Versão 1.4.1 (14/11/2026)

### Correções
- O programa volta a lembrar a última pasta sincronizada quando é aberto de novo.

---

## Versão 1.4.0 (13/11/2026)

### Novidades
- Ao instalar uma versão diferente da que você já tem, o instalador oferece **Atualizar**: ele remove a versão antiga e instala a nova, sem passos manuais.

### Atenção
- **Reinstalar** agora serve só para instalar de novo a mesma versão. Para trocar de versão, use **Atualizar**.

---

## Versão 1.3.0 (12/11/2026)

### Novidades
- Quando o Google Drive limita os envios por alguns minutos, o programa avisa na hora, com uma explicação simples: não é problema de senha nem de espaço, nenhum arquivo foi perdido, e basta esperar alguns minutos e sincronizar de novo.

---

## Versão 1.2.1 (11/11/2026)

### Correções
- A janela de escolha de pasta volta a abrir na última pasta usada, inclusive depois de uma simulação. Na primeira vez, ela abre na sua pasta pessoal.

---

## Versão 1.2.0 (10/11/2026)

### Novidades
- Logo depois de instalar, se ainda não houver onde guardar as cópias, o programa pergunta **"Onde guardar suas cópias?"** e oferece Google Drive, OneDrive ou Configurar depois.

---

## Versão 1.1.0 (07/11/2026)

### Novidades
- Novo botão **📋 Ver todos**, que abre a lista completa de arquivos da simulação ou da sincronização, com filtro, ordenação e o botão **Copiar lista** (cola direto em planilha).
- O resumo final diz o que aconteceu com cada arquivo: **novo**, **atualizado**, **removido** ou **com data alterada**.
- Arquivos que mudaram só de data também aparecem na simulação.

### Correções
- A simulação passa a mostrar também os arquivos que seriam movidos para o backup (antes eles ficavam de fora).

### Atenção
- A linha de status agora usa as cores do tema do seu sistema. O estado continua escrito no texto (PROCESSANDO, FINALIZADO, COM ERRO, INTERROMPIDO).

---

## Versão 1.0.0 (07/11/2026)

### Novidades
- A simulação mostra um resumo do que seria feito, sem alterar nada, e termina dizendo: "nada foi alterado; para aplicar, use SINCRONIZAR".
- O progresso é atualizado a cada 2 segundos, em vez de a cada 30.
- Ao terminar, o programa não fica mais parado esperando a pergunta "Deseja repetir a ação?".

### Correções
- Se algo estiver errado no pedido (uma pasta que não existe ou uma opção inválida), o CopyTo para com erro antes de copiar qualquer coisa. Antes, ele podia sincronizar a pasta errada sem querer.

### Atenção
- O botão **Testar** agora se chama **🧪 Simular (sem alterar)**. Use-o para ver o que seria copiado antes de sincronizar de verdade.
- O botão **Diagnóstico** agora se chama **🔍 Diagnosticar conexão**.
- **Sincronizar** copia de verdade, sem simular antes. Se quiser conferir primeiro, clique em Simular.
