[README.md](https://github.com/user-attachments/files/34391306/README.md)
<div align="center">

# 🌐 Editor GitHub Pages

### Crie, personalize e publique sites estáticos com uma experiência visual mais simples.

**Um projeto de editor desktop pensado para facilitar a manutenção de sites publicados no GitHub Pages — com foco em uma experiência no-code.**

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-f59e0b?style=flat-square)
![Python](https://img.shields.io/badge/linguagem-Python-3776AB?logo=python&logoColor=white&style=flat-square)
![PySide6](https://img.shields.io/badge/interface-PySide6-41CD52?style=flat-square)
![GitHub Pages](https://img.shields.io/badge/destino-GitHub%20Pages-181717?logo=github&style=flat-square)

[Visão geral](#-visão-geral) · [Funcionalidades planejadas](#-funcionalidades-planejadas) · [Instalação](#-ambiente-de-desenvolvimento) · [Roadmap](#-roadmap)

</div>

---

## ✨ Visão geral

O **Editor GitHub Pages** é um projeto em Python voltado à criação de uma ferramenta visual para editar e manter sites estáticos hospedados em repositórios GitHub.

A proposta é reduzir a necessidade de editar manualmente arquivos HTML e CSS nas tarefas mais comuns, oferecendo uma interface desktop para organizar conteúdos, visualizar mudanças e, futuramente, auxiliar no envio das atualizações ao GitHub.

> [!IMPORTANT]
> **Estado atual:** este repositório contém a estrutura inicial do projeto e o arquivo de dependências. Na versão pública analisada, `app.py` e `config.py` ainda não possuem implementação. As funcionalidades abaixo são **objetivos de desenvolvimento**, não recursos disponíveis nesta versão.

## 🎯 Para quem é

- Pessoas que mantêm sites estáticos e desejam um fluxo de edição mais visual.
- Criadores e pequenos negócios que publicam páginas pelo GitHub Pages.
- Desenvolvedores que queiram evoluir uma ferramenta desktop de edição e publicação.

## 🧩 Funcionalidades planejadas

| Área | Proposta |
| --- | --- |
| **Edição visual** | Modificar textos, imagens e conteúdos de páginas sem trabalhar diretamente no código para cada alteração. |
| **Gerenciamento de projetos** | Abrir e organizar arquivos de um site estático. |
| **Pré-visualização** | Conferir alterações antes da publicação. |
| **Integração com Git** | Acompanhar mudanças e preparar commits com segurança. |
| **Publicação** | Simplificar o envio de atualizações para repositórios usados no GitHub Pages. |
| **Monitoramento de arquivos** | Detectar mudanças locais e atualizar o estado do projeto. |

Essas funcionalidades estão sujeitas à implementação e validação técnica.

## 🛠️ Tecnologias

O arquivo `requirements.txt` inclui dependências relacionadas a:

- **Python** — linguagem principal.
- **PySide6** — construção da interface gráfica desktop.
- **GitPython** — integração programática com repositórios Git.
- **Beautiful Soup e lxml** — processamento de HTML/XML.
- **Pillow** — manipulação de imagens.
- **watchdog** — monitoramento de alterações em arquivos.
- **PyInstaller** — apoio à geração de executáveis.

A presença de uma dependência não significa que o recurso correspondente já esteja implementado.

## 📁 Estrutura do repositório

```text
editor-github-pages/
├── models/             # Modelos e estruturas de dados
├── services/           # Serviços e integrações
├── ui/                 # Componentes da interface
├── utils/              # Funções auxiliares
├── app.py              # Ponto de entrada previsto
├── config.py           # Configurações do projeto
├── requirements.txt    # Dependências Python
├── .gitignore          # Arquivos ignorados pelo Git
└── README.md           # Documentação
```

A organização acima representa a estrutura disponível no repositório; os papéis descritos indicam a finalidade prevista das pastas.

## 🚀 Ambiente de desenvolvimento

As instruções abaixo preparam o ambiente local. **Elas ainda não representam uma instalação de aplicativo funcional**, pois o ponto de entrada precisa ser implementado.

### Pré-requisitos

- Python instalado, em versão compatível com as dependências declaradas.
- Git instalado.
- Acesso à internet para instalar os pacotes na primeira configuração.

### 1. Clone o repositório

```bash
git clone https://github.com/matheusmerria-hue/editor-github-pages.git
cd editor-github-pages
```

### 2. Crie um ambiente virtual

No Windows (PowerShell):

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 3. Instale as dependências

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4. Execute quando o aplicativo estiver implementado

O ponto de entrada previsto é:

```powershell
python app.py
```

> **Atenção:** na versão inicial publicada, `app.py` está vazio; por isso, esse comando ainda não inicia uma interface gráfica.

## 🗺️ Roadmap

- [ ] Implementar a janela principal e a navegação do aplicativo.
- [ ] Abrir e gerenciar projetos locais de sites estáticos.
- [ ] Ler e editar conteúdos HTML com preservação da estrutura.
- [ ] Adicionar controles visuais de edição e pré-visualização.
- [ ] Detectar alterações e apresentar um resumo antes de salvar.
- [ ] Integrar operações Git de forma segura.
- [ ] Implementar fluxo de publicação para repositórios GitHub Pages.
- [ ] Tratar erros, autenticação e conflitos de sincronização.
- [ ] Criar testes automatizados e validar os fluxos principais.
- [ ] Preparar distribuição para Windows e documentação de uso.

## 🔐 Segurança e publicação

O **GitHub Pages** publica conteúdo estático. O editor proposto é um aplicativo local em Python; ele não é executado pelo GitHub Pages.

Ao implementar a integração com o GitHub, o projeto deverá:

- Evitar gravar tokens ou senhas diretamente no código-fonte.
- Solicitar apenas as permissões necessárias.
- Mostrar as alterações antes de criar commits ou fazer push.
- Tratar conflitos sem sobrescrever trabalho remoto silenciosamente.
- Preservar arquivos originais e oferecer mecanismos de recuperação.

## 🤝 Como contribuir

Sugestões, correções e propostas de melhoria podem ser registradas em [Issues](https://github.com/matheusmerria-hue/editor-github-pages/issues).

Para contribuir com código:

1. Crie um fork do repositório.
2. Desenvolva sua alteração em uma branch dedicada.
3. Descreva como a mudança foi testada.
4. Abra um pull request com as modificações.

## 📄 Licença

**Ainda não foi identificado um arquivo de licença neste repositório.** Até que uma licença seja adicionada, não presuma autorização para reutilização ou redistribuição do código fora das permissões legais aplicáveis.

## 🔗 Links úteis

- [Repositório do projeto](https://github.com/matheusmerria-hue/editor-github-pages)
- [Documentação do GitHub Pages](https://docs.github.com/pt/pages)
- [Documentação do PySide6](https://doc.qt.io/qtforpython-6/)

---

<div align="center">

**Editor GitHub Pages** · Uma base para tornar a edição de sites estáticos mais acessível.

</div>
