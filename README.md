# Bloom

**Bloom** é um aplicativo pessoal para acompanhar hábitos, tarefas, sono e leituras, guardar memórias e reunir anotações em um só lugar. Foi pensado para uso individual, com uma interface leve e dados armazenados localmente no navegador.

> **Importante:** o Bloom não usa conta, banco de dados na nuvem, sincronização automática ou serviços externos de inteligência artificial. Os dados permanecem no armazenamento local do navegador deste dispositivo. Por isso, exportar backups regularmente é essencial.

---

## Sumário

- [Visão geral](#visão-geral)
- [Navegação](#navegação)
- [Funcionalidades](#funcionalidades)
  - [Início](#1-início)
  - [Hábitos](#2-hábitos)
  - [Sono](#3-sono)
  - [Leituras](#4-leituras)
  - [Memórias](#5-memórias)
  - [Insights](#6-insights)
  - [Meu espaço](#7-meu-espaço)
  - [Configurações](#8-configurações)
- [Dados, privacidade e armazenamento](#dados-privacidade-e-armazenamento)
- [Backup criptografado](#backup-criptografado)
- [Instalação e publicação](#instalação-e-publicação)
- [Atualização de uma versão já instalada](#atualização-de-uma-versão-já-instalada)
- [Cuidados importantes](#cuidados-importantes)
- [Arquivos do projeto](#arquivos-do-projeto)
- [Histórico desta versão](#histórico-desta-versão)

---

## Visão geral

O Bloom reúne sete áreas principais:

1. **Início:** saudação, resumo do dia e atalhos para os acompanhamentos.
2. **Hábitos:** cadastro de hábitos, frequência e registros por data.
3. **Sono:** registro do sono noturno e de cochilos.
4. **Leituras:** estante de livros, status, capas e avaliações.
5. **Tarefas:** tarefas pontuais com data, categoria, conclusão e indicação de atraso.
6. **Insights:** resumos automáticos por semana, mês e ano.
7. **Memórias:** lembranças com data, texto e uma foto opcional.
8. **Meu espaço:** anotações livres organizadas por categoria.

As **Configurações** ficam no atalho do cabeçalho, junto de **Meu espaço**. A barra inferior reúne Início, Hábitos, Sono, Leituras, Tarefas e Insights. Memórias, Meu espaço e Configurações ficam nos atalhos do cabeçalho.

O aplicativo não exige que todas as áreas sejam preenchidas. Cada pessoa pode usar apenas os recursos que fizerem sentido.

---

## Navegação

### Barra inferior

- Início
- Hábitos
- Sono
- Leituras
- Tarefas
- Insights

### Atalhos no cabeçalho

- **Meu espaço:** ícone de caderno com lápis.
- **Memórias:** acesso à linha do tempo de lembranças.
- **Configurações:** preferências e ferramentas de backup.

---

## Funcionalidades

### 1. Início

A tela inicial apresenta:

- Saudação conforme o horário do dia.
- Nome opcional configurado em Configurações.
- Data atual.
- Quantidade de hábitos marcados no dia.
- Informação de sono recente, quando houver registro.
- Quantidade de livros em andamento.
- Quantidade de tarefas previstas para hoje, incluindo tarefas pendentes atrasadas e tarefas concluídas hoje.
- Lista dos hábitos previstos para o dia.
- Atalhos para abrir o acompanhamento de sono e leituras.

Se o nome estiver em branco, o Bloom utiliza uma saudação sem nome.

### 2. Hábitos

A área de Hábitos permite cadastrar e acompanhar atividades recorrentes.

**Cadastro de hábitos**

Cada hábito pode ter:

- Nome.
- Área da vida.
- Frequência.

As áreas disponíveis são:

- Saúde
- Casa
- Pets
- Trabalho
- Família
- Voluntariado
- Pessoal
- Estudos

A frequência pode ser diária, semanal ou em dias específicos da semana. Para frequências semanais, é possível definir uma quantidade-alvo; para dias específicos, é necessário selecionar ao menos um dia.

**Registros e histórico**

- É possível marcar a realização de um hábito.
- O seletor de data permite registrar ou corrigir dias anteriores.
- Os controles de data permitem avançar e voltar entre os dias.
- O botão **Hoje** retorna à data atual.
- O resumo mensal apresenta os registros do período selecionado.
- Há ações para editar e excluir hábitos.

Ao excluir um hábito, o histórico associado a ele também é removido. O Bloom pede confirmação antes da exclusão.

### 3. Sono

O acompanhamento de sono separa o sono noturno dos cochilos.

**Registros**

- Adicionar um período de sono noturno.
- Adicionar um cochilo.
- Informar data, horário de início e horário de fim.
- Acrescentar uma observação opcional.
- Avaliar a noite como “Dormi bem”, “Mais ou menos” ou “Dormi mal”.

O início e o fim precisam ser diferentes. Os registros podem ser consultados por data, com navegação entre dias e atalho para voltar a Hoje.

**Histórico e visualizações**

- Resumo do dia selecionado.
- Indicadores do mês.
- Gráfico de evolução mensal.
- Histórico dos períodos registrados.
- Referência visual de 8 horas para o sono noturno.

A meta de 8 horas é uma referência exibida pelo aplicativo, não uma avaliação médica.

### 4. Leituras

A área Leituras funciona como uma estante pessoal.

**Cadastro de livros**

É possível registrar:

- Título.
- Autor.
- Capa, quando disponível.
- Status: Quero ler, Lendo, Concluído ou Abandonado.
- Data de início.
- Data de conclusão.
- Avaliação de meia em meia estrela, de 0,5 a 5.
- Comentário ou impressão pessoal opcional.

Ao informar uma data de conclusão, o status passa automaticamente para **Concluído**. Se um livro for marcado como concluído sem data, o aplicativo utiliza a data atual.

**Organização da estante**

- Visualização em lista ou em grade de capas.
- Filtro por ano.
- Busca por título ou autor.
- Edição dos dados do livro.
- Indicadores anuais de livros concluídos e meta de leitura.
- Meta anual ajustável.
- Indicadores de leitura, como autor mais lido, tempo médio de leitura e mês com mais conclusões, quando os dados necessários estiverem disponíveis.

### 5. Memórias

Memórias guarda momentos importantes em uma linha do tempo.

Cada memória pode conter:

- Título.
- Data do acontecimento.
- Texto opcional.
- Uma foto opcional.

**Linha do tempo**

- As memórias são organizadas pela data do acontecimento, não pela data em que foram cadastradas.
- A visualização agrupa os registros por ano e mês.
- É possível filtrar por ano.
- Datas antigas podem ser escolhidas para registrar lembranças retroativas.
- Uma memória pode ser editada, inclusive para corrigir sua data.
- Ao tocar em um cartão, a memória abre em uma visualização completa, com a foto ampliada quando houver imagem.

**Relembre um momento**

O botão **Relembre um momento** escolhe uma memória entre todas as cadastradas, incluindo registros antigos. É possível pedir outra lembrança. Se ainda não houver memórias, o aplicativo apresenta uma mensagem convidando a registrar a primeira.

**Tratamento das fotos**

A imagem selecionada é redimensionada quando necessário para que o maior lado tenha no máximo 1.200 pixels e é convertida para JPEG com compressão antes de ser armazenada. Isso ajuda a reduzir o espaço ocupado, mas fotos ainda podem aumentar o tamanho dos dados e do backup.

### 6. Insights

Insights apresenta dados automáticos em três períodos:

- Semana
- Mês
- Ano

O título do resumo acompanha o período selecionado: “Um retrato da sua semana”, “Um retrato do seu mês” ou “Um retrato do seu ano”.

**Cartões de resumo**

Os quatro cartões aparecem em todos os períodos:

- **Hábitos:** quantidade de dias do período em que houve ao menos um registro de hábito.
- **Sono:** média do sono noturno nos dias com registro; cochilos não entram nessa média.
- **Leituras:** quantidade de livros com status Concluído e data de conclusão dentro do período.
- **Memórias:** quantidade de memórias cuja data está dentro do período.

Os valores são calculados a partir dos registros existentes. Períodos sem dados podem mostrar zero ou um traço, conforme o indicador.

**Outros indicadores**

- Consistência dos hábitos: compara os registros realizados com as oportunidades previstas segundo as frequências cadastradas.
- Destaques: apresenta observações automáticas quando existem dados suficientes, como o hábito mais registrado, livros concluídos e média de sono noturno.
- Lembrete gentil: uma mensagem curta varia entre as visitas, sem perguntas, formulários ou tarefas adicionais.

Os Insights são descritivos. Não atribuem nota à pessoa nem substituem avaliação profissional.

### 7. Meu espaço

Meu espaço é uma área de anotações livres para guardar ideias, pensamentos, referências e informações que você queira reencontrar depois.

**Cada anotação pode ter:**

- Título opcional.
- Texto.
- Categoria opcional.

É possível salvar uma anotação sem título, desde que exista algum conteúdo no texto.

**Categorias**

As categorias seguem as áreas disponíveis em Hábitos, com a opção adicional **Outros**:

- Saúde
- Casa
- Pets
- Trabalho
- Família
- Voluntariado
- Pessoal
- Estudos
- Outros

**Organização**

- Busca por palavras no título, texto e categoria.
- Filtro por categoria.
- Ordenação pelas anotações atualizadas mais recentemente.
- Edição e exclusão.
- Data de criação e atualização exibida no cartão.

Anotações antigas que estavam na categoria “Ideias” são preservadas e convertidas para “Outros” na migração desta versão.

### 8. Configurações

Configurações reúne preferências e ferramentas para cuidar dos dados.

**Nome de exibição**

- O nome é opcional.
- É usado na saudação da tela inicial.
- Fica armazenado localmente neste navegador.

**Backup criptografado**

- Exportar uma cópia dos dados protegida por senha.
- Restaurar os dados a partir de um arquivo de backup `.json`.
- Definir um lembrete interno de backup a cada 7, 14 ou 30 dias.
- Marcar manualmente que um backup foi realizado.

O lembrete é exibido dentro do aplicativo; não é uma notificação push nem um alarme do sistema.

**Dados locais**

Há uma opção para apagar os dados locais do Bloom. Essa ação é destrutiva e deve ser usada somente depois de exportar um backup, caso queira conservar os registros.

---

## Dados, privacidade e armazenamento

O Bloom utiliza o armazenamento local do navegador (`localStorage`) para manter os registros.

Isso significa que:

- Os dados ficam no navegador e perfil em que foram criados.
- Não existe conta de usuário.
- Não há banco de dados remoto ou sincronização automática entre dispositivos.
- Não há integração com serviços externos de IA.
- O conteúdo não é enviado a um servidor do Bloom para armazenamento.
- Abrir o Bloom em outro aparelho ou em outro navegador não transfere os registros automaticamente.

**Atenção:** limpar os dados ou o armazenamento do site no navegador, apagar os dados do Safari ou trocar de dispositivo pode fazer os registros locais deixarem de estar disponíveis. Mantenha um backup atualizado em um local seguro.

O armazenamento local também tem limites de espaço definidos pelo navegador. Fotos de memórias e capas de livros podem ocupar espaço adicional.

---

## Backup criptografado

O backup é a forma de transportar ou recuperar os dados do Bloom.

### Como exportar

1. Abra **Configurações**.
2. Na seção **Backup criptografado**, toque em **Exportar backup**.
3. Crie uma senha com pelo menos 8 caracteres.
4. Guarde a senha em um local seguro.
5. Salve o arquivo gerado, preferencialmente no app Arquivos em uma pasta de sua escolha.

O arquivo recebe um nome semelhante a `bloom-backup-AAAA-MM-DD.json`.

### Como restaurar

1. Abra o Bloom no navegador em que deseja recuperar os dados.
2. Entre em **Configurações**.
3. Selecione o arquivo de backup `.json`.
4. Toque em **Restaurar arquivo**.
5. Informe a mesma senha usada na exportação.
6. Confirme a restauração.

**Atenção:** restaurar um backup substitui os dados atualmente armazenados no Bloom pelo conteúdo daquele arquivo. Se houver registros mais recentes no dispositivo, exporte primeiro um backup separado para não perdê-los.

### Como a proteção funciona

O aplicativo usa:

- **PBKDF2 com SHA-256** para derivar uma chave a partir da senha.
- **250.000 iterações** na derivação da chave.
- **AES-GCM de 256 bits** para criptografar o conteúdo.
- Salt e vetor de inicialização gerados aleatoriamente para cada exportação.

A senha não é enviada ao aplicativo nem incluída no arquivo. O Bloom não oferece recuperação de senha. Se a senha for perdida, não será possível restaurar aquele backup.

A exportação usa recursos criptográficos do navegador e requer um contexto seguro, como HTTPS. O GitHub Pages fornece HTTPS quando o site está publicado corretamente.

---

## Instalação e publicação

O Bloom é um aplicativo web estático. Pode ser hospedado em um serviço de páginas estáticas, como GitHub Pages.

### Publicar no GitHub Pages

1. Baixe e extraia o ZIP.
2. Abra o repositório do Bloom no GitHub.
3. Envie os arquivos do pacote para a pasta publicada pelo GitHub Pages, mantendo todos no mesmo diretório:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `bloom-icon.svg`
   - `apple-touch-icon.png`
   - `README.md`
4. Aguarde a publicação terminar.
5. Abra o endereço HTTPS do site no navegador.

O `index.html`, o manifesto, o service worker e os ícones precisam manter os nomes e caminhos esperados pelo aplicativo. Não renomeie esses arquivos sem atualizar também as referências no código.

### Adicionar à tela inicial do iPhone

1. Abra o endereço do Bloom no Safari.
2. Toque no botão **Compartilhar**.
3. Escolha **Adicionar à Tela de Início**.
4. Confirme o nome e toque em **Adicionar**.

A disponibilidade e a aparência dessa opção podem variar conforme a versão do iOS.

---

## Atualização de uma versão já instalada

Antes de atualizar:

1. Abra o Bloom na versão atual.
2. Exporte um backup criptografado.
3. Guarde o arquivo e a senha.

Depois:

1. Extraia o novo pacote.
2. Substitua os arquivos antigos pelos arquivos da nova versão, mantendo os nomes.
3. Publique as alterações no mesmo local do GitHub Pages.
4. Feche o Bloom no Safari ou na tela inicial.
5. Abra novamente o endereço e aguarde o carregamento.

O projeto utiliza um service worker para armazenar em cache os arquivos estáticos do aplicativo. A versão do cache é atualizada nas versões do Bloom para solicitar os novos arquivos. Se a versão antiga continuar aparecendo, feche todas as abas do site, aguarde um pouco e abra novamente. Em último caso, consulte as configurações de dados de sites do Safari — faça isso somente depois de confirmar que seu backup está salvo, pois apagar dados do site pode remover os dados locais.

---

## Cuidados importantes

- Faça backups com frequência e antes de qualquer atualização.
- Guarde o arquivo e a senha em locais seguros.
- Não compartilhe o arquivo de backup nem a senha com pessoas não autorizadas.
- Não apague os dados do site no Safari sem ter um backup válido.
- Ao restaurar, lembre-se de que os dados atuais serão substituídos.
- O Bloom foi desenvolvido para organização pessoal e não fornece diagnóstico, aconselhamento médico ou avaliação clínica.
- A validação do pacote não substitui testes no navegador e aparelho em que você utiliza o aplicativo.

---

## Arquivos do projeto

| Arquivo | Função |
|---|---|
| `index.html` | Estrutura, estilos e funcionalidades do aplicativo. |
| `manifest.json` | Nome, descrição, cores e configuração de instalação como aplicativo web. |
| `sw.js` | Service worker responsável pelo cache dos arquivos estáticos. |
| `bloom-icon.svg` | Ícone vetorial do Bloom. |
| `apple-touch-icon.png` | Ícone utilizado em dispositivos Apple ao adicionar à tela inicial. |
| `README.md` | Este guia de uso, instalação e cuidados. |

---

## Histórico desta versão

### V52 — Tarefas de hoje na tela inicial

- O cartão “Registros no mês” foi substituído por “Tarefas hoje”.
- O indicador mostra tarefas concluídas sobre o total de tarefas do dia, no mesmo formato do cartão “Hábitos hoje”.
- Tarefas pendentes atrasadas também entram no total; tarefas concluídas entram quando foram concluídas hoje.

### V51 — Ajustes da apresentação e dos Insights

- A saudação da tela inicial passou a apresentar o Bloom como “Um espaço para acompanhar a sua vida, com leveza.”
- O rodapé da tela inicial agora lista Hábitos, Tarefas, Sono e Leituras.
- O destaque de leitura nos Insights passou a contar os livros com data de início no período, em vez de repetir a quantidade de livros concluídos exibida no resumo.



### V43

- Corrigido o título do resumo de Insights para acompanhar corretamente o período selecionado: semana, mês ou ano.
- As categorias do Meu espaço passaram a acompanhar as áreas dos hábitos: Saúde, Casa, Pets, Trabalho, Família, Voluntariado, Pessoal e Estudos.
- Adicionada a categoria Outros.
- Anotações antigas com a categoria Ideias são preservadas e convertidas para Outros.


## Tarefas (V49)

A aba Tarefas permite criar tarefas pontuais com título, categoria e data. As categorias seguem as áreas dos Hábitos. Tarefas não concluídas permanecem pendentes e, a partir do dia seguinte à data planejada, aparecem no dia atual com a indicação de atraso. Ao marcar o check, o Bloom registra internamente a data do check para alimentar os Insights por semana, mês, ano e categoria. Não há pontos, recorrência ou campo de data de conclusão para preencher. A aba Tarefas ocupa o lugar de Memórias na navegação inferior; Memórias fica acessível pelo ícone na barra superior.
