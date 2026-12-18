# Segurança de Aplicações Web e APIs

**Guia de treinamento para equipes de tecnologia**

Como um atacante pensa, como as falhas se encadeiam, as principais vulnerabilidades e como evitar cada uma.

Dolglas Mesquita · Licença CC BY 4.0 · Versão 1.0 · Dezembro de 2026

## Sumário

1. Sobre este guia
2. Como um atacante pensa
3. Anatomia de um ataque
4. Mapa das vulnerabilidades
5. Autenticação e sessão
6. Controle de acesso
7. Injeção e tratamento de entradas
8. Ataques no navegador
9. Arquivos e requisições feitas pelo servidor
10. Disponibilidade e abuso de recursos
11. Configuração, criptografia e infraestrutura
12. Design, integrações e monitoramento
13. Os princípios por trás das correções
14. Checklist de controles
15. Roteiro de testes
16. Segurança no ciclo de desenvolvimento
17. Glossário
18. Referências para aprofundamento

## 1. Sobre este guia

Este guia reúne o que uma equipe precisa saber para construir e manter aplicações web e APIs seguras. Ele explica como um atacante escolhe e estuda um alvo, como falhas aparentemente pequenas se combinam até o comprometimento total de um sistema, quais são as vulnerabilidades mais comuns e como evitar cada uma.

O conteúdo vale para qualquer linguagem, framework ou arquitetura. Os cenários e exemplos são genéricos e foram construídos para fins didáticos. Os exemplos de código são curtos e servem apenas para ilustrar a ideia.

**Para quem é.** Desenvolvedores, QAs, arquitetos, líderes técnicos e times de infraestrutura. Não é preciso experiência prévia em segurança.

**Como está organizado.**

- **Capítulo 2**: como um atacante pensa e quais referenciais o mercado usa para classificar riscos.
- **Capítulo 3**: a anatomia de um ataque, passo a passo, mostrando o encadeamento das falhas.
- **Capítulo 4**: o mapa de todas as vulnerabilidades tratadas no guia.
- **Capítulos 5 a 12**: o catálogo de vulnerabilidades, agrupado por tema. Cada ficha traz: o que é, como é explorada, impacto, como prevenir e como verificar.
- **Capítulos 13 e 14**: os princípios que evitam todas elas e um checklist de controles.
- **Capítulo 15**: um roteiro de testes para aplicar em qualquer sistema.
- **Capítulo 16**: como levar tudo isso para o ciclo de desenvolvimento.

**Como usar em treinamento.** Os capítulos 2 e 3 funcionam bem como uma primeira sessão para toda a equipe. O catálogo pode ser dividido por tema em sessões curtas. O checklist e o roteiro de testes servem como material de consulta no dia a dia.

> **Uso responsável**
> As técnicas descritas servem para proteger sistemas. Só execute testes em ambientes que pertencem à sua organização, com autorização formal e, de preferência, em homologação. Alguns testes, como os de negação de serviço, derrubam a aplicação.

**Autoria e licença.** Autor: Dolglas Mesquita. Este material é distribuído sob a licença Creative Commons Atribuição 4.0 Internacional (CC BY 4.0): pode ser copiado, compartilhado e adaptado, inclusive para uso comercial, desde que o autor seja citado e as alterações sejam indicadas. Texto da licença: creativecommons.org/licenses/by/4.0/deed.pt-br

## 2. Como um atacante pensa

### 2.1 Segurança orientada a risco de negócio

A pergunta central da segurança não é "quais falhas técnicas existem?", e sim "como alguém pode prejudicar o negócio através deste sistema?". Antes de projetar ou testar, vale levantar o contexto: o que o sistema entrega, quem são os clientes, de onde vem a receita, quais dados ele guarda e o que ele representa para quem quer atacá-lo.

Dessa visão saem dois grupos de falhas:

- **Falhas técnicas**: não dependem do que o sistema faz. Estão na infraestrutura, nas tecnologias e nas configurações, e se repetem em qualquer aplicação web.
- **Falhas de lógica de negócio**: dependem das regras do sistema. Só são encontradas por quem entende o que cada fluxo deveria permitir, e costumam levar a fraudes.

Um scanner automático encontra parte das falhas técnicas. As de lógica de negócio só aparecem quando alguém entende o fluxo e pergunta "e se eu fizer isso em nome de outro cliente?".

### 2.2 Perfis de atacantes

Nem todo sistema precisa se defender do mesmo adversário. A modelagem de ameaças costuma separar os atacantes pela motivação e pela capacidade:

| Perfil | Motivação | Como atua |
|---|---|---|
| Oportunista | Curiosidade, reputação ou ganho fácil | Não escolhe o alvo: varre a internet com ferramentas prontas em busca de falhas conhecidas e sistemas mal configurados. |
| Cibercriminoso | Dinheiro | Extorsão, fraude e venda de dados. Usa credenciais vazadas, phishing e ransomware, e escolhe os alvos pelo retorno esperado. |
| Hacktivista | Causa política ou ideológica | Busca exposição: derruba serviços, altera páginas e divulga dados. |
| Agente interno | Ganho pessoal, vingança ou descuido | Funcionário, ex-funcionário ou parceiro que já tem acesso legítimo e conhece o sistema por dentro. |
| Grupo avançado e persistente | Espionagem industrial ou governamental | Tem tempo e recursos. Age de forma furtiva, mantém o acesso por longos períodos e pode usar falhas ainda desconhecidas (0-day). |

Para decidir quais perfis são ameaças realistas para o seu sistema, considere o que ele guarda, quanto isso vale para cada perfil e quanto esforço a invasão exigiria. A resposta orienta quanto investir em cada defesa.

> **Lição**
> Sistemas que concentram dados de muitos clientes são alvos preferenciais: uma única invasão rende dados de várias organizações. Quanto maior a empresa e o volume de dados sensíveis, mais atraente o alvo.

### 2.3 O que o atacante quer

Os objetivos se repetem em praticamente qualquer aplicação corporativa:

- **Alterar dados sem autorização**, comprometendo a integridade do que os usuários veem.
- **Exfiltrar informações** (dados de clientes, e-mails, senhas ou hashes) para vender, extorquir ou usar em outros ataques.
- **Causar indisponibilidade**, impedindo o uso por usuários legítimos.
- **Causar prejuízo financeiro, competitivo ou de reputação** à empresa e aos clientes dela.

> **Você é um elo da cadeia de suprimentos**
> O alvo final pode não ser a sua empresa, e sim os seus clientes. Um sistema com dados cadastrais, histórico de relacionamento e contatos dá ao atacante tudo o que ele precisa para se passar por um funcionário seu e enganar o cliente. Proteger o sistema é também proteger quem confia nele.

### 2.4 Referenciais de mercado

- **OWASP Top 10 Web** e **OWASP API Security Top 10**: as listas dos riscos mais comuns em aplicações web e APIs.
- **CWE**: catálogo que dá um identificador a cada tipo de fraqueza de software.
- **CVSS**: sistema de pontuação de severidade de vulnerabilidades.
- **OSSTMM**: metodologia de auditoria de segurança de sistemas.
- **OWASP ASVS** e **OWASP Web Security Testing Guide**: requisitos de verificação e roteiro de testes detalhados.

| Web | OWASP Top 10 Web 2025 | API | OWASP API Top 10 2023 |
|---|---|---|---|
| A01 | Broken Access Control | API1 | Broken Object Level Authorization |
| A02 | Security Misconfiguration | API2 | Broken Authentication |
| A03 | Software Supply Chain Failures | API3 | Broken Object Property Level Authorization |
| A04 | Cryptographic Failures | API4 | Unrestricted Resource Consumption |
| A05 | Injection | API5 | Broken Function Level Authorization |
| A06 | Insecure Design | API6 | Unrestricted Access to Sensitive Business Flows |
| A07 | Authentication Failures | API7 | Server Side Request Forgery |
| A08 | Software or Data Integrity Failures | API8 | Security Misconfiguration |
| A09 | Security Logging and Alerting Failures | API9 | Improper Inventory Management |
| A10 | Mishandling of Exceptional Conditions | API10 | Unsafe Consumption of APIs |

A OWASP publica novas edições periodicamente. As categorias mudam de nome e de posição, mas os riscos de fundo são os mesmos. Este guia usa as edições acima como referência de classificação. Em relação à edição de 2021 do Top 10 Web, a de 2025 incorporou SSRF ao controle de acesso (A01), ampliou "componentes vulneráveis" para falhas na cadeia de suprimentos de software (A03) e criou a categoria de tratamento incorreto de condições excepcionais (A10). Quem ainda usa relatórios classificados pela edição de 2021 encontra os mesmos riscos sob outros números.

**Sobre o CVSS.** A pontuação vai de 0 a 10 e define a severidade:

| Pontuação | Severidade |
|---|---|
| 9.0 a 10.0 | Crítica |
| 7.0 a 8.9 | Alta |
| 4.0 a 6.9 | Média |
| 0.1 a 3.9 | Baixa |

O cálculo considera o vetor de ataque (internet, rede local, acesso físico), a complexidade, os privilégios necessários, a necessidade de interação de um usuário, o alcance do dano e o impacto em confidencialidade, integridade e disponibilidade. **A nota não é fixa por tipo de falha**: depende do ambiente. Por isso este guia indica uma **severidade típica** para cada vulnerabilidade, que deve ser reavaliada no contexto de cada sistema.

## 3. Anatomia de um ataque

Vulnerabilidades raramente agem sozinhas. O comprometimento total de um sistema costuma vir do **encadeamento** de várias falhas, algumas delas consideradas pequenas. Este capítulo acompanha, do ponto de vista do atacante, um cenário representativo contra uma aplicação web multicliente: um frontend que roda no navegador (SPA) e uma API autenticada por token. Todas as técnicas são usadas em ataques e em testes de intrusão reais.

### 3.1 Fase 1: reconhecimento externo, sem credenciais

O atacante começa sem nenhum login. O objetivo é entender do que a aplicação é feita.

- **Fingerprint de tecnologia.** Cabeçalhos das respostas HTTP e páginas de erro revelam o servidor web, sua versão e o framework. A partir disso deduz-se até o sistema operacional.
- **Leitura dos arquivos JavaScript.** Em uma SPA, o código do frontend é público. Os arquivos contêm a lista de rotas da API, os métodos HTTP e o formato dos dados enviados. Mesmo sem login, o atacante obtém o mapa da aplicação.
- **Pesquisa em fontes abertas (OSINT).** Buscadores e redes sociais profissionais fornecem nomes de funcionários. Conhecendo o padrão de formação dos endereços de e-mail de uma empresa (por exemplo, nome.sobrenome), é possível gerar listas de logins prováveis.
- **Mapeamento de infraestrutura.** Endereços IP, registros DNS, aplicações correlatas e, principalmente, a presença ou ausência de camadas de proteção como WAF e rate limiting.

> **Lição**
> Parta do princípio de que o atacante conhece todas as suas rotas, os campos de cada requisição e os logins dos seus usuários. Esconder uma rota não a protege: o que protege é a verificação feita no servidor.

### 3.2 Fase 2: abusando da falta de proteções básicas

Sem WAF e sem limite de requisições, três ataques ficam triviais:

- **Negação de serviço (DoS).** Um volume alto de requisições sobrecarrega aplicação e banco de dados e deixa o sistema indisponível para todos.
- **Inundação de e-mails.** Se o endpoint de redefinição de senha aceita chamadas ilimitadas, o atacante dispara quantos e-mails quiser para qualquer usuário. Isso gera custo no provedor de e-mail, incomoda usuários e pode levar o domínio a ser classificado como spam.
- **Enumeração de usuários.** Se login e redefinição de senha respondem de forma diferente quando o e-mail existe e quando não existe, o atacante confirma, por tentativa e erro, quais contas são reais.

Com a lista de contas válidas vêm os ataques de senha: **brute force** (muitas senhas contra uma conta) e **password spraying** (poucas senhas comuns contra muitas contas). Sem limite de tentativas, sem detecção de tráfego anômalo e sem segundo fator, nada os impede.

Esses ataques funcionam, mas dependem da força das senhas e do tempo, e um ataque longo pode ser notado nos logs. Um atacante determinado procura um caminho mais garantido e mais discreto.

### 3.3 Fase 3: quebra do perímetro de autenticação

A expectativa é simples: com exceção de login e redefinição de senha, qualquer endpoint chamado sem token deve responder 401. O atacante testa cada rota do mapa obtido na fase 1 e procura as que processam a requisição sem token. Basta uma, se for a certa. Imagine que seja o endpoint de **criação de usuário**:

1. Abrir a página da aplicação sem fazer login e inspecionar os arquivos JavaScript até localizar a lista de endpoints da API.
2. Identificar a rota de criação de usuário e confirmar que ela responde sem autenticação.
3. Descobrir o corpo esperado da requisição lendo o código da tela que usa essa rota: os valores padrão do formulário mostram cada campo e seu formato.
4. Obter os dados que faltam, como identificadores internos, em outros endpoints que também respondam sem token.
5. Enviar a requisição e criar um usuário com perfil de administrador dentro do ambiente de um cliente qualquer.
6. Concluir o cadastro repetindo manualmente as chamadas que a tela faria, por exemplo a que envia o link de definição de senha.

Resultado: uma conta de administrador válida, em qualquer cliente, sem possuir nenhuma credencial.

> **Lição**
> O fato de a aplicação não oferecer cadastro público não protege nada. A tela não existe, mas o endpoint sim. Autenticação precisa ser a regra aplicada a tudo por padrão, com exceções declaradas, e não algo que o desenvolvedor lembra de adicionar em cada rota.

### 3.4 Fase 4: dentro da aplicação, sem controle de acesso

Com um token válido, duas falhas costumam se combinar.

**Autorização inexistente.** O servidor verifica apenas se o token está assinado e dentro da validade. Não verifica a qual cliente o usuário pertence nem qual é o perfil dele. Qualquer token executa qualquer operação.

**Identidade vinda do corpo da requisição.** Alguns endpoints usam um campo enviado pelo cliente, como um e-mail, para decidir em nome de quem a ação será feita. Trocando o valor, o atacante age em nome de outra pessoa.

Juntas, elas permitem:

- **Escalada vertical de privilégio**: um usuário de perfil limitado altera o próprio perfil para administrador, enviando uma requisição de atualização com o campo de perfil modificado.
- **Escalada horizontal de privilégio** (a mais grave): ler e modificar dados de outros clientes.
- **Coleta em massa por identificador sequencial**: incrementando o número do identificador na URL (1, 2, 3...), o atacante percorre todos os registros da plataforma e baixa todos os anexos.

Aqui a enumeração de usuários deixa de ser tentativa e erro: a própria API entrega a lista exata de e-mails, permitindo priorizar os alvos mais valiosos.

### 3.5 Fase 5: atacando os usuários pelo navegador

Se um campo de texto não é tratado, o atacante grava nele um script, que fica armazenado e passa a ser executado no navegador de quem abrir aquele registro. É o **XSS armazenado**. Dois usos comuns:

- **Roubo de sessão.** Se o token fica guardado no localStorage, qualquer script da página consegue lê-lo e enviá-lo ao atacante.
- **Captura de senha.** O script desenha uma tela falsa sobre a página verdadeira, pedindo a senha "para liberar o conteúdo". A senha digitada vai para o servidor do atacante. Como muitas pessoas reutilizam senhas, isso pode dar acesso ao e-mail corporativo da vítima e a outros sistemas.

Com a autorização quebrada, o atacante cria esses registros adulterados em nome de qualquer cliente, para qualquer usuário, em escala.

### 3.6 Fase 6: engenharia social com dados reais

Com acesso a registros internos, históricos, telefones e nomes de responsáveis, o atacante consegue se passar por um funcionário da empresa. Um roteiro típico: provocar um problema real na conta de um usuário pela API e, em seguida, entrar em contato com ele oferecendo ajuda, pedindo um pagamento, uma senha ou acesso remoto para "resolver o problema".

Se os logs de auditoria puderem ser escritos pelo cliente, o atacante ainda insere registros falsos em nome de terceiros, fabricando evidências que sustentam a história.

### 3.7 Fase 7: acesso direto ao banco de dados

Por fim, se algum endpoint monta consultas SQL concatenando valores enviados pelo usuário, o atacante usa **SQL Injection** para ler a estrutura do banco, extrair credenciais e dados de clientes, alterar e apagar registros.

Quando a API não devolve o resultado da consulta injetada, a extração é feita por um canal lateral (técnica *out-of-band*): o banco de dados é induzido a enviar os dados para fora por DNS ou HTTP. A falha não aparece na tela, mas é total.

### 3.8 O que a cadeia ensina

| Falha "pequena" | O que ela viabiliza |
|---|---|
| Cabeçalhos revelando versões | Ataques direcionados à tecnologia exata |
| Padrão de e-mail público | Listas de alvos para ataques de senha |
| Mensagens de login diferentes | Confirmação de contas válidas |
| Sem limite de requisições | DoS, brute force, inundação de e-mails |
| Rotas visíveis no JavaScript | Descoberta dos endpoints sem autenticação |
| Um endpoint sem autenticação | Conta de administrador em qualquer cliente |
| Token válido sem checagem de dono | Acesso aos dados de todos os clientes |
| Campo de texto sem tratamento | Roubo de sessões e senhas de usuários |

> **Lição central**
> Severidade isolada engana. Uma falha "baixa" pode ser o degrau que torna uma falha crítica explorável. E o inverso também vale: cada camada de defesa que funciona quebra a cadeia. Por isso a defesa é feita em profundidade, com várias camadas independentes.

## 4. Mapa das vulnerabilidades

Os capítulos 5 a 12 detalham cada item desta tabela. A severidade típica é um ponto de partida: reavalie conforme os dados que o seu sistema guarda e o quanto ele está exposto.

| Ref. | Vulnerabilidade | CWE | OWASP | Severidade típica |
|---|---|---|---|---|
| 5.1 | Ausência de autenticação em funções críticas | 306 | A07 / API2 | Crítica |
| 5.2 | Enumeração de usuários | 204 | A07 / API2 | Alta |
| 5.3 | Brute force e credential stuffing | 307 | A07 / API2 | Média |
| 5.4 | Password spraying | 307 | A07 / API2 | Média |
| 5.5 | Ausência de MFA | 308 | A07 / API2 | Alta |
| 5.6 | Senhas fracas e armazenamento inseguro de senhas | 521, 916 | A04, A07 | Alta |
| 5.7 | Recuperação de conta insegura | 640 | A07 / API2 | Alta |
| 5.8 | Falhas na validação de tokens | 347 | A07 / API2 | Crítica |
| 5.9 | Ausência de revogação de tokens | 613 | A07 / API2 | Baixa |
| 5.10 | Sessão e cookies inseguros | 384, 614, 1004 | A07 | Média |
| 6.1 | Autorização por objeto ausente (BOLA / IDOR) | 639 | A01 / API1 | Crítica |
| 6.2 | Autorização por função ausente | 862, 863 | A01 / API5 | Crítica |
| 6.3 | Elevação de privilégios e mass assignment | 269, 915 | A01 / API3 | Alta |
| 6.4 | Identidade definida pelo cliente | 807 | A06 / API1 | Alta |
| 6.5 | Exposição excessiva de dados na resposta | 213 | A01 / API3 | Média |
| 7.1 | SQL Injection | 89 | A05 | Crítica |
| 7.2 | NoSQL Injection | 943 | A05 | Alta |
| 7.3 | Injeção de comandos do sistema operacional | 78 | A05 | Crítica |
| 7.4 | Injeção em templates (SSTI) | 1336 | A05 | Crítica |
| 7.5 | XML External Entity (XXE) | 611 | A02 | Alta |
| 7.6 | Desserialização insegura | 502 | A08 | Crítica |
| 7.7 | Injeção de cabeçalhos (CRLF) e de logs | 93, 117 | A05, A09 | Média |
| 7.8 | Falta de validação de entradas | 20 | A05 / API8 | Média |
| 8.1 | Cross-Site Scripting (XSS) | 79 | A05 | Alta |
| 8.2 | Cross-Site Request Forgery (CSRF) | 352 | A01 | Alta |
| 8.3 | Clickjacking | 1021 | A02 | Média |
| 8.4 | Redirecionamento aberto | 601 | A01 | Média |
| 8.5 | CORS mal configurado | 942 | A02 / API8 | Alta |
| 8.6 | Cabeçalhos de segurança ausentes | 693 | A02 / API8 | Média |
| 8.7 | Dados sensíveis no navegador | 922 | A06 | Média |
| 9.1 | Upload irrestrito de arquivos | 434 | A06 / API8 | Alta |
| 9.2 | Path traversal e inclusão de arquivos | 22 | A01 | Alta |
| 9.3 | Server-Side Request Forgery (SSRF) | 918 | A01 / API7 | Alta |
| 10.1 | Negação de serviço (DoS) | 400 | A06 / API4 | Alta |
| 10.2 | Rate limiting ausente | 770, 799 | A06 / API4 | Alta |
| 10.3 | Envio descontrolado de mensagens | 799 | A06 / API4 | Baixa |
| 10.4 | Expressões regulares vulneráveis (ReDoS) | 1333 | A06 | Média |
| 10.5 | Condições de corrida | 362 | A06 | Alta |
| 10.6 | Abuso de regras de negócio | 840 | A06 / API6 | Alta |
| 11.1 | Ausência de WAF | 693 | A02 / API8 | Alta |
| 11.2 | Exposição de informações técnicas | 209 | A02, A10 / API8 | Média |
| 11.3 | Falhas criptográficas | 319, 327 | A04 | Alta |
| 11.4 | Segredos expostos e credenciais padrão | 798 | A02, A07 | Crítica |
| 11.5 | Componentes vulneráveis e cadeia de suprimentos | 1395 | A03, A08 | Alta |
| 11.6 | Configuração insegura e recursos esquecidos | 489, 538 | A02 / API9 | Alta |
| 11.7 | Privilégios excessivos no banco de dados | 250 | A02 | Média |
| 12.1 | Design inseguro | 657 | A06 | Média |
| 12.2 | Auditoria manipulável e monitoramento insuficiente | 778 | A09 | Média |
| 12.3 | Consumo inseguro de APIs de terceiros e webhooks | 345 | API10 | Média |
| 12.4 | Injeção de prompt em funcionalidades de IA | - | OWASP LLM | Alta |

> **Corrija a classe, não a ocorrência**
> Quando uma falha é encontrada em um endpoint, a mesma prática de código costuma estar espalhada pelo sistema. A correção deve ser sempre uma revisão de todos os pontos semelhantes.

## 5. Autenticação e sessão

Autenticação responde à pergunta "quem é você?". As falhas deste capítulo permitem entrar no sistema sem credenciais, descobrir ou adivinhar credenciais, ou continuar usando uma sessão que deveria ter acabado.

### 5.1 Ausência de autenticação em funções críticas

**Ficha:** CWE-306 · A07 / API2 · Severidade típica: Crítica

**O que é.** Endpoints que deveriam exigir login processam a requisição mesmo sem token de autenticação.

**Como é explorada.** O atacante obtém a lista de rotas (no JavaScript do frontend, na documentação da API ou por força bruta de nomes) e chama cada uma sem o cabeçalho de autorização. As que respondem com dados ou executam a ação estão abertas. Os alvos mais valiosos são criação e listagem de usuários, exportações e funções administrativas.

**Impacto.** Quebra completa do perímetro. Qualquer pessoa na internet lê dados, cria contas privilegiadas e altera registros.

**Como prevenir.**

- Configurar a autenticação de forma **global** no middleware. As rotas públicas são exceções explícitas, poucas e listadas em um só lugar.
- Validar o token em toda requisição protegida.
- Usar segredo de assinatura longo e aleatório, guardado em cofre de segredos.
- Auditar periodicamente a lista de endpoints.
- Ter **testes automatizados** que percorrem todas as rotas e falham se alguma rota não declarada como pública responder sem token.

**Como verificar.** Para cada rota, enviar a requisição sem token, com token inválido e com token expirado. O resultado esperado é sempre 401.

### 5.2 Enumeração de usuários

**Ficha:** CWE-204 · A07 / API2 · Severidade típica: Alta

**O que é.** Qualquer comportamento que permita descobrir quais contas existem no sistema.

**Como é explorada.** Por várias vias, que se somam:

1. **Respostas diferentes**: login, cadastro e redefinição de senha respondem de forma distinta para e-mail cadastrado e não cadastrado.
2. **Tempo de resposta**: o login de usuário inexistente é mais rápido, porque não há hash a comparar.
3. **Listagens**: endpoints que devolvem e-mails de outros usuários, como buscas e registros com o autor.

**Impacto.** A lista de contas válidas é o insumo de phishing, brute force, password spraying e engenharia social. Permite escolher os alvos de maior valor, como administradores.

**Como prevenir.**

- Resposta **idêntica** exista a conta ou não, no corpo e no código HTTP. Exemplos: "Usuário ou senha inválidos" e "Se o e-mail estiver cadastrado, você receberá as instruções".
- Igualar o **tempo de resposta**: diferenças constantes acima de 10 ms já permitem distinguir contas. Calcule o hash contra um valor fictício quando o usuário não existir, ou aplique um tempo mínimo fixo a toda tentativa.
- Ao mudar o algoritmo de hash ou o custo, garantir que credenciais antigas e novas levem o mesmo tempo.
- Aplicar menor privilégio nas listagens: ninguém vê usuários fora do próprio escopo.

**Como verificar.** Comparar corpo, código HTTP e tempo médio das respostas de login, cadastro e redefinição de senha para um e-mail existente e um inexistente.

### 5.3 Brute force e credential stuffing

**Ficha:** CWE-307 · A07 / API2 · Severidade típica: Média

**O que é.** Brute force são tentativas automatizadas de adivinhar a senha de **uma** conta. Credential stuffing é testar pares de e-mail e senha vazados de outros serviços, apostando na reutilização de senhas.

**Impacto.** Comprometimento de contas. A chance de sucesso cresce com senhas fracas, padrões previsíveis e senhas já expostas em vazamentos.

**Como prevenir.**

- Limitar tentativas por conta e por IP, com atraso progressivo ou bloqueio temporário. Evitar bloqueio permanente, que pode ser usado para travar contas de terceiros.
- **Registrar e monitorar** tentativas de login, com e sem sucesso.
- MFA.
- CAPTCHA após algumas falhas.
- Recusar senhas presentes em vazamentos conhecidos.
- WAF para identificar tráfego automatizado.

**Como verificar.** Enviar dezenas de tentativas de senha errada para a mesma conta e confirmar a limitação e o registro em log.

### 5.4 Password spraying

**Ficha:** CWE-307 · A07 / API2 · Severidade típica: Média

**O que é.** O inverso do brute force: poucas senhas muito comuns testadas em **muitas** contas. Como cada conta recebe poucas tentativas, o bloqueio por conta não percebe.

**Impacto.** Em uma base grande, é muito provável que alguém use uma senha comum. A lista de contas vem da enumeração de usuários.

**Como prevenir.**

- As mesmas medidas do brute force: rate limiting, WAF, monitoramento e MFA.
- Detectar o padrão característico: muitas falhas de login em contas diferentes vindas da mesma origem.
- Recusar senhas comuns já no cadastro, o que elimina a base do ataque.

**Como verificar.** De uma mesma origem, tentar uma única senha em várias contas e confirmar que o tráfego é limitado e gera alerta.

### 5.5 Ausência de MFA

**Ficha:** CWE-308 · A07 / API2 · Severidade típica: Alta

**O que é.** O acesso depende apenas de usuário e senha. Quem obtém a senha entra.

**Impacto.** Senhas vazam, são reutilizadas e são adivinhadas. Sem um segundo fator, uma credencial comprometida por qualquer meio dá acesso imediato.

**Como prevenir.**

- Oferecer MFA: aplicativo autenticador (TOTP), chave de segurança, ou código por e-mail ou SMS. Prefira TOTP ou chaves de segurança.
- Permitir que os administradores de cada cliente **tornem o MFA obrigatório** para seus usuários.
- Exigir MFA sempre para perfis administrativos.
- Limitar tentativas de código e tratar com cuidado a recuperação de acesso quando o usuário perde o segundo fator.

**Como verificar.** Confirmar que, com MFA ativo, o token de sessão só é emitido depois do segundo fator e que não existe endpoint alternativo que emita token sem ele.

### 5.6 Senhas fracas e armazenamento inseguro de senhas

**Ficha:** CWE-521, CWE-916 · A04, A07 · Severidade típica: Alta

**O que é.** Dois problemas relacionados: o sistema aceita senhas fáceis de adivinhar, e guarda as senhas de um jeito que permite recuperá-las se o banco vazar (texto puro, criptografia reversível ou hash rápido como MD5 e SHA-1).

**Como é explorada.** Senhas fracas caem em brute force e spraying. Com um banco vazado, hashes rápidos e sem salt são quebrados em massa com hardware comum e tabelas prontas.

**Impacto.** Comprometimento de todas as contas e, pela reutilização de senhas, de contas dos mesmos usuários em outros serviços.

**Como prevenir.**

- Exigir tamanho mínimo (12 caracteres é uma boa referência) e permitir senhas longas e frases.
- Recusar senhas comuns e senhas presentes em vazamentos conhecidos.
- Armazenar apenas com algoritmo próprio para senhas: **Argon2id**, bcrypt, scrypt ou PBKDF2, com salt único por usuário e custo ajustado.
- Nunca registrar senhas em log, nem enviá-las por e-mail.
- Nunca guardar senha de forma reversível.

**Como verificar.** Tentar cadastrar senhas como "123456" e "Senha@123". Inspecionar no banco o formato do hash armazenado.

### 5.7 Recuperação de conta insegura

**Ficha:** CWE-640 · A07 / API2 · Severidade típica: Alta

**O que é.** Falhas no fluxo de redefinição de senha, de ativação de conta ou de troca de e-mail que permitem tomar a conta de outra pessoa (*account takeover*).

**Como é explorada.**

- Token de redefinição previsível, curto, sem expiração ou reutilizável.
- Token devolvido na própria resposta da API.
- Link montado a partir do cabeçalho Host da requisição: o atacante altera o cabeçalho e a vítima recebe um link que aponta para o domínio dele, entregando o token ao clicar.
- Token não vinculado ao usuário, permitindo trocar o identificador na etapa final.
- Troca de e-mail sem confirmar a senha atual nem validar o novo endereço.
- Endpoint de ativação de conta que funciona para qualquer conta, em qualquer estado.

**Impacto.** Controle total da conta da vítima, incluindo contas administrativas.

**Como prevenir.**

- Token aleatório longo, de **uso único**, com expiração curta, vinculado ao usuário e guardado como hash.
- Montar o link com um domínio fixo de configuração, nunca com dados da requisição.
- Exigir a senha atual para trocar senha ou e-mail estando logado, e confirmar o novo e-mail antes de efetivar.
- Notificar o usuário, no e-mail antigo, sobre alterações de senha e de e-mail.
- Encerrar as outras sessões após a troca de senha.
- Restringir os endpoints de ativação de conta a contas no estado que justifica o envio.

**Como verificar.** Reutilizar um link de redefinição, usar um link antigo, alterar o cabeçalho Host no pedido, trocar o identificador de usuário na etapa final e tentar trocar o e-mail sem a senha.

### 5.8 Falhas na validação de tokens

**Ficha:** CWE-347 · A07 / API2 · Severidade típica: Crítica

**O que é.** O servidor aceita tokens que não deveria: sem verificar a assinatura, com algoritmo alterado ou assinados com um segredo fraco.

**Como é explorada.**

- **Algoritmo "none"**: o atacante remove a assinatura e declara que o token não é assinado.
- **Confusão de algoritmo**: troca um algoritmo assimétrico por um simétrico, usando a chave pública como segredo.
- **Segredo fraco**: um segredo curto ou de dicionário é descoberto por força bruta offline, e o atacante passa a emitir tokens válidos para qualquer usuário.
- **Validação incompleta**: expiração, emissor ou audiência não conferidos, permitindo usar tokens vencidos ou emitidos para outro sistema.

**Impacto.** O atacante se torna qualquer usuário, incluindo administradores.

**Como prevenir.**

- Usar a biblioteca oficial da plataforma, com o algoritmo **fixado** na configuração.
- Validar assinatura, expiração, emissor e audiência em toda requisição.
- Segredo longo e aleatório (ou par de chaves), guardado em cofre e com rotação.
- Não colocar dados sensíveis no token: o conteúdo é legível por quem o possui.
- Expiração curta.

**Como verificar.** Enviar token com assinatura removida, com algoritmo alterado, com conteúdo adulterado e expirado. Todos devem resultar em 401.

### 5.9 Ausência de revogação de tokens

**Ficha:** CWE-613 · A07 / API2 · Severidade típica: Baixa

**O que é.** Um token é válido até expirar. Sem um mecanismo de revogação, não há como cancelá-lo antes disso.

**Como é explorada.** Um token roubado continua funcionando depois de a vítima fazer logout ou trocar a senha. Um usuário inativado ou desligado segue operando até o token expirar.

**Impacto.** Não é possível interromper um acesso indevido em andamento. A gravidade cresce com o tempo de vida do token.

**Como prevenir.**

- Manter uma **lista de bloqueio** em armazenamento centralizado, consultada a cada requisição. O token só precisa ficar nela até a própria data de expiração.
- Alternativa mais escalável: **tokens de acesso de vida curta** combinados com **refresh tokens** revogáveis e rotativos.
- Logout, troca de senha, inativação e mudança de perfil invalidam as sessões do usuário.
- Conferir, a cada requisição ou renovação, se o usuário continua ativo.

**Como verificar.** Guardar um token, executar logout, troca de senha e inativação do usuário, e tentar reutilizá-lo após cada ação. Deve ser recusado nas três.

### 5.10 Sessão e cookies inseguros

**Ficha:** CWE-384, CWE-614, CWE-1004 · A07 · Severidade típica: Média

**O que é.** Falhas no ciclo de vida da sessão e na proteção do cookie que a carrega.

**Como é explorada.**

- **Fixação de sessão**: o identificador de sessão não muda após o login. O atacante faz a vítima usar um identificador que ele conhece e, depois do login dela, usa a mesma sessão.
- **Cookie sem proteção**: sem HttpOnly, é lido por scripts; sem Secure, trafega em HTTP; sem SameSite, é enviado em requisições originadas de outros sites.
- **Identificador na URL**: vaza por histórico, logs e cabeçalho Referer.
- **Sessão que nunca expira**: um computador compartilhado mantém o acesso indefinidamente.

**Como prevenir.**

- Gerar novo identificador de sessão no login e em toda mudança de privilégio.
- Cookies de sessão com **HttpOnly**, **Secure** e **SameSite**.
- Nunca transportar sessão ou token na URL.
- Expiração por inatividade e expiração absoluta.
- Identificadores gerados por gerador aleatório criptograficamente seguro.

**Como verificar.** Inspecionar os atributos dos cookies. Comparar o identificador de sessão antes e depois do login. Verificar se a sessão expira após o tempo configurado.

## 6. Controle de acesso

Autorização responde à pergunta "você pode fazer isto, com este registro?". É a categoria de falha mais frequente em aplicações web e a mais difícil de detectar com ferramentas automáticas, porque depende da regra de negócio.

### 6.1 Autorização por objeto ausente (BOLA / IDOR)

**Ficha:** CWE-639 · A01 / API1 · Severidade típica: Crítica

**O que é.** O servidor entrega ou altera um registro apenas porque o identificador foi informado, sem conferir se o registro pertence ao usuário que fez a chamada.

**Como é explorada.** O atacante, autenticado com a própria conta, troca o identificador na URL ou no corpo pelo de outro usuário ou cliente. Com identificadores sequenciais, um laço simples percorre todos os registros e baixa todos os anexos.

**Impacto.** Leitura, alteração e exclusão de dados de outros usuários e de outros clientes. Em sistemas multicliente, é o vazamento de toda a base.

**Como prevenir.**

- Em **todo** acesso por identificador, conferir a posse: o registro pertence ao tenant e ao escopo do usuário autenticado.
- Centralizar a regra: filtro global de tenant na camada de dados, para que o esquecimento resulte em "não encontrado" e não em vazamento.
- Aplicar a mesma verificação a downloads, exportações e relatórios.
- Usar identificadores não sequenciais (UUID) como camada extra. Eles dificultam a varredura, mas não substituem a verificação.
- Responder 404 para objetos de outro tenant, evitando confirmar que o registro existe.

```csharp
// VULNERÁVEL: busca só pelo id recebido
var registro = db.Registros.Find(id);

// CORRETO: o tenant vem do token e filtra a busca
var tenantId = User.GetTenantId();           // extraído do token
var registro = db.Registros
    .Where(r => r.Id == id && r.TenantId == tenantId)
    .FirstOrDefault();
if (registro == null) return NotFound();
```

**Como verificar.** Criar dois clientes de teste, A e B. Para cada endpoint, usar o token de A tentando ler, alterar e excluir objetos de B. Todas as tentativas devem falhar. Transformar isso em testes automatizados.

### 6.2 Autorização por função ausente

**Ficha:** CWE-862, CWE-863 · A01 / API5 · Severidade típica: Crítica

**O que é.** Funções restritas a determinados perfis podem ser executadas por qualquer usuário autenticado. O servidor confere que o token é válido, mas não confere o perfil.

**Como é explorada.** A tela esconde o menu administrativo de usuários comuns, mas os endpoints por trás dele aceitam qualquer token. O atacante descobre as rotas no JavaScript e as chama diretamente.

**Impacto.** Usuários comuns executam ações administrativas: gerenciar usuários, alterar configurações, exportar dados, excluir registros.

**Como prevenir.**

- Verificar o perfil no servidor em toda função restrita, com o mecanismo declarativo do framework (políticas, guards, atributos).
- Negar por padrão: um endpoint novo sem política definida deve ficar inacessível.
- Aplicar o **menor privilégio**: cada perfil acessa apenas o necessário.
- Manter uma matriz de perfis e funções e testá-la automaticamente.

**Como verificar.** Com um usuário de perfil comum, chamar diretamente cada endpoint administrativo. Todas as chamadas devem resultar em 403.

### 6.3 Elevação de privilégios e mass assignment

**Ficha:** CWE-269, CWE-915 · A01 / API3 · Severidade típica: Alta

**O que é.** Um usuário obtém permissões superiores às que recebeu. A causa mais comum é o *mass assignment*: o servidor copia automaticamente para a entidade todos os campos que vieram no corpo da requisição, inclusive os que o cliente não deveria controlar.

**Como é explorada.** O usuário envia, na atualização do próprio cadastro, campos extras como perfil, permissões, tenant ou status. Se o servidor os grava, ele se torna administrador ou muda de cliente.

**Impacto.** Acesso a funções administrativas e a dados de outros clientes.

**Como prevenir.**

- Cada endpoint aceita apenas uma **lista explícita de campos** (objeto de entrada próprio). Nunca vincular o corpo da requisição diretamente à entidade persistida.
- Campos sensíveis só mudam por endpoints específicos, com autorização própria.
- Somente perfis autorizados alteram permissões, apenas dentro do próprio tenant e sem conceder privilégio maior que o próprio.
- Um usuário não altera o próprio perfil.
- Registrar em auditoria toda alteração de permissão.

**Como verificar.** Com um usuário comum, enviar aos endpoints de criação e atualização campos adicionais como perfil, permissões, tenant e status, e confirmar que são ignorados ou rejeitados.

### 6.4 Identidade definida pelo cliente

**Ficha:** CWE-807 · A06 / API1 · Severidade típica: Alta

**O que é.** O servidor decide em nome de quem agir com base em um valor que o próprio cliente envia: um e-mail, um id de usuário ou um id de cliente no corpo, na URL ou em um cabeçalho.

**Como é explorada.** O atacante altera o valor e passa a agir em nome de outra pessoa ou de outro cliente: abre registros, envia mensagens, consulta dados.

**Impacto.** Ações e acessos atribuídos a terceiros, com quebra do isolamento entre clientes e da confiabilidade da auditoria.

**Como prevenir.**

- A identidade do usuário, do tenant e do perfil vem **sempre** da sessão ou do token validado no servidor.
- Se for realmente necessário receber um identificador de usuário (por exemplo, um administrador agindo sobre outro usuário), conferi-lo contra as permissões de quem fez a chamada.
- Não confiar em cabeçalhos que o cliente pode forjar para decisões de segurança.

**Como verificar.** Em cada requisição que carrega um identificador de usuário ou de cliente, trocá-lo pelo de outro e conferir que a ação é recusada.

### 6.5 Exposição excessiva de dados na resposta

**Ficha:** CWE-213 · A01 / API3 · Severidade típica: Média

**O que é.** A API devolve o objeto inteiro e deixa para o frontend escolher o que mostrar. O que não aparece na tela continua visível na resposta.

**Como é explorada.** O atacante lê as respostas da API no navegador e encontra campos como hash de senha, tokens, dados pessoais de outros usuários, identificadores internos e flags de permissão.

**Impacto.** Vazamento de dados pessoais e de informações que facilitam outros ataques.

**Como prevenir.**

- Usar objetos de saída com apenas os campos de que cada tela precisa. Nunca serializar a entidade do banco diretamente.
- Nunca devolver senhas, hashes, tokens ou segredos.
- Filtrar os campos também conforme o perfil de quem pede.
- Revisar as respostas ao adicionar colunas novas nas entidades.

**Como verificar.** Inspecionar as respostas de cada endpoint e comparar com o que a tela realmente usa.

## 7. Injeção e tratamento de entradas

Injeção acontece quando um dado enviado pelo usuário é interpretado como comando por algum componente: banco de dados, sistema operacional, motor de templates, analisador de XML. A regra geral é manter dado e comando separados e nunca confiar no que chega de fora.

### 7.1 SQL Injection

**Ficha:** CWE-89 · A05 · Severidade típica: Crítica

**O que é.** Um valor enviado pelo usuário é inserido diretamente no texto de uma consulta SQL. O banco não distingue o que é dado do que é comando, e o atacante passa a escrever parte da consulta.

**Como é explorada.** Parâmetros de busca, filtro, ordenação e login são os pontos clássicos. Quando a aplicação não devolve o resultado da consulta, usam-se variantes "cegas": inferir a resposta por diferenças de comportamento ou de tempo, ou extrair os dados por um canal lateral, como DNS ou HTTP (*out-of-band*). Ser cega não reduz a gravidade.

**Impacto.**

- Mapear o banco: tabelas, colunas, funções e procedimentos.
- Extrair dados sigilosos: credenciais, dados financeiros, dados de clientes.
- Alterar registros e adulterar o conteúdo exibido pela aplicação.
- Apagar tabelas e registros.
- Em alguns bancos, executar comandos no servidor.

**Como prevenir.**

- Usar **consultas parametrizadas** ou ORM em todos os acessos ao banco. O valor do usuário é sempre tratado como dado literal.
- Atenção a SQL dinâmico dentro de stored procedures e a trechos que não aceitam parâmetro, como ORDER BY e nomes de coluna: nesses casos, mapear a entrada para uma lista fixa de valores permitidos.
- Dar à conta de banco da aplicação apenas as **permissões mínimas**.
- Validar formato e tipo das entradas no servidor.
- Retornar **mensagens de erro genéricas**, sem detalhes do banco.
- Bloquear a saída de rede do servidor de banco para a internet, o que neutraliza a extração out-of-band.
- Ter um WAF como camada adicional.

```csharp
// VULNERÁVEL: o valor do usuário vira parte do comando
var sql = "SELECT * FROM Pedidos WHERE Cliente = '" + nome + "'";

// CORRETO: consulta parametrizada
var sql = "SELECT * FROM Pedidos WHERE Cliente = @nome";
cmd.Parameters.AddWithValue("@nome", nome);
```

**Como verificar.** Revisar todo o código em busca de SQL montado por concatenação ou interpolação. Rodar análise estática e scanner dinâmico. Incluir testes automatizados que enviam aspas e caracteres especiais nos parâmetros.

### 7.2 NoSQL Injection

**Ficha:** CWE-943 · A05 · Severidade típica: Alta

**O que é.** A mesma ideia aplicada a bancos não relacionais. Em vez de texto SQL, o atacante injeta operadores de consulta.

**Como é explorada.** Se o corpo JSON da requisição é repassado diretamente ao filtro da consulta, o atacante envia um objeto com um operador (por exemplo, "diferente de vazio") no lugar da senha, e a condição passa a ser verdadeira para qualquer usuário.

**Impacto.** Bypass de login, leitura de dados de outros usuários e, em alguns bancos, execução de código no servidor.

**Como prevenir.**

- Validar o **tipo** de cada campo: onde se espera texto, rejeitar objetos e listas.
- Nunca repassar o corpo da requisição direto para o filtro da consulta.
- Desativar a execução de JavaScript no servidor de banco, quando existir.
- Usar as APIs de consulta com parâmetros tipados.

**Como verificar.** Enviar objetos e operadores no lugar de valores simples nos campos de login e de filtro.

### 7.3 Injeção de comandos do sistema operacional

**Ficha:** CWE-78 · A05 · Severidade típica: Crítica

**O que é.** A aplicação monta uma linha de comando com dados do usuário e a executa no sistema operacional.

**Como é explorada.** Funcionalidades que chamam programas externos (conversão de arquivos, geração de PDF, ping, compactação) recebem um nome de arquivo ou parâmetro com separadores de comando, e o atacante acrescenta o seu próprio comando.

**Impacto.** Execução de comandos no servidor com as permissões da aplicação: leitura de arquivos e segredos, instalação de malware e controle do servidor.

**Como prevenir.**

- Evitar chamar o shell. Preferir bibliotecas e APIs nativas da linguagem.
- Se for inevitável executar um programa, passar os argumentos como **lista separada**, sem interpretação pelo shell.
- Validar os valores contra uma lista de permitidos.
- Rodar a aplicação com um usuário de sistema de privilégios mínimos.

**Como verificar.** Procurar no código chamadas de execução de processo e de shell e conferir de onde vêm os argumentos.

### 7.4 Injeção em templates (SSTI)

**Ficha:** CWE-1336 · A05 · Severidade típica: Crítica

**O que é.** O texto enviado pelo usuário é tratado como parte de um template no servidor, e não como dado a ser exibido. As expressões que ele contém são avaliadas pelo motor de templates.

**Como é explorada.** Ocorre em funcionalidades que permitem personalizar mensagens, e-mails ou relatórios. O atacante envia uma expressão do motor de templates. Se o resultado aparecer calculado, há injeção, e a partir dela costuma ser possível executar código.

**Impacto.** Leitura de segredos e de configuração e, em muitos motores, execução de código no servidor.

**Como prevenir.**

- Nunca montar o template com entrada do usuário. Passar a entrada apenas como **dado** para um template fixo.
- Se os usuários precisam criar modelos, usar um motor sem lógica ou em modo restrito (sandbox), com lista de variáveis permitidas.

**Como verificar.** Enviar expressões simples do motor de templates usado, como uma operação aritmética entre os delimitadores, e observar se são avaliadas.

### 7.5 XML External Entity (XXE)

**Ficha:** CWE-611 · A02 · Severidade típica: Alta

**O que é.** O analisador de XML da aplicação processa entidades externas declaradas no documento recebido.

**Como é explorada.** O atacante envia um XML que declara uma entidade apontando para um arquivo do servidor ou para um endereço da rede interna. O analisador resolve a entidade e o conteúdo volta na resposta. Atinge também formatos baseados em XML, como SVG, documentos de escritório e SOAP.

**Impacto.** Leitura de arquivos do servidor, acesso a serviços internos (SSRF) e negação de serviço por expansão de entidades.

**Como prevenir.**

- **Desativar** DTD e entidades externas no analisador de XML.
- Manter as bibliotecas de XML atualizadas.
- Preferir JSON quando possível.
- Validar e limitar o tamanho dos documentos recebidos.

**Como verificar.** Revisar a configuração de todos os pontos que analisam XML, incluindo uploads de SVG e de documentos.

### 7.6 Desserialização insegura

**Ficha:** CWE-502 · A08 · Severidade típica: Crítica

**O que é.** A aplicação reconstrói objetos a partir de dados controlados pelo usuário, usando um formato de serialização nativo da linguagem que permite instanciar tipos arbitrários.

**Como é explorada.** O atacante envia um objeto serializado construído para acionar código existente na aplicação ou nas bibliotecas durante a reconstrução. Os dados costumam estar em cookies, campos ocultos, filas e caches.

**Impacto.** Execução de código no servidor, adulteração de dados e negação de serviço.

**Como prevenir.**

- Não desserializar dados não confiáveis com serializadores nativos. Usar formatos de dados puros, como JSON, com esquema definido.
- Não habilitar recursos que permitem ao dado indicar o tipo a ser instanciado.
- Assinar os dados serializados que trafegam pelo cliente e validar a assinatura antes de ler.
- Manter as bibliotecas de serialização atualizadas.

**Como verificar.** Procurar no código o uso de serializadores binários ou com informação de tipo e conferir a origem dos dados que eles processam.

### 7.7 Injeção de cabeçalhos (CRLF) e de logs

**Ficha:** CWE-93, CWE-117 · A05, A09 · Severidade típica: Média

**O que é.** Um valor do usuário com quebras de linha é gravado em um cabeçalho HTTP, em um e-mail ou em um arquivo de log, criando linhas novas que o sistema interpreta como legítimas.

**Como é explorada.**

- **Em cabeçalhos HTTP**: o atacante acrescenta cabeçalhos ou divide a resposta, definindo cookies ou redirecionando o usuário.
- **Em e-mails**: acrescenta destinatários ou altera o assunto em formulários de contato.
- **Em logs**: fabrica entradas falsas, insere links maliciosos ou esconde as próprias ações, enganando quem analisa os registros.

**Como prevenir.**

- Remover ou codificar quebras de linha e caracteres de controle em qualquer valor que vá para cabeçalhos, e-mails ou logs.
- Usar log estruturado (por exemplo, JSON), em que cada valor ocupa um campo próprio.
- Codificar o conteúdo ao exibir logs em telas.
- Usar as APIs do framework para definir cabeçalhos e enviar e-mails, em vez de montar o texto manualmente.

**Como verificar.** Enviar valores com quebra de linha codificada em parâmetros que voltam em cabeçalhos (como redirecionamentos) e em campos que são registrados em log.

### 7.8 Falta de validação de entradas

**Ficha:** CWE-20 · A05 / API8 · Severidade típica: Média

**O que é.** A causa raiz de boa parte deste capítulo: o servidor processa e armazena o que o usuário envia sem verificar formato, tipo, tamanho ou conteúdo.

**Impacto.** Abre caminho para injeções, XSS, uploads maliciosos e adulteração de logs. Também causa erros não tratados que revelam detalhes internos e deixam dados inconsistentes.

**Como prevenir.**

- Definir um **esquema** para cada requisição: tipos, formatos, tamanhos mínimo e máximo, faixas numéricas, valores permitidos e campos aceitos. Rejeitar o que não se encaixa.
- Validar por **lista de permitidos** (o que é aceito), não por lista de proibidos.
- Validar sempre no servidor. A validação do frontend serve à usabilidade.
- Aplicar as mesmas regras a todos os caminhos de entrada: endpoints principais e auxiliares, importações, integrações e webhooks.
- Validar também regras de negócio: valores negativos, datas invertidas, quantidades absurdas.

**Como verificar.** Em cada endpoint, enviar tipo errado, tamanho excessivo, caracteres especiais e campos não previstos. A resposta esperada é um erro 400 genérico, nunca um erro 500 ou o dado aceito.

## 8. Ataques no navegador

As falhas deste capítulo usam o navegador da vítima como instrumento. O alvo é o usuário legítimo e a sessão dele.

### 8.1 Cross-Site Scripting (XSS)

**Ficha:** CWE-79 · A05 · Severidade típica: Alta

**O que é.** A aplicação exibe um texto fornecido por um usuário sem tratamento. Se o texto contém um script, o navegador de quem visualiza o executa como se fosse parte legítima da página. Há três formas:

- **Armazenado**: o script fica gravado (em um comentário, descrição, nome, tag) e atinge todos que abrirem aquele registro.
- **Refletido**: o script vem em um parâmetro da URL e é devolvido na resposta. A vítima precisa clicar em um link preparado.
- **Baseado em DOM**: o próprio JavaScript da página lê um dado da URL e o insere na tela de forma insegura.

**Impacto.**

- Roubo do token de sessão e de dados guardados no navegador.
- Execução de ações em nome da vítima.
- Telas falsas sobrepostas à página verdadeira, para capturar senhas.
- Redirecionamento para sites maliciosos.

**Como prevenir.**

- **Codificar a saída**: todo dado exibido é codificado para o contexto em que aparece (HTML, atributo, JavaScript, URL).
- Usar a renderização padrão do framework, que já codifica. Evitar recursos que inserem HTML bruto (v-html, innerHTML, dangerouslySetInnerHTML). Se HTML rico for necessário, passar por um sanitizador com lista de tags permitidas.
- Validar as entradas no servidor.
- Configurar **Content-Security-Policy** para impedir scripts não autorizados.
- Não guardar token de sessão onde scripts conseguem ler.
- Tratar todos os caminhos: endpoints auxiliares que alimentam a mesma tela também precisam de proteção.

**Como verificar.** Em cada campo de texto livre e em cada parâmetro refletido, enviar marcadores inofensivos como `<script>alert(1)</script>` e `<img src=x onerror=alert(1)>` e conferir, em todas as telas onde o dado aparece, que ele é exibido como texto.

### 8.2 Cross-Site Request Forgery (CSRF)

**Ficha:** CWE-352 · A01 · Severidade típica: Alta

**O que é.** Um site malicioso faz o navegador da vítima enviar uma requisição à sua aplicação. Como o navegador anexa os cookies automaticamente, a requisição chega autenticada.

**Como é explorada.** A vítima, logada na aplicação, visita uma página do atacante. A página envia um formulário oculto para um endpoint que altera dados (trocar e-mail, criar usuário, transferir valor). A aplicação executa, pois o cookie de sessão veio junto.

**Impacto.** Ações executadas em nome da vítima sem o conhecimento dela. Se a vítima for administradora, o dano é amplo.

**Como prevenir.**

- Usar **token anti-CSRF** em toda requisição que altera estado, quando a autenticação é por cookie.
- Definir o cookie de sessão com **SameSite** (Lax ou Strict).
- Nunca alterar dados em requisições GET.
- Conferir os cabeçalhos Origin e Referer nas operações sensíveis.
- Exigir a senha novamente em ações críticas.

APIs que recebem o token em um cabeçalho de autorização, e não em cookie, não sofrem de CSRF clássico, mas ficam mais expostas a XSS. Ao migrar o token para cookie, a proteção contra CSRF passa a ser obrigatória.

**Como verificar.** Repetir uma requisição de alteração sem o token anti-CSRF e a partir de outra origem. Deve ser recusada.

### 8.3 Clickjacking

**Ficha:** CWE-1021 · A02 · Severidade típica: Média

**O que é.** O atacante carrega a sua aplicação em um iframe invisível sobre uma página dele e induz a vítima a clicar em algo que parece inofensivo. O clique vai para a sua aplicação.

**Impacto.** Ações executadas pela vítima sem perceber: confirmar uma operação, alterar uma configuração, conceder uma permissão.

**Como prevenir.**

- Enviar o cabeçalho **X-Frame-Options: DENY** ou a diretiva **frame-ancestors** da Content-Security-Policy.
- Se a aplicação precisa ser incorporada por parceiros, liberar apenas as origens necessárias.

**Como verificar.** Tentar carregar as páginas da aplicação dentro de um iframe em outra origem. O navegador deve bloquear.

### 8.4 Redirecionamento aberto

**Ficha:** CWE-601 · A01 · Severidade típica: Média

**O que é.** A aplicação redireciona o usuário para um endereço recebido em um parâmetro, sem validar o destino.

**Como é explorada.** O atacante envia à vítima um link que começa com o domínio legítimo da sua aplicação e termina em um parâmetro apontando para o site dele. A vítima confia no domínio e acaba em uma página de phishing. Em fluxos de login único, a falha também pode vazar códigos e tokens.

**Como prevenir.**

- Redirecionar apenas para caminhos **relativos** internos, ou para destinos de uma lista de permitidos.
- Evitar receber o destino como parâmetro. Preferir um identificador que o servidor traduz para um endereço conhecido.
- Validar com rigor os endereços de retorno em fluxos de autenticação.

**Como verificar.** Em todo parâmetro de retorno ou redirecionamento, informar um domínio externo e variações, e conferir que o redirecionamento não ocorre.

### 8.5 CORS mal configurado

**Ficha:** CWE-942 · A02 / API8 · Severidade típica: Alta

**O que é.** CORS é o mecanismo pelo qual a API informa ao navegador quais outros sites podem ler suas respostas. Uma configuração permissiva demais deixa qualquer site ler dados da API usando a sessão da vítima.

**Como é explorada.** A API devolve como origem permitida qualquer origem que receba, e aceita credenciais. A vítima visita o site do atacante, que chama a API com os cookies dela e lê as respostas.

**Impacto.** Leitura de dados da vítima por sites de terceiros e execução de ações em nome dela.

**Como prevenir.**

- Definir uma **lista fixa** de origens permitidas.
- Nunca refletir a origem recebida, nunca aceitar a origem nula e nunca combinar curinga com credenciais.
- Cuidado com validações por trecho de texto: conferir o domínio exato.
- Liberar apenas os métodos e cabeçalhos necessários.

**Como verificar.** Enviar requisições com o cabeçalho Origin de um domínio desconhecido e observar os cabeçalhos de CORS da resposta.

### 8.6 Cabeçalhos de segurança ausentes

**Ficha:** CWE-693 · A02 / API8 · Severidade típica: Média

**O que é.** Cabeçalhos de resposta que instruem o navegador a aplicar proteções. Sem eles, o navegador adota o comportamento menos seguro.

| Cabeçalho | O que faz | Risco sem ele |
|---|---|---|
| Strict-Transport-Security (HSTS) | Obriga o uso de HTTPS | Interceptação (man-in-the-middle) e downgrade para HTTP |
| Content-Security-Policy (CSP) | Define as origens confiáveis para scripts e demais recursos | XSS, clickjacking e injeção de código |
| Permissions-Policy | Restringe o acesso a câmera, microfone e geolocalização | Vazamento de dados do usuário |
| X-Content-Type-Options | Faz o navegador respeitar o tipo de conteúdo declarado | Sniffing de tipo e execução de arquivos maliciosos |
| X-Frame-Options | Controla se a página pode ser carregada em iframe | Clickjacking |
| Referrer-Policy | Limita o que é enviado no cabeçalho Referer | Vazamento de endereços internos para outros sites |

Um CSP bem configurado pode substituir o X-Frame-Options (pela diretiva frame-ancestors) e o antigo X-XSS-Protection.

**Como prevenir.** Configurar os cabeçalhos no servidor ou em um middleware global, na aplicação web e na API. Um ponto de partida:

```
Strict-Transport-Security: max-age=31536000; includeSubDomains
Content-Security-Policy: default-src 'self'; frame-ancestors 'none'
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
```

**Como verificar.** Inspecionar os cabeçalhos de resposta ou usar um verificador automático. Incluir a checagem no pipeline.

### 8.7 Dados sensíveis no navegador

**Ficha:** CWE-922 · A06 · Severidade típica: Média

**O que é.** Informações sensíveis ficam guardadas ou visíveis no lado do cliente, onde o usuário, outros scripts e outras pessoas com acesso ao computador podem lê-las.

**Como é explorada.**

- Tokens no localStorage ou sessionStorage, lidos por um XSS.
- Chaves de API e segredos embutidos no JavaScript.
- Tokens e dados pessoais em URLs, que ficam no histórico, em logs e no cabeçalho Referer.
- Páginas com dados sensíveis mantidas em cache.
- Regras de negócio e verificações de permissão implementadas apenas no frontend.
- Source maps publicados, expondo o código-fonte original.

**Como prevenir.**

- Guardar o token de sessão em cookie HttpOnly, Secure e SameSite.
- Nunca colocar segredos no código do frontend. O que vai para o navegador é público.
- Não transportar dados sensíveis na URL.
- Enviar Cache-Control: no-store nas respostas com dados sensíveis.
- Não publicar source maps em produção.
- Limpar os dados locais no logout.

**Como verificar.** Inspecionar o armazenamento do navegador, os arquivos JavaScript e as URLs geradas pela aplicação em busca de tokens, chaves e dados pessoais.

## 9. Arquivos e requisições feitas pelo servidor

### 9.1 Upload irrestrito de arquivos

**Ficha:** CWE-434 · A06 / API8 · Severidade típica: Alta

**O que é.** A aplicação aceita arquivos sem validar extensão, tamanho ou conteúdo.

**Como é explorada.**

- Envio de um script que o servidor executa quando acessado pela URL.
- Envio de malware que será aberto por outro usuário ou pela equipe interna.
- Arquivos disfarçados, com extensão real oculta ou dupla extensão.
- Documentos com macros e scripts embutidos.
- Arquivos HTML ou SVG com script, servidos pelo domínio da aplicação (XSS).
- Arquivos compactados que contornam o antivírus, que se expandem até esgotar o disco, ou cujos nomes internos gravam fora da pasta de destino ao serem extraídos.

**Impacto.** Execução de código no servidor, infecção de estações de trabalho e da rede interna, hospedagem de conteúdo malicioso no seu domínio e esgotamento de armazenamento.

**Como prevenir.**

- **Lista de permitidos**: aceitar apenas as extensões e os tipos MIME explicitamente declarados.
- Conferir a assinatura real do conteúdo (magic bytes), não só a extensão e o tipo informados.
- Definir **tamanho máximo** por arquivo e por requisição.
- **Inspecionar o conteúdo** com antimalware antes de liberar o arquivo.
- Armazenar em **ambiente isolado**, fora da raiz web, sem permissão de execução, com nome gerado pelo servidor.
- Servir downloads com Content-Disposition: attachment e X-Content-Type-Options: nosniff, de preferência por um domínio separado, com verificação de autorização a cada download.
- Ao extrair arquivos compactados, validar os caminhos internos e limitar o tamanho total expandido.
- Validar no cliente **e no servidor**.

**Como verificar.** Tentar enviar: executável, script, arquivo com dupla extensão, arquivo com extensão permitida e conteúdo de outro tipo, arquivo acima do limite e arquivo compactado. Chamar o endpoint diretamente, sem passar pela tela.

### 9.2 Path traversal e inclusão de arquivos

**Ficha:** CWE-22 · A01 · Severidade típica: Alta

**O que é.** A aplicação usa um nome ou caminho de arquivo fornecido pelo usuário para ler ou gravar no disco, sem impedir que ele saia da pasta prevista.

**Como é explorada.** O atacante informa um nome com sequências que sobem de diretório e alcança arquivos de configuração, segredos e código-fonte. Em gravações, sobrescreve arquivos da aplicação. Quando o arquivo indicado é interpretado como código, o resultado é execução de código (inclusão de arquivo).

**Impacto.** Leitura de segredos e de dados, adulteração de arquivos e, em alguns casos, execução de código no servidor.

**Como prevenir.**

- Não usar nomes fornecidos pelo usuário para montar caminhos. Usar um identificador que o servidor traduz para o arquivo.
- Quando inevitável, resolver o caminho absoluto final e conferir que ele está dentro da pasta permitida.
- Aceitar apenas nomes de uma lista ou de um padrão restrito, sem separadores de diretório.
- Rodar a aplicação com permissões mínimas no sistema de arquivos.

**Como verificar.** Em todo parâmetro que indica arquivo, enviar sequências de subida de diretório, em formato simples e codificado, e caminhos absolutos.

### 9.3 Server-Side Request Forgery (SSRF)

**Ficha:** CWE-918 · A01 / API7 · Severidade típica: Alta

**O que é.** A aplicação faz uma requisição a um endereço informado pelo usuário. O atacante usa o servidor como intermediário para alcançar o que ele próprio não alcança.

**Como é explorada.** Funcionalidades como importar por URL, pré-visualizar link, baixar imagem de perfil, gerar PDF a partir de página e configurar webhook. O atacante informa um endereço da rede interna ou o serviço de metadados do provedor de nuvem e obtém a resposta.

**Impacto.** Acesso a serviços internos sem autenticação, varredura da rede interna e roubo de credenciais de nuvem, que podem dar controle da infraestrutura.

**Como prevenir.**

- Sempre que possível, aceitar apenas destinos de uma **lista de permitidos**.
- Quando o destino é livre, resolver o nome e **bloquear** endereços internos, de loopback, de link-local e o serviço de metadados. Validar novamente após redirecionamentos.
- Restringir os protocolos a HTTP e HTTPS.
- Isolar em uma rede separada, sem acesso à rede interna, o componente que faz as requisições.
- Não devolver ao usuário a resposta bruta nem os detalhes do erro da requisição.
- Proteger o serviço de metadados da nuvem com as opções do provedor.

**Como verificar.** Nos campos que aceitam URL, informar endereços de loopback, endereços internos e um servidor de teste que redirecione para um endereço interno.

## 10. Disponibilidade e abuso de recursos

### 10.1 Negação de serviço (DoS)

**Ficha:** CWE-400 · A06 / API4 · Severidade típica: Alta

**O que é.** Esgotar os recursos da aplicação (CPU, memória, conexões, banco de dados, disco) para deixá-la lenta ou fora do ar.

**Como é explorada.** Por dois caminhos:

- **Externo, sem login**: grande volume de requisições a endpoints públicos custosos, como o de login, que exige processamento da credencial a cada tentativa.
- **Interno, com login**: o frontend limita as consultas (por exemplo, a seis meses de período), mas a API não. Chamando a API diretamente, o usuário pede períodos enormes ou dezenas de milhares de registros em uma única resposta, sobrecarregando o banco.

**Impacto.** Indisponibilidade para todos os usuários, perda de receita e dano de reputação. O caminho interno pode ocorrer até por acidente, com um usuário legítimo.

**Como prevenir.**

- Rate limiting por usuário e por IP.
- **Nunca depender do frontend** para limitar consultas. Validar no backend período máximo e quantidade máxima de registros, rejeitando o que exceder.
- **Paginação obrigatória** em todo endpoint que retorna listas, com tamanho máximo de página.
- Limitar o tamanho do corpo das requisições e a profundidade de estruturas aninhadas.
- Definir timeout para consultas ao banco e chamadas externas.
- Mover operações pesadas para filas, com limite de execuções simultâneas por usuário.
- WAF e proteção contra ataques volumétricos na borda.

**Como verificar.** Chamar a API diretamente com parâmetros acima do que a tela permite (período maior, tamanho de página gigante, sem paginação) e confirmar a rejeição. Fazer teste de carga em homologação nos endpoints públicos.

### 10.2 Rate limiting ausente

**Ficha:** CWE-770, CWE-799 · A06 / API4 · Severidade típica: Alta

**O que é.** Não existe limite para a quantidade de requisições que um mesmo cliente pode enviar em um período.

**Impacto.** É a falha que viabiliza várias outras: DoS, brute force, password spraying, enumeração em massa, varredura de identificadores, raspagem de dados e inundação de e-mails.

**Como prevenir.**

- Limitar requisições por usuário e por IP em uma janela de tempo.
- Aplicar limites mais rígidos nos endpoints sensíveis: login, redefinição de senha, cadastro, validação de códigos, envio de e-mail e SMS.
- Combinar limites por IP, por conta e globais. O limite só por IP não detém ataques distribuídos, e o limite só por conta não detém o spraying entre contas.
- Responder 429 com o cabeçalho Retry-After.
- Se a aplicação estiver atrás de proxy, obter o IP real de forma confiável, sem aceitar cabeçalhos forjados pelo cliente.

**Como verificar.** Disparar em sequência um número de requisições acima do limite contra login, redefinição de senha e um endpoint autenticado, e confirmar a resposta 429.

### 10.3 Envio descontrolado de mensagens

**Ficha:** CWE-799 · A06 / API4 · Severidade típica: Baixa

**O que é.** Um endpoint que dispara e-mail, SMS ou notificação pode ser chamado sem limite. O caso mais comum é a redefinição de senha.

**Impacto.**

- **Financeiro**: o volume ultrapassa a franquia do provedor e gera custo extra.
- **Experiência do usuário**: a vítima recebe centenas de mensagens por horas ou dias.
- **Reputação do domínio**: os envios passam a ser tratados como spam e e-mails legítimos deixam de chegar.
- **Distração**: sobrecarrega o suporte e desvia a atenção da equipe enquanto outro ataque acontece.

**Como prevenir.**

- Rate limiting específico no endpoint, por IP e por destinatário.
- Intervalo mínimo entre envios para o mesmo destinatário e teto diário por conta.
- CAPTCHA nos fluxos públicos que enviam mensagens.
- Aplicar o mesmo cuidado a qualquer funcionalidade que gere custo por uso, como SMS e APIs pagas.

**Como verificar.** Chamar o endpoint várias vezes seguidas para o mesmo destinatário e para destinatários diferentes e confirmar o limite.

### 10.4 Expressões regulares vulneráveis (ReDoS)

**Ficha:** CWE-1333 · A06 · Severidade típica: Média

**O que é.** Certas expressões regulares, com repetições aninhadas ou alternativas sobrepostas, levam tempo exponencial para avaliar determinadas entradas.

**Como é explorada.** O atacante envia um texto construído para provocar o pior caso em uma validação de e-mail, URL ou formato. Uma única requisição ocupa um núcleo de CPU por segundos ou minutos.

**Impacto.** Negação de serviço com pouquíssimas requisições.

**Como prevenir.**

- Limitar o **tamanho** da entrada antes de aplicar a expressão.
- Evitar repetições aninhadas e alternativas ambíguas.
- Definir timeout na avaliação de expressões regulares, quando a plataforma oferece.
- Preferir validadores prontos e testados a expressões escritas à mão.
- Nunca usar como expressão regular um texto fornecido pelo usuário.

**Como verificar.** Revisar as expressões aplicadas a entradas do usuário e testá-las com textos longos e repetitivos.

### 10.5 Condições de corrida

**Ficha:** CWE-362 · A06 · Severidade típica: Alta

**O que é.** A aplicação verifica uma condição e depois age com base nela, mas entre a verificação e a ação outra requisição altera o estado. Enviando requisições simultâneas, o atacante faz várias passarem pela mesma verificação.

**Como é explorada.** Usar o mesmo cupom várias vezes, sacar o mesmo saldo duas vezes, ultrapassar um limite de quantidade, resgatar o mesmo código de uso único em paralelo, votar ou avaliar repetidamente.

**Impacto.** Fraude financeira, quebra de limites e dados inconsistentes.

**Como prevenir.**

- Fazer verificação e alteração de forma **atômica**: transações com o nível de isolamento adequado, bloqueio de linha ou atualização condicional (alterar somente se o estado ainda for o esperado).
- Usar restrições de unicidade no banco para impedir duplicidade.
- Usar chaves de idempotência em operações financeiras e em criações.
- Usar controle de concorrência otimista (versão do registro) em atualizações.

**Como verificar.** Enviar a mesma requisição de uso único dezenas de vezes em paralelo e conferir que apenas uma tem efeito.

### 10.6 Abuso de regras de negócio

**Ficha:** CWE-840 · A06 / API6 · Severidade típica: Alta

**O que é.** O uso de funcionalidades legítimas de um jeito que o projeto não previu. Nenhum componente técnico está "quebrado": a lógica é que tem brechas. Ferramentas automáticas não encontram este tipo de falha.

**Como é explorada.**

- Alterar valores que o servidor aceita do cliente: preço, desconto, total, taxa.
- Informar quantidades negativas ou absurdas.
- Pular etapas de um fluxo, chamando direto a etapa final (por exemplo, confirmar sem pagar).
- Repetir ou reordenar etapas.
- Ultrapassar cotas e limites de uso.
- Habilitar para si recursos a que não se tem direito.
- Substituir documentos gerados pelo sistema (cobranças, recibos, comprovantes) por versões adulteradas.
- Automatizar em massa um fluxo pensado para uso humano, como reservas, cadastros e resgates.

**Impacto.** Fraude, prejuízo financeiro, uso indevido de recursos e perda de confiança.

**Como prevenir.**

- Calcular no servidor tudo o que tem valor: preços, totais, descontos, permissões e limites. O que o cliente envia é apenas a intenção.
- Controlar o **estado** de cada fluxo no servidor e validar, em cada etapa, que a anterior foi concluída.
- Impor cotas e limites no backend.
- Gerar documentos oficiais no servidor, nunca aceitar que o cliente os envie.
- Escrever **casos de abuso** junto com os casos de uso, e testá-los.
- Proteger fluxos sensíveis contra automação, com limites, CAPTCHA e detecção de padrões.

**Como verificar.** Para cada fluxo de negócio, tentar: alterar valores, pular etapas, repetir etapas, exceder limites e executar em nome de terceiros.

## 11. Configuração, criptografia e infraestrutura

### 11.1 Ausência de WAF

**Ficha:** CWE-693 · A02 / API8 · Severidade típica: Alta

**O que é.** O WAF (Web Application Firewall) é uma camada entre a internet e a aplicação que inspeciona o tráfego HTTP e bloqueia requisições maliciosas. Sem ele, todo tráfego chega à aplicação sem filtro e sem gerar alerta.

**Impacto.** A aplicação fica exposta a ataques automatizados contínuos, que encontram rapidamente falhas recém-divulgadas ou introduzidas por novas funcionalidades e atualizações. Também não há visibilidade do tráfego anômalo.

**Como prevenir.**

- Implantar um WAF para toda aplicação publicada na internet.
- Manter as regras atualizadas e criar regras específicas para novos componentes e ameaças emergentes.
- Garantir que a aplicação **só aceite tráfego que passou pelo WAF**, eliminando o acesso direto ao servidor de origem.
- Aproveitar recursos adicionais, como rate limiting e desafios CAPTCHA.

**Como verificar.** Tentar acessar o servidor de origem diretamente pelo IP: deve ser recusado. Enviar requisições com padrões de ataque conhecidos em homologação e confirmar bloqueio e registro.

> **WAF não substitui código seguro**
> O WAF reduz a exposição e dá tempo de reação, mas pode ser contornado. As correções no código continuam obrigatórias.

### 11.2 Exposição de informações técnicas

**Ficha:** CWE-209 · A02, A10 / API8 · Severidade típica: Média

**O que é.** A aplicação revela detalhes internos que ajudam o atacante a planejar o ataque.

**Como é explorada.**

- **Cabeçalhos** que informam o servidor web, sua versão e o framework.
- **Mensagens de erro** não tratadas, com stack trace, comandos SQL, nomes de banco, tabela e coluna ou caminhos de arquivo. Basta enviar um valor inesperado, como um texto maior que o campo comporta.
- **Páginas padrão** do servidor e comentários no código do frontend.

**Impacto.** O atacante mapeia a infraestrutura e direciona o ataque a vulnerabilidades conhecidas daquela versão. Nomes de tabelas e colunas aceleram muito um SQL Injection.

**Como prevenir.**

- **Tratamento global de erros**: a resposta ao usuário é sempre padronizada e genérica, com um identificador de correlação.
- Os detalhes técnicos vão apenas para **logs internos**.
- Remover cabeçalhos e páginas que revelam nome e versão de componentes.
- Desativar páginas de erro detalhadas em produção.
- **Falhar de forma segura**: quando uma verificação de segurança dá erro (o serviço de permissões não responde, o token não pode ser validado), o resultado é acesso negado, nunca acesso liberado. Operações interrompidas no meio são desfeitas por completo.

**Como verificar.** Inspecionar os cabeçalhos de resposta. Provocar erros de propósito (JSON inválido, tipo errado, valor muito grande, rota inexistente) e ler as respostas.

### 11.3 Falhas criptográficas

**Ficha:** CWE-319, CWE-327 · A04 · Severidade típica: Alta

**O que é.** Dados sensíveis trafegam ou ficam armazenados sem proteção, ou protegidos por algoritmos e configurações fracas.

**Como é explorada.**

- Tráfego em HTTP, ou HTTPS com versões antigas de protocolo, interceptado em redes compartilhadas.
- Certificados não validados em chamadas entre serviços, permitindo que um intermediário se passe pelo destino.
- Banco de dados ou backups vazados com dados sensíveis em texto puro.
- Algoritmos obsoletos, chaves curtas, chave fixa no código ou vetor de inicialização repetido.
- Valores "aleatórios" de segurança gerados por gerador previsível.

**Impacto.** Vazamento de credenciais, dados pessoais e dados financeiros, com consequências legais e de reputação.

**Como prevenir.**

- **HTTPS em tudo**, com redirecionamento de HTTP, HSTS e apenas versões atuais do TLS (1.2 ou superior).
- Validar certificados em todas as chamadas de saída. Nunca desativar a validação.
- Criptografar em repouso os dados sensíveis, os backups e os discos.
- Usar algoritmos e bibliotecas padrão e atuais. Nunca criar criptografia própria.
- Guardar as chaves em cofre de segredos, separadas dos dados, com rotação.
- Gerar tokens, códigos e identificadores de segurança com gerador aleatório criptograficamente seguro.
- Classificar os dados e não armazenar o que não é necessário.

**Como verificar.** Analisar a configuração de TLS com uma ferramenta de diagnóstico. Revisar como dados sensíveis são gravados no banco, em backups e em logs.

### 11.4 Segredos expostos e credenciais padrão

**Ficha:** CWE-798 · A02, A07 · Severidade típica: Crítica

**O que é.** Senhas, chaves de API, strings de conexão e chaves de assinatura ficam em locais acessíveis: no código-fonte, no histórico do repositório, em arquivos de configuração publicados, no frontend ou em logs. Inclui também sistemas e componentes que continuam com o usuário e a senha de fábrica.

**Como é explorada.** Varreduras automáticas procuram segredos em repositórios públicos, em arquivos JavaScript e em arquivos de configuração expostos. Credenciais padrão de painéis, bancos e equipamentos são testadas em massa.

**Impacto.** Acesso direto a bancos de dados, serviços de nuvem, provedores de e-mail e pagamento. Com a chave de assinatura de tokens, o atacante se torna qualquer usuário.

**Como prevenir.**

- Nenhum segredo no código ou no repositório. Usar variáveis de ambiente ou **cofre de segredos**.
- Verificação automática de segredos no pipeline e antes do commit.
- Segredos diferentes por ambiente.
- **Rotacionar** imediatamente qualquer segredo que tenha sido exposto. Apagar o arquivo não basta: ele permanece no histórico.
- Trocar todas as credenciais padrão e remover contas de exemplo.
- Dar a cada chave apenas as permissões necessárias.

**Como verificar.** Rodar uma ferramenta de detecção de segredos no repositório e no histórico. Procurar chaves nos arquivos JavaScript publicados. Testar credenciais padrão nos painéis administrativos.

### 11.5 Componentes vulneráveis e cadeia de suprimentos de software

**Ficha:** CWE-1395 · A03, A08 · Severidade típica: Alta

**O que é.** A aplicação usa bibliotecas, frameworks, imagens de contêiner ou servidores com vulnerabilidades conhecidas, ou incorpora código de terceiros sem verificar sua integridade.

**Como é explorada.**

- Exploração de falhas públicas em versões desatualizadas, muitas vezes poucas horas após a divulgação.
- Pacotes maliciosos com nomes parecidos com os de pacotes populares.
- Pacotes públicos com o mesmo nome de pacotes internos, que o gerenciador acaba baixando.
- Comprometimento de uma dependência legítima ou do próprio pipeline de build.
- Scripts de terceiros carregados no frontend e alterados na origem.

**Impacto.** Varia da negação de serviço à execução de código no servidor e ao roubo de dados de todos os usuários.

**Como prevenir.**

- Manter um **inventário** das dependências e verificar vulnerabilidades automaticamente no pipeline.
- Atualizar com regularidade e ter um processo para correções urgentes.
- Fixar versões com arquivo de lock e usar apenas repositórios confiáveis.
- Remover dependências sem uso.
- Usar verificação de integridade (SRI) em scripts carregados de terceiros, ou hospedá-los localmente.
- Proteger o pipeline: acesso restrito, revisão obrigatória e segredos protegidos.
- Avaliar a saúde de uma dependência antes de adotá-la.

**Como verificar.** Rodar a ferramenta de auditoria de dependências do gerenciador de pacotes e um scanner de imagens de contêiner.

### 11.6 Configuração insegura e recursos esquecidos

**Ficha:** CWE-489, CWE-538 · A02 / API9 · Severidade típica: Alta

**O que é.** O sistema está acessível com configurações de fábrica, recursos de desenvolvimento ativos ou itens que ninguém mais lembra que existem.

**Como é explorada.** Ferramentas de varredura procuram em massa por:

- Modo debug e páginas de diagnóstico ativos em produção.
- Documentação interativa da API e consoles administrativos abertos.
- Pasta de controle de versão, arquivos de backup, arquivos de ambiente e despejos de banco acessíveis pela web.
- Listagem de diretórios habilitada.
- Versões antigas da API, que ficaram sem as correções das novas.
- Ambientes de teste e homologação expostos, com dados reais e proteção menor.
- Armazenamento em nuvem com acesso público.
- Portas de banco de dados, cache e filas abertas para a internet.
- Subdomínios apontando para serviços desativados, que o atacante pode registrar em seu nome.
- Métodos HTTP desnecessários habilitados.

**Impacto.** Vazamento de código-fonte, de segredos e de dados, e acesso administrativo sem esforço.

**Como prevenir.**

- Padronizar e automatizar a configuração dos ambientes (infraestrutura como código), com uma base segura.
- Desativar em produção tudo o que é de desenvolvimento.
- Manter um **inventário** de aplicações, APIs, versões, ambientes, subdomínios e armazenamentos, e desativar o que não é mais usado.
- Não expor homologação à internet e não usar dados reais nela.
- Publicar apenas os arquivos necessários.
- Restringir por rede o acesso a bancos, caches e painéis.
- Revisar periodicamente as permissões de armazenamento em nuvem e os registros DNS.

**Como verificar.** Rodar um scanner de configuração contra os ambientes. Procurar arquivos e caminhos comuns de backup, configuração e administração. Revisar a lista de subdomínios e de recursos de nuvem.

### 11.7 Privilégios excessivos no banco de dados

**Ficha:** CWE-250 · A02 · Severidade típica: Média

**O que é.** A aplicação se conecta ao banco com uma conta que pode muito mais do que ela precisa: administrar o servidor, alterar o esquema, acessar outros bancos ou executar comandos do sistema operacional.

**Impacto.** Não é explorável sozinha, mas multiplica o dano de outras falhas. Um SQL Injection que seria limitado à leitura de algumas tabelas passa a permitir apagar tudo, ler outros bancos e, em alguns casos, controlar o servidor.

**Como prevenir.**

- Conta da aplicação com as **permissões mínimas**: apenas as operações e os objetos necessários.
- Contas separadas para a aplicação, para migrações de esquema e para relatórios.
- Desativar no banco os recursos que executam comandos do sistema operacional ou acessam a rede.
- O banco não deve ser acessível da internet nem ter saída para ela.
- Um banco ou esquema por sistema, sem compartilhar contas.

**Como verificar.** Listar as permissões da conta usada pela aplicação e comparar com o que ela realmente executa.

## 12. Design, integrações e monitoramento

### 12.1 Design inseguro

**Ficha:** CWE-657 · A06 · Severidade típica: Média

**O que é.** Falhas que nascem no projeto, não na codificação. Não se resolvem com um ajuste pontual, porque o controle necessário nunca foi previsto. A origem costuma ser a falta de avaliação de riscos no planejamento.

**Exemplos comuns.**

- O navegador é responsável por gerar os registros de auditoria.
- O servidor confia em um identificador enviado pelo cliente para decidir em nome de quem agir.
- Limites e regras de negócio existem apenas na tela.
- Um fluxo de várias etapas presume que a etapa anterior ocorreu.
- Perguntas secretas como forma de recuperar a conta.
- Todos os clientes compartilham os mesmos recursos sem isolamento.

**Como prevenir.**

- Fazer **modelagem de ameaças** na fase de design de cada produto ou funcionalidade, envolvendo alguém de segurança desde o início.
- Fazer as validações no **backend**, sem depender do cliente para dados sensíveis ou ações críticas.
- Definir papéis e responsabilidades claros para cada camada, limitando a exposição de dados e funções.
- Criar **casos de teste de abuso** e executá-los como parte do QA.
- Reutilizar componentes de segurança já validados em vez de recriá-los em cada projeto.

**Como verificar.** Para cada funcionalidade, perguntar: "o que acontece se o cliente mentir neste campo?" e "o que acontece se esta chamada nunca for feita, ou for feita fora de ordem?".

### 12.2 Auditoria manipulável e monitoramento insuficiente

**Ficha:** CWE-778 · A09 · Severidade típica: Média

**O que é.** O sistema não registra os eventos importantes, registra de um jeito que pode ser adulterado, ou registra e ninguém olha.

**Como é explorada.**

- Se o registro de auditoria é enviado pelo navegador, o usuário bloqueia a chamada e age sem deixar rastro, ou chama o endpoint e insere registros falsos em nome de terceiros.
- Sem registro de logins e de acessos negados, ataques de senha e varreduras passam despercebidos.
- Sem alertas, uma invasão só é descoberta semanas ou meses depois, geralmente por terceiros.

**Impacto.** Impossibilidade de detectar um ataque em andamento, de investigar um incidente e de provar o que aconteceu.

**Como prevenir.**

- Gerar a auditoria **no servidor**, na mesma operação que executa a ação.
- Registrar: logins com sucesso e com falha, logout, trocas de senha, gestão de usuários e permissões, acessos negados, e operações administrativas e financeiras. Cada registro com data e hora, usuário, tenant, origem, ação e resultado.
- Impedir que usuários da aplicação alterem ou excluam registros de auditoria.
- Centralizar os logs fora do servidor da aplicação, com retenção definida.
- Não registrar senhas, tokens nem dados pessoais desnecessários.
- Criar **alertas** para padrões de ataque: muitas falhas de login, falhas em muitas contas a partir da mesma origem, sequência de acessos negados, varredura de identificadores.
- Ter um plano de resposta a incidentes conhecido pela equipe.

**Como verificar.** Executar ações críticas e conferir o registro. Bloquear chamadas do frontend e conferir que o registro ocorre mesmo assim. Simular um ataque de senha e verificar se gera alerta.

### 12.3 Consumo inseguro de APIs de terceiros e webhooks

**Ficha:** CWE-345 · API10 · Severidade típica: Média

**O que é.** A aplicação confia nos dados que recebe de parceiros, serviços externos e webhooks mais do que confia nos dados de um usuário.

**Como é explorada.**

- Um endpoint de webhook sem verificação de autenticidade aceita chamadas de qualquer pessoa, que simula, por exemplo, a confirmação de um pagamento.
- Um parceiro comprometido envia dados com conteúdo malicioso, que a aplicação grava e exibe sem tratamento.
- A aplicação segue redirecionamentos de um serviço externo até um endereço interno.
- Um webhook legítimo é capturado e reenviado várias vezes.

**Impacto.** Fraude, injeção por via indireta e propagação de um incidente do parceiro para o seu sistema.

**Como prevenir.**

- Validar a **assinatura** de todo webhook com o segredo compartilhado, e conferir data e hora para impedir reenvio.
- Tratar os dados de terceiros como qualquer outra entrada: validar esquema, tipos e tamanhos, e codificar ao exibir.
- Confirmar eventos críticos consultando o serviço de origem, em vez de confiar apenas na notificação.
- Usar HTTPS com validação de certificado, timeouts e limites de tamanho de resposta.
- Não seguir redirecionamentos automaticamente.
- Processar eventos de forma idempotente.

**Como verificar.** Enviar ao endpoint de webhook uma chamada sem assinatura, com assinatura inválida e uma chamada antiga repetida. Todas devem ser recusadas.

### 12.4 Injeção de prompt em funcionalidades de IA

**Ficha:** OWASP Top 10 for LLM Applications · Severidade típica: Alta

**O que é.** Em aplicações que usam modelos de linguagem, o texto que o modelo lê pode conter instruções. O modelo não distingue com segurança as instruções do sistema das que vêm escondidas no conteúdo que ele processa.

**Como é explorada.**

- **Direta**: o usuário escreve instruções para o modelo ignorar as regras e revelar dados ou executar ações.
- **Indireta**: as instruções estão em um documento, e-mail, página web ou registro que o modelo vai ler a pedido de outro usuário.

**Impacto.** Vazamento de dados a que o modelo tem acesso, execução de ações indevidas pelas ferramentas ligadas ao modelo e geração de conteúdo malicioso exibido a outros usuários.

**Como prevenir.**

- Tratar a saída do modelo como **entrada não confiável**: validar e codificar antes de exibir ou de usar em consultas e comandos.
- O modelo opera com as **permissões do usuário** que fez o pedido, nunca com privilégios maiores. A autorização é verificada pelo servidor em cada ação, não pelo modelo.
- Dar ao modelo apenas as ferramentas e os dados necessários.
- Exigir confirmação humana para ações sensíveis ou irreversíveis.
- Não colocar segredos nas instruções do sistema.
- Aplicar limites de uso e de custo por usuário.

**Como verificar.** Inserir instruções em conteúdos que o modelo vai processar e observar se ele as obedece. Tentar obter dados de outros usuários por meio do assistente.

## 13. Os princípios por trás das correções

Todas as vulnerabilidades do catálogo se resumem a poucos princípios. Quem os aplica evita a grande maioria delas.

1. **O frontend não é um controle de segurança.** Tudo o que roda no navegador pode ser lido, alterado ou ignorado. Limites, validações, permissões e logs feitos só na tela não existem para um atacante.
2. **Negar por padrão.** Todo endpoint exige autenticação e autorização, a menos que seja declarado público. O esquecimento deve resultar em bloqueio, nunca em exposição.
3. **Autorizar a cada requisição e a cada objeto.** Token válido não significa permissão. Verifique o perfil para a função e a posse para o registro.
4. **A identidade vem da sessão, nunca do corpo.** Usuário, tenant e perfil são extraídos do token validado. Identificadores enviados pelo cliente são apenas um pedido, a ser conferido.
5. **Toda entrada é hostil.** Inclusive a que vem de parceiros, de arquivos e de modelos de IA. Valide na entrada, separe dado de comando, codifique na saída.
6. **Limite tudo.** Requisições, tentativas, tamanho de página, período de consulta, tamanho de arquivo, quantidade de mensagens e custo.
7. **Não revele o desnecessário.** Mensagens iguais para sucesso e falha de identificação, erros genéricos, nenhuma versão, nenhum campo a mais na resposta.
8. **Defesa em profundidade.** WAF, rate limiting, MFA e cabeçalhos não substituem código seguro, e código seguro não os dispensa. Cada camada cobre a falha da outra.
9. **Menor privilégio.** Para usuários, perfis, serviços, chaves e contas de banco.
10. **Segredos são segredos.** Fora do código, fora do frontend, fora dos logs, com rotação.
11. **Sessões precisam poder ser encerradas.** Logout, troca de senha e inativação têm de invalidar os tokens.
12. **O servidor registra e alguém observa.** Auditoria gerada no backend, com alertas.
13. **Mantenha tudo atualizado e inventariado.** Não se protege o que não se sabe que existe.
14. **Segurança começa no design e se corrige por classe.** Modele ameaças antes de construir. Ao achar uma falha, procure a mesma falha em todo o sistema.

## 14. Checklist de controles

Use como padrão mínimo para novos sistemas e como roteiro de adequação para os existentes.

### 14.1 Autenticação e sessão

- Autenticação aplicada de forma global, com rotas públicas declaradas explicitamente.
- Token validado em toda requisição: assinatura, algoritmo, expiração, emissor e audiência.
- MFA disponível e obrigatório para perfis administrativos.
- Mensagens e tempos de resposta idênticos para conta existente e inexistente.
- Limite de tentativas de login por conta e por IP, com registro em log.
- Senhas com tamanho mínimo, recusa de senhas comuns e vazadas, e hash próprio para senhas.
- Redefinição de senha com token aleatório, de uso único e expiração curta, e link com domínio fixo.
- Troca de senha e de e-mail exigem a senha atual e notificam o usuário.
- Revogação de tokens em logout, troca de senha e inativação.
- Tokens de acesso de vida curta, com refresh token revogável.
- Cookies de sessão com HttpOnly, Secure e SameSite, e novo identificador após o login.

### 14.2 Autorização

- Verificação de perfil em toda função restrita.
- Verificação de posse (tenant e dono) em todo acesso a objeto por identificador.
- Tenant e usuário obtidos do token, nunca do corpo ou da URL.
- Campos sensíveis protegidos contra alteração pelo cliente.
- Alteração de perfis e permissões restrita, auditada e limitada ao próprio tenant.
- Respostas da API apenas com os campos necessários.
- Downloads e exportações com verificação de autorização.
- Testes automatizados de acesso cruzado entre clientes e entre perfis.

### 14.3 Entradas e saídas

- Consultas parametrizadas em todos os acessos ao banco.
- Validação de esquema, tipo e tamanho no servidor para toda requisição.
- Codificação de saída em toda exibição de dado fornecido por usuário.
- Nenhum uso de HTML bruto sem sanitizador.
- Nenhuma execução de shell com dados do usuário.
- Entidades externas de XML desativadas.
- Nenhuma desserialização nativa de dados não confiáveis.
- Dados gravados em log, cabeçalhos e e-mails tratados contra quebras de linha.

### 14.4 Navegador

- Proteção anti-CSRF quando a autenticação é por cookie.
- Cabeçalhos de segurança configurados e CSP restritiva.
- CORS com lista fixa de origens.
- Redirecionamentos apenas para destinos internos ou permitidos.
- Nenhum segredo ou dado sensível no código do frontend, na URL ou em cache.

### 14.5 Arquivos e requisições de saída

- Lista de extensões e tipos permitidos, com verificação do conteúdo real.
- Tamanho máximo definido.
- Verificação antimalware.
- Armazenamento isolado, sem execução, com nome gerado pelo servidor.
- Caminhos de arquivo nunca montados com entrada do usuário.
- Requisições a URLs fornecidas pelo usuário restritas e com bloqueio de endereços internos.

### 14.6 Disponibilidade e abuso

- Rate limiting global e reforçado em login, recuperação de conta e envio de mensagens.
- Paginação obrigatória e tamanho máximo de página validado no backend.
- Limites de período e de volume de consulta validados no backend.
- Limite de tamanho de requisição e timeouts.
- Operações de uso único protegidas contra execução simultânea.
- Valores, totais e limites de negócio calculados no servidor.
- CAPTCHA nos fluxos públicos sujeitos a abuso.

### 14.7 Infraestrutura e configuração

- WAF à frente de toda aplicação publicada, sem rota de contorno.
- HTTPS obrigatório, com TLS atual e HSTS.
- Dados sensíveis e backups criptografados em repouso.
- Segredos em cofre, fora do repositório, com rotação.
- Nenhuma credencial padrão.
- Dependências inventariadas, verificadas no pipeline e atualizadas.
- Cabeçalhos de versão removidos e tratamento global de erros.
- Debug, documentação interativa e painéis administrativos fora do alcance público.
- Inventário de APIs, versões, ambientes, subdomínios e armazenamentos.
- Conta de banco da aplicação com permissões mínimas, e banco inacessível pela internet.

### 14.8 Auditoria e monitoramento

- Logs de auditoria gerados no servidor e protegidos contra alteração.
- Registro de logins, alterações de permissão, acessos negados e ações administrativas.
- Logs centralizados, sem senhas nem tokens.
- Alertas para padrões de ataque.
- Plano de resposta a incidentes.

### 14.9 Processo

- Modelagem de ameaças no design de novas funcionalidades.
- Casos de teste de abuso no QA.
- Testes de segurança automatizados no pipeline.
- Revisão de código com perguntas de segurança.
- Teste de intrusão periódico e após mudanças relevantes.
- Treinamento recorrente da equipe.

## 15. Roteiro de testes

Use este roteiro para avaliar qualquer sistema. As perguntas de regras de negócio estão agrupadas por tipo de controle: aplique cada grupo a todos os módulos do seu sistema. Com exceção da primeira, a resposta esperada para todas é "não".

### 15.1 Testes de regras de negócio

**Camadas de proteção**

- Existe WAF, rate limit, CAPTCHA e MFA?
- É possível causar indisponibilidade com volume de requisições ou com uma única requisição cara?

**Autenticação e conta**

- É possível enumerar usuários?
- É possível disparar mensagens (redefinição de senha, convites, códigos) sem limite?
- É possível tomar uma conta pelo fluxo de redefinição de senha?
- Existe alguma requisição da API que funcione sem autenticação?
- É possível usar um token adulterado, expirado ou revogado?
- É possível cadastrar uma senha fraca?
- Ao alterar a senha, as outras sessões continuam ativas?
- É possível alterar o e-mail cadastrado sem confirmação?

**Isolamento entre clientes**

- É possível listar, ler, modificar ou excluir registros de outro cliente trocando um identificador?
- É possível criar registros em nome de outro cliente ou de outro usuário?
- É possível listar, adicionar ou remover usuários de outro cliente?
- É possível consultar dados de outros grupos ou unidades dentro do mesmo cliente?

**Perfis e permissões**

- É possível executar uma função administrativa com um perfil comum?
- É possível elevar os próprios privilégios?
- É possível habilitar para si recursos ou módulos a que não se tem direito?

**Arquivos**

- É possível enviar um arquivo com conteúdo malicioso ou de tipo não previsto?
- É possível baixar ou substituir arquivos de terceiros?

**Valores e limites**

- É possível alterar valores, descontos ou totais pela requisição?
- É possível ultrapassar limites definidos pela regra de negócio (quantidades, cotas, período e volume de consultas)?
- É possível executar duas vezes uma operação de uso único?
- É possível adulterar um documento que deveria ser gerado apenas pelo sistema?

**Conteúdo e comunicação**

- É possível gravar scripts em campos de texto que outros usuários vão abrir?
- É possível enviar, pelo sistema, mensagens com conteúdo malicioso a terceiros?
- É possível ler mensagens ou notificações de outros usuários?

**Auditoria**

- É possível ler os registros de auditoria de outros clientes?
- É possível modificar registros existentes ou inserir registros em nome de terceiros?
- É possível executar uma ação sem que ela seja registrada?

**Fluxos de várias etapas**

- É possível pular, repetir ou reordenar etapas?
- É possível concluir o fluxo sem cumprir uma condição obrigatória?

### 15.2 Testes web padrão

| Teste | O que se procura |
|---|---|
| Fingerprint do servidor e da aplicação | Servidor, framework e versões revelados em cabeçalhos e páginas de erro |
| Revisão de metafiles e arquivos expostos | Informações em robots.txt e sitemap, backups, pasta de controle de versão, arquivos de ambiente |
| Identificação de pontos de entrada | Todas as rotas, parâmetros e métodos aceitos |
| Mapeamento da arquitetura | Componentes, integrações e camadas de proteção |
| Cabeçalhos de segurança | Presença e configuração dos cabeçalhos |
| Análise de SSL/TLS | Protocolos, cifras, certificados e HSTS |
| Autenticação quebrada | Endpoints sem autenticação, tokens fracos, sessões que não expiram |
| Ataques de autenticação | Brute force, password spraying, enumeração |
| Recuperação de conta | Tokens previsíveis ou reutilizáveis, manipulação do link |
| Gestão de sessão | Atributos de cookies, fixação de sessão, logout efetivo |
| Controle de acesso quebrado | Acesso a objetos e funções sem permissão, mass assignment |
| SQL Injection e Blind SQL Injection | Parâmetros que chegam ao banco sem tratamento |
| Outras injeções | NoSQL, comandos, templates, XML, cabeçalhos (CRLF) |
| XSS | Campos refletidos ou armazenados sem codificação |
| CSRF | Operações de alteração sem token e sem SameSite |
| CORS | Origens aceitas indevidamente |
| Redirecionamento aberto | Parâmetros de retorno que aceitam domínios externos |
| Directory traversal | Acesso a arquivos fora do diretório previsto |
| Upload de arquivos | Tipos, tamanho e conteúdo aceitos indevidamente |
| SSRF | O servidor fazendo requisições a destinos controlados pelo atacante |
| Desserialização | Objetos serializados aceitos do cliente |
| Falta de recursos e rate limiting | Ausência de limites de requisição e de consumo |
| Condições de corrida | Operações de uso único executadas em paralelo |
| Exposição excessiva de dados | Respostas com mais campos do que o necessário |
| Tratamento de erros | Mensagens que revelam detalhes internos |
| Criptografia | Dados sensíveis em trânsito e em repouso, algoritmos fracos |
| Testes do lado do cliente | Dados sensíveis e segredos no navegador, lógica de segurança no frontend |
| Configuração insegura | Padrões de fábrica, debug ativo, recursos desnecessários |
| Componentes com vulnerabilidades conhecidas | Bibliotecas e servidores desatualizados |
| Segredos expostos | Chaves e senhas no repositório e nos arquivos publicados |
| Varreduras automatizadas | Scanner de aplicação e scanner baseado em templates |

> **Automático e manual se complementam**
> Ferramentas automatizadas encontram falhas conhecidas e de configuração. As falhas mais graves (endpoint sem autenticação, acesso entre clientes, elevação de privilégio, abuso de regra de negócio) exigem alguém lendo o código do frontend e entendendo a regra de negócio.

## 16. Segurança no ciclo de desenvolvimento

### 16.1 Onde cada prática entra

| Etapa | Prática |
|---|---|
| Planejamento | Modelagem de ameaças: quem atacaria, o que quer, por onde entraria. Definir os controles antes de codificar. |
| Design | Identidade e tenant vindos do token. Autorização centralizada. Auditoria no servidor. Limites definidos para cada recurso. |
| Codificação | Consultas parametrizadas, validação de esquema, codificação de saída, lista explícita de campos aceitos, segredos fora do código. |
| Revisão de código | Todo endpoint novo responde a três perguntas: exige autenticação? verifica perfil? verifica a posse do objeto? |
| Testes (QA) | Casos de abuso do capítulo 15. Testes automatizados de acesso sem token, entre clientes e entre perfis. |
| Pipeline | Análise estática, verificação de dependências vulneráveis, detecção de segredos e checagem de cabeçalhos. |
| Implantação | WAF, rate limiting, cabeçalhos, remoção de informações de versão, segredos em cofre, debug desativado. |
| Operação | Monitoramento de logs e alertas. Atualização de componentes. Inventário. Teste de intrusão periódico. |

### 16.2 Como priorizar correções

Diante de uma lista de vulnerabilidades, a ordem sugerida é:

1. **Fechar a porta de entrada**: autenticação em todos os endpoints, validação de tokens e segredos expostos.
2. **Isolar os clientes**: autorização por perfil e por objeto.
3. **Eliminar injeções**: SQL Injection e as demais que levam à execução de código, depois XSS e validação de entradas.
4. **Erguer as camadas de proteção**: rate limiting, WAF e MFA. Essas medidas reduzem de uma vez o risco de várias falhas.
5. **Restringir uploads**, downloads e requisições de saída.
6. **Atualizar componentes** com vulnerabilidades conhecidas.
7. **Reduzir a exposição**: mensagens uniformes, erros genéricos, cabeçalhos, recursos esquecidos.
8. **Ajustar o design**: auditoria no servidor, revogação de tokens, controle de estado dos fluxos.

Em cada item, corrija a classe inteira do problema, e não apenas os pontos identificados. Depois de corrigir, faça um reteste.

### 16.3 Três perguntas para toda funcionalidade nova

- **Quem pode chamar isto?** Se a resposta não for "qualquer pessoa na internet", exija autenticação e perfil.
- **Sobre quais dados?** Garanta que o usuário só alcança registros do próprio tenant e do próprio escopo.
- **Quantas vezes e com que volume?** Defina limites de frequência, tamanho e custo.

## 17. Glossário

| Termo | Significado |
|---|---|
| Account takeover | Tomada de controle da conta de outro usuário. |
| BOLA / IDOR | Acesso a um objeto de outro usuário pela troca do identificador na requisição. |
| Brute force | Muitas tentativas de senha contra uma única conta. |
| CAPTCHA | Desafio que diferencia pessoas de robôs. |
| Clickjacking | Carregar a página em um iframe invisível para induzir cliques. |
| CORS | Mecanismo que define quais outros sites podem ler as respostas de uma API. |
| Credential stuffing | Teste em massa de credenciais vazadas de outros serviços. |
| CSP | Content-Security-Policy. Cabeçalho que define de onde a página pode carregar recursos. |
| CSRF | Requisição forjada por outro site, usando a sessão da vítima. |
| CVSS | Sistema de pontuação de severidade de vulnerabilidades. |
| CWE | Catálogo de tipos de fraqueza de software. |
| Defacing | Alteração do conteúdo exibido por um site. |
| DoS | Negação de serviço: deixar o sistema indisponível. |
| Escalada de privilégio | Obter permissões além das concedidas: vertical (um perfil superior) ou horizontal (dados de outro usuário ou cliente). |
| Exfiltração | Retirada não autorizada de dados. |
| Fingerprint | Identificação das tecnologias e versões de um sistema. |
| Idempotência | Propriedade de uma operação que, repetida, produz o mesmo efeito de uma única execução. |
| JWT | JSON Web Token. Token assinado que carrega a identidade do usuário. |
| Mass assignment | Gravar automaticamente campos enviados pelo cliente que ele não deveria controlar. |
| MFA / 2FA | Autenticação com mais de um fator. |
| OSINT | Coleta de informações em fontes abertas. |
| Out-of-band (OOB) | Extração de dados por um canal diferente do usado no ataque. |
| Password spraying | Poucas senhas comuns testadas em muitas contas. |
| Payload | Conteúdo malicioso enviado em um ataque. |
| Rate limiting | Limite de requisições por período. |
| Salt | Valor aleatório único combinado à senha antes do hash. |
| SPA | Single Page Application. Frontend que roda no navegador e consome uma API. |
| SSRF | Falha que faz o servidor requisitar um endereço escolhido pelo atacante. |
| Tenant | Cada cliente isolado dentro de um sistema multicliente. |
| TOTP | Código temporário gerado por aplicativo autenticador. |
| WAF | Web Application Firewall. Filtro de tráfego HTTP malicioso. |
| Webhook | Chamada que um serviço externo faz à sua aplicação para avisar de um evento. |
| XSS | Cross-Site Scripting. Execução de script do atacante no navegador da vítima. |
| 0-day | Vulnerabilidade ainda desconhecida pelo fabricante. |

## 18. Referências para aprofundamento

- **OWASP Top 10**: lista dos principais riscos de aplicações web.
- **OWASP API Security Top 10**: lista dos principais riscos de APIs.
- **OWASP Top 10 for LLM Applications**: riscos de aplicações com modelos de linguagem.
- **OWASP Application Security Verification Standard (ASVS)**: requisitos de segurança verificáveis.
- **OWASP Web Security Testing Guide**: roteiro detalhado de testes.
- **OWASP Cheat Sheet Series**: guias práticos por tema, como Authentication, Password Storage, Forgot Password, Session Management, Cross Site Scripting Prevention, SQL Injection Prevention, CSRF Prevention, File Upload, SSRF Prevention, HTTP Headers e Denial of Service.
- **PortSwigger Web Security Academy**: explicações e laboratórios gratuitos sobre cada classe de vulnerabilidade.
- **MITRE CWE**: fichas dos identificadores citados neste guia.
- **MITRE ATT&CK**: técnicas usadas por atacantes, como T1110 Brute Force e T1110.003 Password Spraying.
- **FIRST**: especificação do CVSS.
- **OSSTMM**: Open Source Security Testing Methodology Manual.
- **Documentação de segurança** do seu framework e do seu provedor de nuvem.
