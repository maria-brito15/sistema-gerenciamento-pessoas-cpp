# Sistema de gerenciamento de pessoas

**Português** · [English](README.en.md)

Sistema de terminal em C++ para cadastrar, pesquisar e listar alunos e professores, com herança, polimorfismo e persistência em arquivos.

![C++ 17](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)

## Funcionalidades

- Cadastro de alunos (com matrícula) e professores (com titulação)
- Pesquisa por parte do nome ou por CPF
- Listagem geral ou por categoria
- Consulta de aniversariantes por mês
- Validação de CPF e de datas, incluindo anos bissextos
- Dados salvos em arquivos de texto e carregados ao iniciar

## Como executar

```bash
git clone https://github.com/maria-brito15/sistema-gerenciamento-pessoas-cpp.git
cd sistema-gerenciamento-pessoas-cpp
```

```bash
g++ -std=c++17 -o sistema main.cpp
./sistema
```

É preciso ter um compilador com suporte a C++17.

## Menu principal

| Opção | Ação |
|---|---|
| 0 | Salvar os dados |
| 1 | Cadastrar uma pessoa |
| 2 | Listar todas as pessoas |
| 3 | Pesquisar por nome |
| 4 | Pesquisar por CPF |
| 5 | Excluir uma pessoa |
| 6 | Apagar todos os cadastros |
| 7 | Ver aniversariantes do mês |
| 8 | Mostrar o status do programa |
| 9 | Sair |

## Classes

| Classe | Responsabilidade |
|---|---|
| `Pessoa` | Classe base, com nome, CPF e data de nascimento |
| `Aluno` e `Professor` | Herdam de `Pessoa` e acrescentam matrícula ou titulação |
| `Data` | Validação e formatação de datas |
| `Sistema` | Cadastro, pesquisa, listagem e exclusão |
| `GerenciamentoDados` | Leitura e gravação dos arquivos |
| `Utils` | Leitura de entradas e funções de tela |

## Armazenamento

Os dados ficam em `alunos.txt` e `professores.txt`, neste formato:

```
[quantidade de registros]
[nome]
[cpf]
[dia] [mês] [ano]
[matrícula ou titulação]
```

## Limites

- Até 100 alunos e 100 professores
- Datas entre os anos de 1900 e 2100

---

Desenvolvido por [Maria Brito](https://dudabrito.netlify.app/)
