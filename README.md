# Segurança de Aplicações Web e APIs

Material de referência sobre segurança de aplicações web e APIs, em duas formas: um guia de treinamento para pessoas e um padrão de regras para agentes de IA que escrevem ou revisam código.

O conteúdo vale para qualquer linguagem, framework ou arquitetura.

## Arquivos

| Arquivo | Para quem | O que contém |
|---|---|---|
| `Guia de Seguranca de Aplicacoes Web e APIs.pdf` | Equipes de desenvolvimento, QA, arquitetura e infraestrutura | Como um atacante pensa, a anatomia de um ataque encadeado, 50 vulnerabilidades com prevenção e verificação, princípios, checklist e roteiro de testes |
| `GUIA-SEGURANCA-WEB-APIS.md` | As mesmas equipes | O mesmo conteúdo do guia em Markdown, para ler e pesquisar direto no repositório |
| `PADRAO-SEGURANCA-AGENTE.md` | Agentes de IA de programação | 91 regras identificadas (AUTH, SESS, AUTHZ, INPUT, WEB, FILE, RATE, INFO, CRYPTO, DEP, LOG, INTEG, INFRA, DESIGN), 27 testes obrigatórios, procedimento de auditoria para projetos existentes e checklist de conclusão |

As vulnerabilidades são classificadas por CWE, OWASP Top 10 Web 2025 e OWASP API Security Top 10 2023.

## Como usar o guia em treinamento

- Os capítulos 2 e 3 funcionam como primeira sessão para toda a equipe.
- Os capítulos 5 a 12 (catálogo) podem ser divididos por tema em sessões curtas.
- Os capítulos 14 e 15 (checklist e roteiro de testes) servem de consulta no dia a dia.

## Como ligar o padrão a um agente de IA

O princípio é o mesmo em qualquer ferramenta: o arquivo `PADRAO-SEGURANCA-AGENTE.md` fica dentro do repositório do projeto, e o arquivo de instruções que o agente lê automaticamente manda segui-lo.

### 1. Copiar o arquivo para o projeto

Coloque o arquivo em uma pasta estável do repositório, por exemplo:

```
docs/seguranca/PADRAO-SEGURANCA-AGENTE.md
```

Versionar o arquivo junto com o código garante que todas as pessoas e todos os agentes usem a mesma edição do padrão.

### 2. Referenciar no arquivo de instruções do agente

Cada ferramenta lê um arquivo diferente. Use o que corresponde à sua:

| Ferramenta | Arquivo de instruções |
|---|---|
| Claude Code | `CLAUDE.md` na raiz do projeto |
| Agentes que seguem a convenção AGENTS.md (Codex e outros) | `AGENTS.md` na raiz do projeto |
| Cursor | um arquivo de regra em `.cursor/rules/` |
| GitHub Copilot | `.github/copilot-instructions.md` |
| Agente próprio, via API | o prompt de sistema |

Trecho sugerido para o arquivo de instruções:

```markdown
## Segurança

Este projeto segue o padrão em docs/seguranca/PADRAO-SEGURANCA-AGENTE.md.
Leia esse arquivo antes de criar ou alterar qualquer endpoint, fluxo de
autenticação, consulta a banco de dados, upload, integração ou configuração
de infraestrutura. As regras dele têm o mesmo peso dos requisitos funcionais.
Ao concluir uma tarefa, percorra o checklist da seção 7 e informe na entrega
as regras que não puderam ser cumpridas e o motivo.
```

No Claude Code, o `CLAUDE.md` também aceita importar o arquivo inteiro com a linha `@docs/seguranca/PADRAO-SEGURANCA-AGENTE.md`. Assim o padrão é carregado em todas as sessões, ao custo de ocupar parte do contexto do agente (o arquivo tem cerca de 50 KB). A referência por caminho, como no trecho acima, ocupa menos contexto e deixa a leitura para quando o agente trabalha em código sensível.

Em um agente próprio, o conteúdo do arquivo pode ser incluído diretamente no prompt de sistema.

### 3. Pedir o que você precisa

Projeto ou funcionalidade nova:

```
Implemente o cadastro de usuários seguindo o padrão de segurança do projeto.
Entregue também os testes de segurança da seção 5 que se aplicam.
```

Projeto existente:

```
Audite este projeto seguindo o procedimento da seção 6 do padrão de segurança.
Comece pelo inventário e pela matriz de acesso e me entregue o relatório de
achados antes de corrigir qualquer coisa.
```

Revisão de uma alteração:

```
Revise esta alteração contra o padrão de segurança e liste, por ID de regra,
o que está em desacordo.
```

### 4. Conferir o resultado

- O agente cita as regras pelo ID (por exemplo, AUTHZ-02), o que permite conferir cada ponto no padrão.
- Os testes da seção 5 do padrão devem entrar no pipeline do projeto, para que uma regressão seja detectada sem depender do agente.
- Controles que ficam fora do código (WAF, MFA, configuração de servidor) são listados pelo agente na entrega e precisam ser feitos pela equipe.

## Autoria e licença

Autor: Dolglas Mesquita.

Este material é distribuído sob a licença [Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.pt-br). Você pode copiar, compartilhar e adaptar o conteúdo, inclusive para uso comercial, desde que cite o autor e indique as alterações feitas. O texto legal completo está no arquivo `LICENSE`.

Os cenários e exemplos são genéricos e foram construídos para fins didáticos.

## Limites deste material

- A severidade indicada para cada vulnerabilidade é típica. A severidade real depende dos dados que o sistema guarda e do quanto ele está exposto.
- O padrão reduz a chance de falhas conhecidas, mas não substitui revisão de código por pessoas nem testes de intrusão periódicos.
- Testes ofensivos só devem ser executados em ambientes da própria organização, com autorização formal.
- As classificações OWASP mudam a cada edição. Revise o mapeamento quando sair uma nova.
