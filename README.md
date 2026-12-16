# Modelo LaTeX para Dissertações e Teses do PPGT/UnB

Modelo $\LaTeX$ oficial e atualizado para elaboração de dissertações de mestrado e teses de doutorado do [Programa de Pós-Graduação em Transportes (PPGT)](http://www.ppgt.unb.br) do Departamento de Engenharia Civil e Ambiental da [Faculdade de Tecnologia (FT)](http://ft.unb.br) da [Universidade de Brasília (UnB)](http://unb.br).

> [!NOTE]
> **Nota Informativa**: Este `README.md` é uma versão simplificada do [Manual do Usuário (`manual-usuario.tex`)](manual-usuario.tex), reunindo de forma direta e prática as principais orientações de configuração e uso do modelo. Para explicações aprofundadas, justificativas de arquitetura e um guia passo a passo completo, consulte o manual ou o documento compilado `manual-usuario.pdf`.

---

## 1. Introdução

Este modelo foi adaptado e customizado a partir do template da FT/UnB para atender estritamente às especificações normativas vigentes do PPGT (versão agosto/2026), incluindo:

- **Cabeçalhos de Capítulos centralizados**: Em maiúsculas e negrito (`1 INTRODUÇÃO`).
- **Hierarquia tipográfica**: 14pt para capítulos e 12pt para seções/subseções.
- **Espaçamento e Parágrafos**: Espaçamento entre linhas de 1,5, sem recuo na primeira linha e com 18pt de espaçamento entre parágrafos.
- **Lista de Quadros**: Suporte nativo ao elemento `Quadro` (distinto de Tabelas) com geração de `LISTA DE QUADROS` pré-textual.
- **Elementos Pré-textuais completos**: Declaração de uso de ferramentas de Inteligência Artificial Generativa (IAG), Folha de Aprovação no padrão PPGT, Ficha Catalográfica no formato do modelo PPGT (ou no da BCE, com o código Cutter) e Termo de Cessão de Direitos.
- **Formatação igual ao modelo `.docx` oficial do PPGT (19/08/2026)**: legendas em 12pt centralizadas, espaçamento 1,5 do Word, títulos, sumário, folha de rosto, folha de aprovação e ficha catalográfica; 12pt entre as referências, como pedem as normas de redação.
- **Bibliografia e Citações**: Gerenciamento moderno via **BibLaTeX + Biber** com estilo Autor-Data compatível com as diretrizes do PPGT (unificação por `&`, *et al.* em itálico, `v. X (Y)` e paginação `p.`).

> [!IMPORTANT]
> Este template é a base recomendada para todas as dissertações e teses desenvolvidas no âmbito do PPGT/UnB.

---

## 2. Editores Recomendados

Você pode utilizar qualquer editor compatível com codificação UTF-8:

1. **Overleaf**: Plataforma em nuvem colaborativa. Muito boa mas sujeita a limites de uso (incentiva o uso de versões pagas). Muito útil se você não quiser a dor de cabeça de instalar e configurar o LaTeX localmente ([overleaf.com](https://www.overleaf.com/)).  

   **Como carregar o arquivo .zip no Overleaf:**
   - Baixe o arquivo `.zip` com os arquivos do projeto.
   - No painel inicial (*Dashboard*) do Overleaf, clique em **New Project** $\rightarrow$ **Upload Project**.
   - Arraste e solte o arquivo `.zip` para carregar o projeto.
   - No menu lateral superior esquerdo (**Menu**), certifique-se de que o **Compiler** está definido como `pdfLaTeX`, **TeX Live version** como `2026` (ou mais recente) e **Main document** como `principal.tex`.
   - Clique em **Recompile** (ou pressione `Ctrl + Enter`).
   - Quando for inserir figuras ou gráficos no trabalho, crie a pasta **`imagens`** na raiz do projeto (clicando no ícone **New Folder** no painel lateral esquerdo do Overleaf) e envie seus arquivos de imagem para dentro dela.
   - *Nota sobre arquivos extras:* Você pode excluir o arquivo `Makefile` no Overleaf se desejar, mas **mantenha o `.latexmkrc`**, pois o Overleaf precisa dele para compilar a Lista de Símbolos e Siglas automaticamente.
2. **Visual Studio Code (Recomendado)**: Com a extensão oficial **LaTeX Workshop**. Para usuários mais experientes, que toleram a configuração manual de compilação e preferem um ambiente leve e moderno ([code.visualstudio.com](https://code.visualstudio.com/)).  
   - **Dica**: Instale a extensão **LaTeX Workshop** e configure o `latexmk` como compilador padrão. Certifique-se de que o cursor do mouse esteja clicado dentro do arquivo `.tex` base (nesse caso, o `principal.tex`) do atual projeto antes de compilar.
3. **TeXstudio**: Editor dedicado com visualizador de PDF integrado ([texstudio.org](http://www.texstudio.org)).

---

## 3. Instalação Local

> [!NOTE]
> Caso você esteja usando o Overleaf, ignore esta seção. O Overleaf compila automaticamente o projeto com base no arquivo `principal.tex`.

### Distribuição LaTeX

Para compilar o documento em seu computador, é necessário ter uma distribuição $\LaTeX$ instalada:

#### Windows

- Baixe e instale o [MiKTeX](http://miktex.org).
- Recomenda-se a instalação do [Strawberry Perl](https://strawberryperl.com/) para viabilizar a compilação automática contínua via `latexmk`.

#### Linux

- Instale a distribuição completa via terminal:
  - **Debian / Ubuntu / Mint**: `sudo apt-get install texlive-full`
  - **Fedora / RHEL**: `sudo dnf install texlive-scheme-full`
  - **Arch Linux**: `sudo pacman -S texlive-meta`

#### macOS

- Baixe e instale o [MacTeX](https://tug.org/mactex/).

### Compiladores e Ferramentas Adicionais

#### Opção A: Pelo Editor (VS Code / TeXstudio)

Basta abrir o arquivo `principal.tex` e utilizar o comando padrão de compilação do seu editor. O arquivo `.latexmkrc` presente na raiz cuidará da compilação de índices e siglas automaticamente.

#### Opção B: Pelo Terminal / Linha de Comando (com `latexmk`)

```bash
latexmk -pdf principal.tex
```

#### Opção C: Via `Makefile` (Linux / macOS)

```bash
make        # Compila principal.tex e gera principal.pdf
make clean  # Limpa arquivos temporários e auxiliares
```

#### Opção D: Compilação Manual Sequencial (100% sem Perl no Windows)

Caso o seu computador não possua o Perl instalado para rodar o `latexmk`, execute os comandos nativos sequenciais no PowerShell ou Prompt de Comando:

```powershell
pdflatex -interaction=nonstopmode principal.tex
biber principal
makeindex principal.nlo -s nomencl.ist -o principal.nls
pdflatex -interaction=nonstopmode principal.tex
pdflatex -interaction=nonstopmode principal.tex
```

---

## 4. Conversão Direta de PDF para Word (.docx)

Caso seu orientador solicite o documento em formato editável do Microsoft Word:

1. Abra o **Microsoft Word** na tela inicial vazia (**com nenhum documento aberto**).
2. **Arraste o arquivo `principal.pdf` gerado diretamente para o centro da janela do Word**.
3. O Word executará a reconstrução automática de layout, convertendo títulos, parágrafos, tabelas e equações em um arquivo `.docx` perfeitamente editável.

---

## 5. Estrutura do Projeto

O repositório está organizado de forma modular para manter a raiz limpa:

```text
├── principal.tex                  # Arquivo principal (boilerplate limpo da sua dissertação)
├── manual-usuario.tex             # Manual completo do usuário e guia de transição Word -> LaTeX
├── Makefile                       # Automação de compilação e limpeza via terminal
├── .latexmkrc                     # Configuração multiplataforma do latexmk (makeindex/nomencl)
├── formatacao/                    # Estilos, tipografia e diretrizes visuais
│   ├── ppgt-unb-format.sty        # Pacote mestre de formatação oficial do PPGT
│   ├── hifenizacao.tex            # Regras manuais de separação silábica e termos técnicos
│   └── logotipos/                 # Logomarcas oficiais da UnB em PDF vetorial
├── capitulos/                     # Capítulos reais da sua dissertação/tese
│   ├── capitulo1-introducao.tex
│   ├── capitulo2-revisao.tex
│   ├── capitulo3-materiais-metodos.tex
│   ├── capitulo4-resultados-analise.tex
│   ├── capitulo5-conclusao.tex
│   ├── zz-apendices.tex           # Apêndices (produzidos pelo próprio autor)
│   └── zz-anexos.tex              # Anexos (documentos externos / autorizações)
├── capitulos-pretextuais/         # Elementos pré-textuais da dissertação
│   ├── 00-declaracao_iag.tex      # Declaração obrigatória de uso de ferramentas de IAG
│   ├── 00-dedicatoria.tex         # Dedicatória (opcional)
│   ├── 00-agradecimentos.tex      # Agradecimentos (opcional)
│   ├── 00-resumo.tex              # Resumo em língua portuguesa e palavras-chave
│   ├── 00-abstract.tex            # Abstract em língua inglesa e keywords
│   └── 00-resumoestendido.tex     # Resumo estendido em português (obrigatório se o texto for em inglês)
├── bibliografia/
│   └── referencias.bib            # Banco de dados de referências no formato BibLaTeX
└── imagens/                       # Diretório para figuras e gráficos (crie esta pasta na raiz)
```

> [!TIP]
> **Criação da pasta de imagens (`imagens/`):** Como sistemas de controle de versão (Git) não salvam pastas vazias, **crie manualmente uma pasta chamada `imagens`** na raiz do seu projeto (no gerenciador de arquivos do seu sistema ou clicando em **New Folder** no Overleaf) quando for adicionar figuras e gráficos. O comando `\graphicspath{{imagens/}}` já está configurado no `principal.tex`.

---

## 6. Onde Redigir a Dissertação: Arquivo Principal vs. Capítulos

Ao contrário de documentos acadêmicos menores (como artigos de conferência, relatórios curtos ou tarefas de disciplina), que costumam seguir o **paradigma de arquivo único** (onde todo o preâmbulo, pacotes e texto ficam concentrados em um único arquivo `.tex`), uma dissertação de mestrado ou tese de doutorado é um trabalho extenso que adota uma **arquitetura modular**.

> [!IMPORTANT]
> **Você NÃO deve redigir o texto da sua dissertação dentro de `principal.tex`!**  
> Todo o corpo da sua pesquisa (parágrafos, seções, equações, tabelas e figuras) deve ser escrito exclusivamente dentro dos respectivos arquivos na pasta **`capitulos/`**.

### Divisão de Responsabilidades

1. **Arquivo Principal (`principal.tex`) — O Orquestrador / Maestro:**
   - Atua exclusivamente como o "esqueleto" e maestro do trabalho.
   - Contém a declaração da classe do documento, importação dos pacotes de estilo (`formatacao/ppgt-unb-format.sty`) e configuração dos metadados institucionais (título, autor, orientador, banca examinadora e data da defesa).
   - Não contém o texto corrido da dissertação. Ele apenas organiza a sequência estrutural e "chama" os arquivos de capítulos na ordem correta através do comando `\include{capitulos/...}`.
2. **Pasta de Capítulos (`capitulos/`) — Onde a Pesquisa é Escrita:**
   - É aqui que você passa a maior parte do seu tempo de escrita.
   - Cada capítulo é um arquivo `.tex` dedicado (`capitulo1-introducao.tex`, `capitulo2-revisao.tex`, `capitulo3-materiais-metodos.tex`, `capitulo4-resultados-analise.tex`, `capitulo5-conclusao.tex`, além de apêndices e anexos).
   - **Atenção:** Os arquivos de capítulos **não** possuem `\documentclass`, preâmbulo ou `\begin{document}`. Eles começam diretamente com o comando de título do capítulo (ex.: `\chapter{INTRODUÇÃO}`) e fluem com o texto corrido, seções (`\section`), subseções (`\subsection`) e figuras.
3. **Pasta Pré-Textual (`capitulos-pretextuais/`):**
   - Arquivos dedicados para redigir a Dedicatória, Agradecimentos, Resumo em Português, Abstract em Inglês, Resumo Estendido e a Declaração de Uso de IAG.

### Dica de Produtividade: Compilação Rápida com `\includeonly`

Ao trabalhar intensamente em um capítulo específico (por exemplo, `capitulos/capitulo3-materiais-metodos.tex`), você pode acelerar a compilação adicionando no preâmbulo de `principal.tex` (antes de `\begin{document}`):

```latex
\includeonly{capitulos/capitulo3-materiais-metodos}
```

O $\LaTeX$ compilará apenas esse capítulo em 1 a 2 segundos, mantendo a numeração das páginas, das tabelas e as referências cruzadas de todo o restante do trabalho perfeitamente preservadas. Para voltar a compilar a dissertação inteira, basta comentar essa linha.

---

## 7. Configuração Inicial dos Metadados

No preâmbulo de `principal.tex`, preencha as variáveis institucionais:

- **Idioma do Trabalho (Português vs. Inglês)**:  
  Por padrão, o template está em português (`\selectlanguage{brazilian}`). Caso vá redigir sua pesquisa em inglês:
  1. Comente `\selectlanguage{brazilian}` e descomente `\selectlanguage{english}` no preâmbulo de `principal.tex` (o template traduzirá títulos de capítulos, tabelas, figuras e sumário automaticamente);
  2. Descomente `\include{capitulos-pretextuais/00-resumoestendido}` na seção pré-textual (linha 172), que é uma seção obrigatória pela Resolução CEPE/UnB para dissertações em inglês.
- **Título do Trabalho**: `\title{Seu Título Aqui}`.  
  *Aviso crítico:* O título **não deve ultrapassar 5 linhas** para não comprometer a caixa geométrica da capa.
- **Autor e Partículas**:

  ```latex
  \ultimosobrenomeautor{Sobrenome}
  \prenomesautor{Nome e Outros Sobrenomes}
  ```

- **Ficha Catalográfica**: com `\codigocutter{}` vazio (padrão), a ficha sai no formato do modelo `.docx` do PPGT. Para a versão final, acesse [https://ficha.bce.unb.br/ficha/](https://ficha.bce.unb.br/ficha/), gere sua ficha na BCE e preencha o código fornecido (ex.: `\codigocutter{XXXXX}`); a ficha passa ao formato da BCE.
- **Data da Defesa**: Preencha estritamente no formato `\date{AAAA-MM-DD}` (ex: `\date{2026-10-23}`). O template extrai o dia, mês por extenso e ano automaticamente.
- **Orientador e Coorientador**:
  - `\orientadorficha{Nome}` e `\orientadorfichainverso{Sobrenome, Nome}`
  - O bloco de coorientador é opcional e vem comentado por padrão; descomente apenas se houver coorientador.

---

## 8. Citações e Referências

O template adota o sistema **Autor-Data** configurado em conformidade com as exigências do PPGT:

- **Citação Narrativa / Integrada ao texto**: `\citet{chave}`  
  *Exemplo:* `Segundo \citet{davis2004}...` $\rightarrow$ *Segundo Davis (2004)...*
- **Citação Parentética (fim de frase)**: `\citep{chave}`  
  *Exemplo:* `...conforme a literatura \citep{davis2004}.` $\rightarrow$ *...conforme a literatura (DAVIS, 2004).*
- **Base Limpa**: Todas as referências em `bibliografia/referencias.bib` são exemplos didáticos. Você pode apagar seu conteúdo e colar suas próprias referências exportadas do Zotero, Mendeley ou Google Acadêmico.

Para mais informações, consulte o guia completo no arquivo `manual-usuario.tex` ou o arquivo `bibliografia/referencias.bib`.

---

## 9. Autoria

- **Autor original da base FT-UnB**: [Prof. D.Sc. Geovany Araújo Borges (UnB)](https://lara.unb.br/~gaborges/).
- **Adaptação do modelo para o PPGT e adequação ao Modelo Oficial de Dissertação/Tese (.docx)**: [Gabriel Amaro Baxto](https://github.com/ParaFoxy-xto).
- **Adequação às Normas PPGT, Migração para Biber e Documentação (2026)**: [Samuel Seixas Martin](https://github.com/zaymuel).
- **Colaboradores históricos do modelo FT-UnB**: Nathalie Pinheiro, André Calmon, Renan Utida, [Manoel Campos da Silva Filho](https://github.com/manoelcampos).

## 10. Licença e Direitos de Uso

Este projeto está licenciado sob a **[Creative Commons Atribuição-NãoComercial 4.0 Internacional (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/deed.pt-br)**.

### Você tem o direito de

- **Compartilhar:** copiar e redistribuir o material em qualquer suporte ou formato.

- **Adaptar:** remixar, transformar e criar a partir do material.

### De acordo com os seguintes termos

- **Atribuição (`BY`):** Você deve dar o crédito apropriado ao(s) autor(es), prover um link para a licença e indicar se foram feitas alterações.

- **NãoComercial (`NC`):** Você **não pode** usar o material para fins comerciais.
- **Sem restrições adicionais:** Você não pode aplicar termos jurídicos ou medidas tecnológicas que restrinjam outros de fazerem algo que a licença permita.
