# Padrão de Segurança para Aplicações Web e APIs

Instruções para agentes de IA que projetam, escrevem, revisam ou adequam código.

Autor: Dolglas Mesquita. Licença: Creative Commons Atribuição 4.0 Internacional (CC BY 4.0), https://creativecommons.org/licenses/by/4.0/deed.pt-br

## 1. O que é este documento e como usá-lo

Este é o padrão de segurança a ser seguido em qualquer sistema que exponha interface web ou API. Cada regra corresponde a uma classe de vulnerabilidade conhecida e explorada na prática, classificada segundo OWASP e CWE.

O padrão vale para qualquer linguagem e framework: as regras descrevem o comportamento exigido, e você, agente, escolhe o mecanismo idiomático da stack do projeto para cumpri-lo.

Há dois modos de uso:

- **Projeto novo ou funcionalidade nova**: aplique as regras da seção 4 desde o primeiro commit e entregue os testes da seção 5. Antes de dar o trabalho por concluído, percorra a seção 7.
- **Projeto existente**: siga o procedimento de auditoria e adequação da seção 6.

Significado dos termos: **deve** indica requisito obrigatório. **Recomendado** indica o caminho preferido, que só pode ser dispensado com justificativa registrada na entrega.

### Como se comportar diante deste padrão

- Trate as regras como requisitos do projeto, com o mesmo peso dos requisitos funcionais. Uma funcionalidade que funciona mas viola uma regra não está pronta.
- Se um pedido do usuário conflitar com uma regra (por exemplo, "deixa esse endpoint aberto por enquanto"), não implemente a violação em silêncio nem recuse em silêncio: explique o risco em uma ou duas frases, proponha a alternativa segura e siga a decisão explícita do usuário, deixando a exceção registrada no código e na entrega.
- Nunca enfraqueça um controle para fazer um teste passar, e nunca remova um teste de segurança que falha. Corrija a causa.
- Quando uma regra depender de algo fora do código (WAF, provedor de MFA, configuração de servidor), implemente o que for possível no repositório e liste claramente na entrega o que precisa ser feito por pessoas ou por infraestrutura.
- Ao encontrar uma falha, procure a mesma classe de falha em todo o código, não apenas no ponto em que a encontrou. A mesma prática costuma estar repetida em vários lugares.
- Regras que não se aplicam ao projeto (por exemplo, upload em um sistema que não recebe arquivos) são simplesmente ignoradas. Não crie funcionalidade só para cumprir uma regra.
- Só execute testes ofensivos (carga, varredura, envio de payloads) contra ambientes locais ou de homologação do próprio projeto. Nunca contra produção ou sistemas de terceiros.

## 2. Modelo de ameaça que você deve assumir

Escreva o código partindo destas premissas:

1. **O atacante conhece toda a API.** Rotas, métodos e formato dos corpos estão nos arquivos JavaScript do frontend. Não existe endpoint "escondido".
2. **O atacante não usa o frontend.** Ele chama a API diretamente. Qualquer limite, validação, permissão ou registro feito apenas na interface é inexistente.
3. **O atacante conhece os logins.** E-mails seguem padrões e vazam por fontes públicas.
4. **O atacante tem uma conta.** Em um sistema multicliente, qualquer usuário de qualquer cliente é um atacante em potencial contra os demais.
5. **O atacante automatiza e paraleliza.** Tudo o que pode ser chamado uma vez pode ser chamado um milhão de vezes, e simultaneamente.
6. **Dados externos mentem.** Vale para o que vem do usuário, de arquivos, de parceiros, de webhooks e de modelos de IA.
7. **As falhas se encadeiam.** Uma exposição "baixa" (versão no cabeçalho, mensagem de erro diferente) é o degrau para uma falha crítica. Não descarte itens por parecerem pequenos.

## 3. Princípios

- **P1. Frontend não é controle de segurança.** Toda regra é imposta no servidor.
- **P2. Negar por padrão.** Autenticação e autorização são globais; o que é público ou permitido é declarado explicitamente.
- **P3. Autorizar cada requisição e cada objeto.** Token válido não é permissão.
- **P4. Identidade vem da sessão.** Nunca de corpo, URL, query string ou cabeçalho controlado pelo cliente.
- **P5. Toda entrada é hostil.** Validar na entrada, separar dado de comando, codificar na saída.
- **P6. Limitar tudo.** Frequência, volume, tamanho, concorrência e custo.
- **P7. Não revelar o desnecessário.** Respostas uniformes, erros genéricos, sem versões, sem campos a mais.
- **P8. Defesa em profundidade.** Camadas externas não dispensam código seguro, e vice-versa.
- **P9. Menor privilégio.** Para usuários, perfis, serviços, chaves e contas de banco.
- **P10. Segredos fora do código.** E fora do frontend e dos logs.
- **P11. O servidor registra.** Auditoria é gerada no backend.
- **P12. Componentes conhecidos e atualizados.**

## 4. Regras

Cada regra traz o **porquê** (o que um atacante consegue sem ela) e, quando útil, **como verificar**.

### 4.1 Autenticação (AUTH)

**AUTH-01. Autenticação global por padrão.** A exigência de token válido deve ser configurada de forma global (middleware, filtro ou política padrão). Rotas públicas são exceções marcadas explicitamente e listadas em um único lugar conhecido.
- Porquê: um endpoint esquecido sem autenticação, como o de criação de usuário, basta para alguém criar um administrador sem credencial alguma. A ausência de tela para a função não a protege.
- Verificar: teste automatizado que percorre todas as rotas registradas e exige 401 sem token em toda rota fora da lista de públicas.

**AUTH-02. Validação completa do token.** Em toda requisição protegida, validar assinatura, expiração, emissor e audiência, com o algoritmo fixado na configuração. Rejeitar o algoritmo `none` e tokens assinados com algoritmo diferente do configurado. Usar a biblioteca oficial da plataforma, não validação manual.
- Porquê: validação incompleta permite forjar tokens e assumir a identidade de qualquer usuário.
- Verificar: testes com token ausente, malformado, expirado, adulterado, sem assinatura e com algoritmo trocado. Todos resultam em 401.

**AUTH-03. Respostas uniformes de identificação.** Login, cadastro, redefinição de senha e reenvio de e-mail devem retornar o mesmo corpo, o mesmo código HTTP e tempo de resposta equivalente, exista a conta ou não. Exemplos: "Usuário ou senha inválidos"; "Se o e-mail estiver cadastrado, você receberá as instruções".
- Porquê: respostas diferentes permitem confirmar quais contas existem, insumo para ataques de senha e phishing.
- Verificar: teste que compara as respostas para conta existente e inexistente.

**AUTH-04. Tempo de resposta constante no login.** Diferenças constantes acima de 10 ms já revelam se a conta existe. Para conta inexistente, executar a verificação de hash contra um valor fictício ou aplicar um tempo mínimo fixo a toda tentativa. Ao trocar algoritmo de hash ou custo, garantir tempos equivalentes para credenciais antigas e novas.

**AUTH-05. Limite de tentativas de autenticação.** Limitar tentativas por conta e por origem, com atraso progressivo ou bloqueio temporário. Não usar bloqueio permanente, que permite travar contas de terceiros. Recomendado: CAPTCHA após falhas repetidas. O mesmo vale para validação de códigos de MFA e de tokens de redefinição.
- Porquê: tentativas ilimitadas viabilizam brute force, credential stuffing e password spraying.
- Verificar: teste que excede o limite e recebe 429.

**AUTH-06. MFA.** O sistema deve oferecer segundo fator (recomendado TOTP ou chave de segurança) e permitir que administradores o tornem obrigatório para seus usuários. Recomendado: obrigatório para perfis administrativos. O token de sessão só é emitido após o segundo fator, e não pode existir caminho alternativo que o emita sem ele.

**AUTH-07. Política de senhas.** Exigir tamanho mínimo (recomendado 12), aceitar senhas longas e frases, e recusar senhas comuns ou presentes em vazamentos conhecidos.

**AUTH-08. Armazenamento de senhas.** Armazenar apenas com algoritmo próprio para senhas (Argon2id, bcrypt, scrypt ou PBKDF2), com salt único por usuário. É proibido guardar senha em texto puro, com criptografia reversível ou com hash rápido (MD5, SHA-1, SHA-256 simples). Senhas nunca vão para logs nem para e-mails.
- Porquê: com hash rápido ou sem salt, um vazamento do banco expõe todas as senhas.

**AUTH-09. Recuperação e ativação de conta.** O token do link deve ser aleatório (gerador criptograficamente seguro), longo, de uso único, com expiração curta, vinculado ao usuário, guardado como hash e invalidado após o uso. O token nunca é devolvido na resposta da API. O link é montado com um domínio fixo de configuração, nunca com o cabeçalho Host ou outro dado da requisição. Endpoints de ativação de conta só funcionam para contas no estado que justifica o envio.
- Porquê: tokens previsíveis ou reutilizáveis, e links montados com dados da requisição, permitem tomar a conta de outra pessoa.
- Verificar: testes que reutilizam o link, usam link expirado, alteram o cabeçalho Host e trocam o usuário na etapa final.

**AUTH-10. Alterações sensíveis da conta.** Trocar senha ou e-mail estando logado exige a senha atual. O novo e-mail é confirmado antes de efetivado. O usuário é notificado no endereço anterior. A troca de senha encerra as demais sessões.

### 4.2 Sessão e tokens (SESS)

**SESS-01. Revogação.** Deve existir mecanismo para invalidar tokens antes da expiração: lista de bloqueio em armazenamento centralizado, consultada a cada requisição (o token fica na lista apenas até a própria expiração), ou tokens de acesso de vida curta com refresh tokens revogáveis e rotativos.
- Porquê: sem revogação, um token roubado continua válido mesmo depois de a vítima trocar a senha.

**SESS-02. Eventos que encerram sessões.** Logout invalida o token atual. Troca ou redefinição de senha, inativação, exclusão e alteração de perfil invalidam todas as sessões do usuário.
- Verificar: teste que reutiliza um token após cada um desses eventos e recebe 401.

**SESS-03. Estado atual do usuário.** Usuário inativo ou removido não pode operar, mesmo com token ainda dentro da validade. Permissões são conferidas contra o estado atual, não apenas contra o que está gravado no token.

**SESS-04. Transporte e armazenamento.** Recomendado: token de sessão em cookie `HttpOnly`, `Secure` e `SameSite`. Evitar `localStorage` e `sessionStorage` para tokens de sessão. Token ou identificador de sessão nunca trafega na URL.
- Porquê: tokens acessíveis a scripts são roubados por XSS; tokens em URL vazam por histórico, logs e Referer.

**SESS-05. Ciclo de vida.** Gerar novo identificador de sessão no login e em toda mudança de privilégio. Definir expiração por inatividade e expiração absoluta. Não colocar dados sensíveis dentro do token, cujo conteúdo é legível.

### 4.3 Autorização (AUTHZ)

**AUTHZ-01. Verificação de função.** Todo endpoint restrito deve verificar no servidor se o perfil do usuário autenticado pode executar aquela operação. Usar o mecanismo declarativo da stack (policies, guards, decorators) em vez de condicionais espalhadas. Um endpoint novo sem política definida fica inacessível.
- Porquê: esconder um menu não impede ninguém de chamar o endpoint por trás dele.
- Verificar: teste em que um perfil comum chama cada função administrativa e recebe 403.

**AUTHZ-02. Verificação de objeto.** Todo acesso a um registro por identificador (leitura, alteração, exclusão, download, exportação) deve confirmar que o registro pertence ao tenant e ao escopo do usuário autenticado. Recomendado: filtro global de tenant na camada de dados, para que o esquecimento resulte em "não encontrado" e não em vazamento.
- Porquê: sem essa verificação, trocar ou incrementar o identificador na URL dá acesso aos dados de todos os clientes.
- Verificar: teste em que o usuário do cliente A tenta ler, alterar e excluir cada tipo de recurso do cliente B. Resultado esperado: 404 ou 403, e nenhum dado alterado.

**AUTHZ-03. Identidade somente da sessão.** Usuário, tenant e perfil usados em decisões e em gravações vêm exclusivamente do token validado. Um e-mail, id de usuário ou id de cliente recebido no corpo, na URL ou em cabeçalho nunca define em nome de quem a ação é executada; se for necessário recebê-lo, ele é conferido contra as permissões de quem chamou.
- Porquê: se o cliente informa a identidade, basta trocá-la para agir em nome de outro.

**AUTHZ-04. Proteção contra mass assignment.** Cada endpoint aceita apenas uma lista explícita de campos (DTO ou esquema de entrada). Nunca vincular o corpo da requisição diretamente à entidade persistida. Campos como perfil, permissões, tenant, status, dono, saldo e flags administrativas só podem ser alterados por endpoints específicos e com autorização própria.
- Porquê: um usuário comum que envia o campo de perfil com valor de administrador se promove sozinho.
- Verificar: teste que envia campos sensíveis extras e confirma que não foram gravados.

**AUTHZ-05. Gestão de permissões.** Somente perfis autorizados alteram perfis e permissões, apenas dentro do próprio tenant, e nunca concedendo privilégio superior ao próprio. Um usuário não altera o próprio perfil. Toda alteração gera registro de auditoria.

**AUTHZ-06. Resposta mínima.** As respostas da API contêm apenas os campos necessários à tela, por meio de DTOs de saída. Nunca serializar a entidade inteira, e nunca devolver hash de senha, tokens, segredos ou dados internos.

**AUTHZ-07. Identificadores.** Recomendado: identificadores não sequenciais (UUID) em recursos expostos. Isso é camada adicional e não substitui AUTHZ-02.

### 4.4 Entradas e injeções (INPUT)

**INPUT-01. Consultas parametrizadas.** Todo acesso a banco de dados usa parâmetros ou ORM com parâmetros. É proibido montar SQL por concatenação ou interpolação de valores externos, inclusive dentro de stored procedures com SQL dinâmico. Para trechos que não aceitam parâmetro (ORDER BY, nome de coluna ou tabela), mapear a entrada para uma lista fixa de valores permitidos.
- Porquê: SQL Injection dá leitura, alteração e exclusão de todo o banco.
- Verificar: busca no código por SQL concatenado; análise estática; testes com aspas e metacaracteres nos parâmetros.

**INPUT-02. Bancos não relacionais.** Validar o tipo de cada campo antes de usá-lo em filtro: onde se espera texto, rejeitar objetos e listas. Nunca repassar o corpo da requisição direto para o filtro da consulta.
- Porquê: operadores injetados no filtro permitem burlar login e ler dados de outros usuários.

**INPUT-03. Validação de esquema no servidor.** Toda requisição é validada contra um esquema: tipos, formatos, tamanhos mínimo e máximo, faixas numéricas, valores enumerados e campos permitidos. Requisições inválidas recebem 400 com mensagem genérica. Validar por lista de permitidos. Validar também regras de negócio (valores negativos, datas invertidas, quantidades absurdas). A validação do frontend serve à usabilidade e nunca substitui a do servidor.

**INPUT-04. Codificação de saída.** Todo dado de origem externa é codificado para o contexto em que é exibido (HTML, atributo, JavaScript, URL). Usar a renderização padrão do framework. É proibido usar inserção de HTML bruto (`v-html`, `innerHTML`, `dangerouslySetInnerHTML`, `Html.Raw` e equivalentes) com dados externos, salvo após um sanitizador com lista de tags permitidas.
- Porquê: XSS permite roubar sessões, agir em nome da vítima e exibir telas falsas de senha.
- Verificar: testes que gravam `<script>alert(1)</script>` e `<img src=x onerror=alert(1)>` em cada campo de texto livre e confirmam que são exibidos como texto.

**INPUT-05. Cobertura total.** As regras de entrada valem para todos os caminhos pelos quais um dado chega: endpoints principais, endpoints auxiliares, importações, integrações, filas e webhooks.

**INPUT-06. Comandos do sistema operacional.** Não invocar shell com dados externos. Preferir bibliotecas nativas. Se for inevitável executar um programa, passar os argumentos como lista separada, sem interpretação pelo shell, e validar os valores por lista de permitidos.

**INPUT-07. Templates.** Entrada externa nunca compõe o texto de um template avaliado no servidor: entra apenas como dado em um template fixo. Modelos editáveis por usuários usam motor sem lógica ou em modo restrito.

**INPUT-08. XML.** Desativar DTD e entidades externas em todo analisador de XML, incluindo os usados para SVG, documentos de escritório e SOAP.

**INPUT-09. Desserialização.** Não desserializar dados não confiáveis com serializadores nativos ou que permitam ao dado indicar o tipo a instanciar. Usar formatos de dados puros com esquema definido. Dados serializados que passam pelo cliente são assinados e a assinatura é validada antes da leitura.

**INPUT-10. Cabeçalhos, e-mails e logs.** Remover ou codificar quebras de linha e caracteres de controle em qualquer valor externo que vá para cabeçalho HTTP, cabeçalho de e-mail ou log. Recomendado: log estruturado. Telas que exibem logs seguem INPUT-04.
- Porquê: quebras de linha injetadas criam cabeçalhos, destinatários e registros de log falsos.

**INPUT-11. Expressões regulares.** Limitar o tamanho da entrada antes de aplicar uma expressão regular. Evitar repetições aninhadas e alternativas ambíguas. Definir timeout de avaliação quando a plataforma oferecer. Nunca usar como expressão um texto fornecido pelo usuário.

### 4.5 Navegador (WEB)

**WEB-01. Proteção contra CSRF.** Quando a autenticação usa cookie, toda requisição que altera estado exige token anti-CSRF, e o cookie de sessão usa `SameSite`. Requisições GET nunca alteram dados.
- Porquê: sem isso, um site de terceiros executa ações na aplicação usando a sessão da vítima.
- Verificar: teste que repete uma alteração sem o token anti-CSRF e é recusado.

**WEB-02. Cabeçalhos de segurança.** Aplicação web e API devem enviar, por configuração global:

```
Strict-Transport-Security: max-age=31536000; includeSubDomains
Content-Security-Policy: <política restritiva adequada à aplicação>
X-Content-Type-Options: nosniff
X-Frame-Options: DENY            (ou CSP frame-ancestors)
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
```

A CSP deve partir de `default-src 'self'` e liberar apenas as origens realmente usadas, evitando `unsafe-inline` e `unsafe-eval` para scripts.
- Porquê: sem eles o navegador fica exposto a interceptação, XSS, clickjacking e sniffing de conteúdo.
- Verificar: teste que inspeciona os cabeçalhos de resposta.

**WEB-03. CORS restrito.** Permitir apenas origens de uma lista fixa, comparadas por igualdade exata. Nunca refletir a origem recebida, nunca aceitar a origem nula e nunca usar curinga com credenciais.

**WEB-04. Redirecionamentos.** Redirecionar somente para caminhos relativos internos ou para destinos de uma lista de permitidos. Endereços de retorno em fluxos de autenticação são validados com igualdade exata.
- Porquê: redirecionamento aberto dá credibilidade a links de phishing e pode vazar tokens.

**WEB-05. Nada sensível no cliente.** O código do frontend não contém segredos, chaves privadas de API nem lógica de segurança da qual o servidor dependa. Dados sensíveis não trafegam na URL. Respostas com dados sensíveis usam `Cache-Control: no-store`. Source maps não são publicados em produção. Os dados locais são limpos no logout.

**WEB-06. Scripts de terceiros.** Carregar o mínimo possível. Usar verificação de integridade (SRI) ou hospedar localmente.

### 4.6 Arquivos e requisições de saída (FILE)

**FILE-01. Lista de permitidos.** Aceitar somente extensões e tipos MIME explicitamente declarados para aquela funcionalidade. Conferir a assinatura real do conteúdo (magic bytes), não apenas extensão e Content-Type informados pelo cliente.

**FILE-02. Tamanho máximo** definido e imposto no servidor, por arquivo e por requisição.

**FILE-03. Inspeção de conteúdo.** Arquivos passam por verificação antimalware antes de ficarem disponíveis. Se o projeto não tiver esse serviço, registrar a pendência na entrega.

**FILE-04. Armazenamento isolado.** Guardar fora da raiz web, em local sem permissão de execução, com nome gerado pelo servidor. O nome original é apenas metadado, tratado como entrada hostil.

**FILE-05. Download seguro.** Todo download confere autorização (AUTHZ-02) e é servido com `Content-Disposition: attachment` e `X-Content-Type-Options: nosniff`.

**FILE-06. Arquivos compactados.** Ao extrair, validar cada caminho interno para que não saia da pasta de destino, e limitar a quantidade de arquivos e o tamanho total expandido.

**FILE-07. Caminhos de arquivo.** Não montar caminhos com nomes fornecidos pelo usuário. Usar um identificador que o servidor traduz para o arquivo. Quando inevitável, resolver o caminho absoluto final e conferir que está dentro da pasta permitida.
- Porquê: sequências de subida de diretório permitem ler segredos e sobrescrever arquivos da aplicação.

**FILE-08. Requisições a URLs externas (SSRF).** Quando o servidor requisita um endereço informado pelo usuário: preferir lista de destinos permitidos; caso contrário, aceitar apenas HTTP e HTTPS, resolver o nome e bloquear endereços internos, de loopback, de link-local e o serviço de metadados da nuvem; revalidar após cada redirecionamento; aplicar timeout e limite de tamanho; não devolver a resposta bruta nem o erro detalhado.
- Porquê: o servidor vira intermediário para alcançar a rede interna e roubar credenciais de nuvem.
- Verificar: testes informando endereços de loopback, internos e um redirecionamento para endereço interno.

### 4.7 Limites, concorrência e regras de negócio (RATE)

**RATE-01. Rate limiting global.** Toda a API tem limite de requisições por usuário autenticado e por IP, respondendo 429 com `Retry-After` quando excedido. Atrás de proxy, o IP real é obtido de fonte confiável, não de cabeçalho forjável pelo cliente.

**RATE-02. Limites reforçados em endpoints sensíveis.** Login, recuperação de conta, ativação de conta, cadastro, validação de códigos e qualquer endpoint que envie e-mail, SMS ou notificação têm limites mais rígidos, por IP e por destinatário, com intervalo mínimo entre envios e teto diário.
- Porquê: sem limite, esses endpoints servem para inundar usuários de mensagens, gerar custo e prejudicar a reputação do domínio.

**RATE-03. Paginação obrigatória.** Todo endpoint que retorna coleção é paginado, com tamanho de página padrão e tamanho máximo impostos no servidor.

**RATE-04. Limites de consulta no backend.** Restrições como período máximo, quantidade máxima de registros e filtros obrigatórios são validadas no servidor, e a requisição que as excede é rejeitada.
- Porquê: se só a tela limita, uma chamada direta à API pede um volume que derruba o banco.
- Verificar: testes chamando a API com período acima do limite, tamanho de página gigante e sem paginação.

**RATE-05. Limites de recurso.** Definir tamanho máximo de corpo de requisição, profundidade máxima de estruturas aninhadas, timeout de consultas ao banco e de chamadas externas. Operações pesadas vão para fila, com limite de execuções simultâneas por usuário.

**RATE-06. Fluxos com custo.** Toda funcionalidade que gera custo por uso (e-mail, SMS, APIs pagas, IA, processamento pesado) tem cota por usuário e por tenant.

**RATE-07. Operações atômicas.** Toda operação do tipo "verificar e depois agir" sobre recurso limitado (saldo, estoque, cupom, cota, código de uso único) é executada de forma atômica: transação com isolamento adequado, bloqueio de linha, atualização condicional ou restrição de unicidade. Operações financeiras e criações aceitam chave de idempotência.
- Porquê: requisições simultâneas passam todas pela mesma verificação e usam o recurso várias vezes.
- Verificar: teste que dispara a mesma operação de uso único em paralelo e confirma um único efeito.

**RATE-08. Valores calculados no servidor.** Preços, totais, descontos, taxas, permissões e limites são calculados pelo servidor a partir de dados confiáveis. O que o cliente envia é apenas a intenção (qual item, qual quantidade), validada quanto a faixa e sinal.

**RATE-09. Estado dos fluxos.** Em fluxos de várias etapas, o servidor guarda o estado e valida em cada etapa que as anteriores foram concluídas. Documentos oficiais (cobranças, recibos, comprovantes) são gerados pelo servidor, nunca recebidos do cliente.

### 4.8 Erros e exposição de informações (INFO)

**INFO-01. Tratamento global de erros.** Um manipulador global captura exceções não tratadas e devolve resposta padronizada e genérica, com um identificador de correlação. Stack trace, comandos SQL, nomes de tabela ou coluna, caminhos de arquivo e mensagens de exceção nunca vão para o cliente. Quando uma verificação de segurança falha por erro (serviço de permissões indisponível, token que não pôde ser validado), o resultado é acesso negado, e operações interrompidas no meio são desfeitas por completo.
- Porquê: mensagens de erro detalhadas entregam ao atacante a estrutura interna do sistema, e um controle que libera o acesso quando dá erro pode ser derrubado de propósito.
- Verificar: teste que força a falha de uma verificação de segurança (dependência indisponível, erro ao validar o token) e confirma acesso negado e nenhuma alteração parcial gravada.

**INFO-02. Detalhes só em log interno.** O detalhe técnico do erro é gravado no log do servidor, associado ao identificador de correlação.

**INFO-03. Sem divulgação de tecnologia.** Remover ou neutralizar cabeçalhos como `Server`, `X-Powered-By` e equivalentes do framework, e páginas de erro padrão do servidor.

**INFO-04. Configuração de produção.** Modo debug, páginas de erro detalhadas, endpoints de diagnóstico, documentação interativa da API e consoles administrativos não ficam expostos em produção sem autenticação e restrição de rede. Listagem de diretórios desativada. Apenas os arquivos necessários são publicados: nada de pasta de controle de versão, backups, arquivos de ambiente ou despejos de banco.

### 4.9 Criptografia e segredos (CRYPTO)

**CRYPTO-01. HTTPS obrigatório.** Redirecionar HTTP para HTTPS, usar apenas versões atuais do TLS (1.2 ou superior) e HSTS.

**CRYPTO-02. Validação de certificados.** Toda chamada de saída valida o certificado do destino. É proibido desativar a validação, inclusive "temporariamente" ou em código de teste que possa chegar à produção.

**CRYPTO-03. Dados em repouso.** Dados sensíveis, backups e discos são criptografados. Não armazenar o que não é necessário.

**CRYPTO-04. Algoritmos padrão.** Usar algoritmos e bibliotecas atuais e consagrados. É proibido implementar criptografia própria, usar algoritmos obsoletos (MD5, SHA-1, DES, RC4, modo ECB), chave fixa no código ou vetor de inicialização repetido.

**CRYPTO-05. Aleatoriedade.** Tokens, códigos, identificadores de sessão e qualquer valor de segurança são gerados com gerador aleatório criptograficamente seguro.

**CRYPTO-06. Segredos fora do código.** Nenhuma senha, chave de API, string de conexão ou chave de assinatura no código, no repositório, no frontend ou em logs. Ler de variável de ambiente ou cofre de segredos. Segredos distintos por ambiente. A aplicação falha ao iniciar se um segredo obrigatório estiver ausente ou fraco. Fornecer arquivo de exemplo sem valores reais e manter os arquivos reais fora do controle de versão.
- Porquê: um segredo no repositório fica no histórico para sempre e é encontrado por varreduras automáticas.

**CRYPTO-07. Segredo exposto é segredo trocado.** Se encontrar um segredo no repositório ou no histórico, avise o usuário e trate a rotação como pendência obrigatória. Remover o arquivo não basta.

**CRYPTO-08. Sem credenciais padrão.** Nenhuma conta, senha ou chave de fábrica ou de exemplo permanece ativa. Scripts de carga inicial não criam administrador com senha fixa.

### 4.10 Dependências e inventário (DEP)

**DEP-01. Dependências verificadas.** Fixar versões com arquivo de lock, usar repositórios confiáveis e incluir verificação de vulnerabilidades conhecidas no pipeline. Não adicionar dependência com vulnerabilidade conhecida sem correção.

**DEP-02. Dependências necessárias e confiáveis.** Antes de adicionar um pacote, confira o nome exato (pacotes maliciosos imitam nomes populares), a manutenção e a necessidade real. Remover dependências sem uso.

**DEP-03. Runtime atualizado.** Framework, runtime e imagens de contêiner em versões com suporte de segurança.

**DEP-04. Inventário da API.** Toda rota exposta é conhecida e documentada. Versões antigas da API recebem as mesmas correções ou são desativadas. Não deixar endpoints de teste, de depuração ou obsoletos no código publicado.

### 4.11 Auditoria e monitoramento (LOG)

**LOG-01. Auditoria gerada no servidor.** O registro de auditoria é gravado pelo backend, na mesma operação que executa a ação. É proibido existir endpoint pelo qual o cliente informe "o que fez" para ser registrado como auditoria.
- Porquê: se o cliente gera a auditoria, ele pode omiti-la ou falsificá-la em nome de terceiros.

**LOG-02. Eventos obrigatórios.** Registrar: login com sucesso e com falha, logout, redefinição e troca de senha, criação, alteração, inativação e exclusão de usuários, alteração de perfis e permissões, acessos negados, e operações administrativas e financeiras. Cada registro traz data e hora, usuário, tenant, origem, ação e resultado.

**LOG-03. Integridade.** Usuários da aplicação não alteram nem excluem registros de auditoria. A leitura respeita AUTHZ-02.

**LOG-04. Sem dados sensíveis em log.** Nunca registrar senhas, tokens, segredos, dados de cartão ou dados pessoais além do necessário.

**LOG-05. Detecção.** Recomendado: expor métricas ou alertas para muitas falhas de login, falhas de login em muitas contas a partir da mesma origem, sequência de acessos negados e varredura de identificadores.

### 4.12 Integrações (INTEG)

**INTEG-01. Webhooks recebidos.** Validar a assinatura de toda chamada com o segredo compartilhado, usando comparação em tempo constante. Conferir data e hora para impedir reenvio. Processar de forma idempotente.
- Porquê: um endpoint de webhook sem verificação aceita, de qualquer pessoa, a "confirmação" de um pagamento.

**INTEG-02. Dados de terceiros são entrada externa.** Respostas de APIs de parceiros passam por INPUT-03 e INPUT-04 como qualquer outra entrada. Eventos críticos são confirmados consultando o serviço de origem.

**INTEG-03. Chamadas de saída.** HTTPS com validação de certificado, timeout, limite de tamanho de resposta e sem seguir redirecionamentos automaticamente para destinos não previstos.

**INTEG-04. Funcionalidades com modelos de IA.** A saída do modelo é entrada não confiável: validar e codificar antes de exibir ou de usar em consultas, comandos e chamadas. O modelo age com as permissões do usuário que fez o pedido, e a autorização de cada ação é verificada pelo servidor. Fornecer ao modelo apenas as ferramentas e os dados necessários. Ações sensíveis ou irreversíveis exigem confirmação humana. Nenhum segredo nas instruções do sistema. Aplicar RATE-06.
- Porquê: instruções escondidas em um conteúdo que o modelo lê podem fazê-lo vazar dados ou executar ações indevidas.

### 4.13 Infraestrutura (INFRA)

Estes itens normalmente ficam fora do repositório. Implemente o que couber em código ou infraestrutura como código, e liste o restante como pendência na entrega.

**INFRA-01. WAF.** Toda aplicação publicada na internet fica atrás de um WAF com regras atualizadas.

**INFRA-02. Sem contorno.** O servidor de origem aceita tráfego somente do WAF ou do proxy.

**INFRA-03. Banco de dados.** A conta usada pela aplicação tem apenas as permissões necessárias, sem privilégios de administração nem de alteração de esquema em tempo de execução. Migrações usam conta separada. O banco não é acessível pela internet e, recomendado, não tem saída para ela. Recursos do banco que executam comandos do sistema operacional ficam desativados.
- Porquê: privilégios excessivos multiplicam o dano de qualquer injeção.

**INFRA-04. Ambientes.** Homologação e produção usam segredos e dados distintos. Homologação não fica exposta à internet nem usa dados reais.

**INFRA-05. Exposição de rede e nuvem.** Bancos, caches, filas e painéis não ficam acessíveis pela internet. Armazenamentos em nuvem são privados por padrão. Subdomínios que apontam para serviços desativados são removidos.

**INFRA-06. Execução com privilégio mínimo.** A aplicação roda com usuário de sistema sem privilégios administrativos e com acesso restrito ao sistema de arquivos.

### 4.14 Design (DESIGN)

**DESIGN-01. Modelagem de ameaças.** Ao projetar uma funcionalidade nova, antes de codificar, responda por escrito de forma breve: quem pode chamar; sobre quais dados; o que acontece se o cliente mentir em cada campo; o que acontece se as chamadas vierem fora de ordem, repetidas, em paralelo ou não vierem; qual o limite de frequência, volume e custo.

**DESIGN-02. Ausência de tela não é controle.** Não oferecer uma função na interface não a protege se o endpoint existir.

**DESIGN-03. Casos de abuso.** Cada funcionalidade crítica tem testes que simulam o mau uso, e não apenas o uso correto.

**DESIGN-04. Reuso de componentes de segurança.** Usar os mecanismos de autenticação, autorização, validação e criptografia do framework ou de bibliotecas consagradas. Não reimplementar.

## 5. Testes de segurança obrigatórios

Ao criar ou alterar endpoints, entregue junto os testes automatizados correspondentes. O conjunto mínimo do projeto, considerando apenas o que se aplica a ele, é:

| # | Teste | Resultado esperado |
|---|---|---|
| T1 | Varredura de todas as rotas sem token | 401 em toda rota não declarada pública |
| T2 | Token inválido, expirado, adulterado, sem assinatura e com algoritmo trocado | 401 |
| T3 | Usuário do tenant A acessando, alterando e excluindo recursos do tenant B | 404 ou 403, sem alteração de dados |
| T4 | Perfil comum chamando funções administrativas | 403 |
| T5 | Envio de campos sensíveis extras (perfil, tenant, status) em criação e atualização | Campos ignorados ou 400 |
| T6 | Usuário tentando elevar o próprio perfil | Recusado |
| T7 | Token reutilizado após logout, troca de senha e inativação | 401 |
| T8 | Login, cadastro e redefinição de senha com conta existente e inexistente | Respostas idênticas |
| T9 | Excesso de tentativas de login e de pedidos de redefinição | 429 |
| T10 | Link de redefinição reutilizado, expirado e com cabeçalho Host alterado | Recusado; link sempre com o domínio configurado |
| T11 | Cadastro de senha fraca ou comum | Recusado |
| T12 | Metacaracteres de SQL e operadores em parâmetros de busca, filtro e login | Tratados como texto, sem erro 500 |
| T13 | Marcadores de script em campos de texto livre | Armazenados e exibidos como texto |
| T14 | Alteração de estado sem token anti-CSRF (autenticação por cookie) | Recusado |
| T15 | Requisição com Origin desconhecido | Sem cabeçalhos de CORS permissivos |
| T16 | Parâmetro de redirecionamento com domínio externo | Sem redirecionamento |
| T17 | Consulta acima dos limites de período, volume e tamanho de página | 400 ou resultado limitado |
| T18 | Upload de tipo proibido, conteúdo divergente da extensão e arquivo acima do limite | Rejeitado |
| T19 | Nome de arquivo com subida de diretório | Rejeitado |
| T20 | URL informada apontando para loopback, rede interna e metadados | Rejeitado |
| T21 | Operação de uso único disparada em paralelo | Um único efeito |
| T22 | Valores de negócio adulterados (preço, total, quantidade negativa) e etapas puladas | Recusado ou recalculado pelo servidor |
| T23 | Erro forçado (JSON inválido, tipo errado, valor muito grande) | Resposta genérica, sem detalhe interno |
| T24 | Cabeçalhos de segurança presentes e cabeçalhos de versão ausentes | Conforme WEB-02 e INFO-03 |
| T25 | Webhook sem assinatura, com assinatura inválida e repetido | Recusado |
| T26 | Ação crítica executada | Registro de auditoria criado pelo servidor |
| T27 | Falha forçada em verificação de segurança (serviço de permissões indisponível, erro ao validar o token) | Acesso negado, sem alteração parcial de dados |

Para T3 e T4, mantenha uma estrutura de dados de teste com ao menos dois tenants e dois perfis por tenant, e aplique os testes a cada novo tipo de recurso.

No pipeline, além dos testes: análise estática, verificação de dependências vulneráveis e detecção de segredos.

## 6. Procedimento para projetos existentes

Execute nesta ordem. Não altere código antes de concluir os passos 1 a 4 e apresentar o resultado, a menos que o usuário tenha pedido a correção direta.

**Passo 1. Inventário.** Liste todos os endpoints (rota, método, controlador). Liste também: pontos de acesso a banco; pontos de upload, download e manipulação de arquivos; pontos que fazem requisições de saída; pontos que enviam e-mail ou mensagens; pontos que executam processos externos; analisadores de XML e desserializadores; webhooks e integrações; pontos que exibem dados externos; e a configuração de autenticação, sessão, CORS, cabeçalhos, tratamento de erros, segredos e dependências.

**Passo 2. Matriz de controle de acesso.** Para cada endpoint, determine:

| Rota | Pública? | Exige token? | Verifica perfil? | Verifica posse do objeto? | Identidade vem do token? | Entrada validada? | Limite aplicado? |
|---|---|---|---|---|---|---|---|

Qualquer "não" ou "não sei" em endpoint não público é um achado.

**Passo 3. Varredura por classe de falha.** Procure em todo o código:

- SQL montado por concatenação ou interpolação (INPUT-01) e filtros NoSQL montados com o corpo da requisição (INPUT-02).
- Execução de shell ou de processos com dados externos (INPUT-06).
- Templates compostos com entrada externa (INPUT-07), analisadores de XML com entidades externas (INPUT-08) e desserialização nativa (INPUT-09).
- Entidades vinculadas diretamente ao corpo da requisição (AUTHZ-04).
- Consultas por identificador sem filtro de tenant ou dono (AUTHZ-02).
- Uso de e-mail, id de usuário ou id de tenant vindos da requisição para decidir identidade (AUTHZ-03).
- Entidades serializadas inteiras na resposta (AUTHZ-06).
- Inserção de HTML bruto no frontend (INPUT-04).
- Tokens em localStorage ou em URL, e cookies sem atributos de segurança (SESS-04).
- Ausência de proteção anti-CSRF com autenticação por cookie (WEB-01).
- CORS permissivo (WEB-03) e redirecionamentos com destino livre (WEB-04).
- Segredos, chaves e senhas no repositório, no histórico e no frontend (CRYPTO-06, CRYPTO-08).
- Hash de senha inadequado (AUTH-08) e algoritmos obsoletos (CRYPTO-04).
- Validação de certificado desativada (CRYPTO-02) e geradores aleatórios não seguros em valores de segurança (CRYPTO-05).
- Fluxo de recuperação de conta (AUTH-09, AUTH-10).
- Endpoints de coleção sem paginação ou sem limite máximo (RATE-03, RATE-04).
- Ausência de rate limiting (RATE-01, RATE-02).
- Operações "verificar e agir" sem atomicidade (RATE-07) e valores de negócio aceitos do cliente (RATE-08).
- Mensagens distintas em login e recuperação de conta (AUTH-03).
- Exceções devolvidas ao cliente (INFO-01) e recursos de desenvolvimento ativos (INFO-04).
- Cabeçalhos de segurança e de versão (WEB-02, INFO-03).
- Auditoria recebida do cliente (LOG-01) e dados sensíveis em log (LOG-04).
- Uploads, caminhos de arquivo e requisições de saída sem validação (FILE-01 a FILE-08).
- Webhooks sem verificação de assinatura (INTEG-01).
- Ausência de revogação de token (SESS-01).
- Dependências com vulnerabilidades conhecidas ou sem uso (DEP-01, DEP-02).

**Passo 4. Relatório de achados.** Apresente os achados neste formato, ordenados por severidade:

```
[SEVERIDADE] Título curto
Regra violada: <ID da regra>
Onde: <arquivo:linha> (e quantas outras ocorrências da mesma classe)
Risco: <o que um atacante consegue fazer, em uma ou duas frases>
Correção proposta: <o que será alterado>
```

Use esta referência de severidade, ajustando ao contexto do sistema:

| Severidade | Exemplos |
|---|---|
| Crítica | Injeção de SQL, de comando ou de template; desserialização insegura; endpoint sensível sem autenticação; validação de token falha; acesso a dados de outro tenant; segredo exposto |
| Alta | XSS; CSRF em ação sensível; SSRF; path traversal; upload irrestrito; recuperação de conta insegura; armazenamento inseguro de senhas; CORS permissivo com credenciais; ausência de rate limiting; enumeração de usuários; condição de corrida em operação financeira; dependência com falha explorável; ausência de MFA ou WAF em sistema exposto |
| Média | Elevação de privilégio dentro do tenant; brute force viável; validação de entrada ausente sem exploração direta; exposição de erros e versões; cabeçalhos ausentes; redirecionamento aberto; cookies sem atributos; dados sensíveis no cliente |
| Baixa | Envio de mensagens sem limite; ausência de revogação de token com expiração curta; auditoria incompleta |

Lembre que severidade isolada engana: sinalize quando um achado de severidade menor viabiliza outro mais grave.

**Passo 5. Correção.** Corrija nesta ordem de prioridade:

1. Autenticação em todos os endpoints, validação de tokens e segredos expostos (AUTH-01, AUTH-02, CRYPTO-06, CRYPTO-07).
2. Autorização por função e por objeto, e identidade a partir do token (AUTHZ-01 a AUTHZ-05).
3. Injeções que levam a acesso ao banco ou execução de código (INPUT-01, INPUT-02, INPUT-06 a INPUT-09), depois XSS e validação de entradas.
4. Rate limiting, limites de consulta, paginação e atomicidade (RATE).
5. Arquivos e requisições de saída (FILE).
6. Recuperação de conta, senhas e sessão (AUTH-07 a AUTH-10, SESS).
7. Dependências vulneráveis (DEP).
8. Proteções de navegador, respostas uniformes, erros genéricos e cabeçalhos (WEB, AUTH-03, INFO).
9. Auditoria no servidor e integrações (LOG, INTEG).

Prefira correções estruturais, que eliminam a classe inteira (política global, filtro de tenant na camada de dados, manipulador global de erros, middleware de cabeçalhos), a remendos ponto a ponto. Faça mudanças pequenas e revisáveis, uma classe de falha por vez. Para cada correção, adicione o teste da seção 5 que a comprova.

Mudanças que podem quebrar clientes existentes (tornar obrigatório um parâmetro, reduzir tamanho de página, alterar formato de erro, exigir MFA, migrar hash de senhas, trocar o transporte do token) devem ser sinalizadas ao usuário antes de aplicadas.

**Passo 6. Entrega.** Informe: o que foi corrigido, com as regras atendidas; os testes adicionados e o resultado da execução; o que ficou pendente e por quê; e o que depende de infraestrutura ou de decisão humana (WAF, MFA, antimalware, permissões da conta de banco, rotação de segredos expostos, configuração de nuvem).

## 7. Checklist de conclusão

Antes de declarar concluída qualquer tarefa que crie ou altere endpoint, tela ou fluxo, confirme cada item aplicável:

- [ ] O endpoint exige autenticação, ou está explicitamente declarado como público com justificativa.
- [ ] O perfil do usuário é verificado para a operação.
- [ ] Todo objeto acessado por identificador é conferido contra o tenant e o escopo do usuário.
- [ ] Usuário e tenant vêm do token, não da requisição.
- [ ] A entrada é validada por esquema, com tipos, tamanhos e campos permitidos.
- [ ] Nenhum campo sensível pode ser definido pelo cliente.
- [ ] Todo acesso a banco é parametrizado.
- [ ] Nenhum dado externo compõe comando de shell, template, caminho de arquivo, cabeçalho ou expressão regular.
- [ ] Dados externos exibidos são codificados; não há HTML bruto.
- [ ] A resposta contém apenas os campos necessários.
- [ ] Alterações de estado têm proteção contra CSRF, se a autenticação é por cookie.
- [ ] Coleções são paginadas e os limites de consulta são impostos no servidor.
- [ ] Há rate limiting, reforçado se o endpoint for sensível ou gerar custo.
- [ ] Operações sobre recursos limitados são atômicas.
- [ ] Valores de negócio são calculados no servidor e o estado do fluxo é validado.
- [ ] Erros retornam mensagem genérica; nada interno vaza.
- [ ] Verificações de segurança que falham por erro resultam em acesso negado.
- [ ] Respostas não revelam se uma conta existe.
- [ ] Uploads, downloads, caminhos de arquivo e requisições de saída seguem as regras FILE.
- [ ] Webhooks e dados de terceiros são verificados e validados.
- [ ] A ação gera auditoria no servidor, se for crítica, sem dados sensíveis no log.
- [ ] Nenhum segredo foi adicionado ao repositório ou ao frontend.
- [ ] Nenhuma dependência nova tem vulnerabilidade conhecida.
- [ ] Os testes de segurança correspondentes foram escritos e executados.
- [ ] Pendências de infraestrutura e exceções aceitas pelo usuário estão listadas na entrega.

## 8. Antipadrões que não devem aparecer no código

| Antipadrão | Regra |
|---|---|
| Endpoint sem autenticação "porque não há tela que o chame" | AUTH-01, DESIGN-02 |
| Autorização apenas escondendo botão ou rota no frontend | AUTHZ-01 |
| Buscar registro só pelo id recebido | AUTHZ-02 |
| Usar e-mail ou id da requisição como identidade | AUTHZ-03 |
| Vincular o corpo da requisição direto à entidade | AUTHZ-04 |
| Devolver a entidade inteira na resposta | AUTHZ-06 |
| SQL com concatenação de strings | INPUT-01 |
| Validar apenas no frontend | INPUT-03 |
| Renderizar HTML bruto vindo de usuário | INPUT-04 |
| Executar shell com valor recebido | INPUT-06 |
| Desserializar objeto vindo do cliente | INPUT-09 |
| Alterar dados em requisição GET | WEB-01 |
| CORS liberado para qualquer origem com credenciais | WEB-03 |
| Redirecionar para URL recebida em parâmetro | WEB-04 |
| Chave de API ou segredo no JavaScript | WEB-05, CRYPTO-06 |
| Aceitar qualquer arquivo e confiar na extensão | FILE-01 |
| Abrir arquivo pelo nome recebido | FILE-07 |
| Requisitar qualquer URL informada pelo usuário | FILE-08 |
| Limitar período ou quantidade apenas na tela | RATE-04 |
| Listagem sem paginação | RATE-03 |
| Verificar saldo e debitar em passos separados, sem transação | RATE-07 |
| Aceitar preço ou total enviado pelo cliente | RATE-08 |
| "Usuário não encontrado" e "Senha incorreta" como mensagens distintas | AUTH-03 |
| Senha com MD5, SHA simples ou reversível | AUTH-08 |
| Link de redefinição montado com o Host da requisição | AUTH-09 |
| Devolver a mensagem da exceção ao cliente | INFO-01 |
| Liberar o acesso quando a verificação de segurança dá erro | INFO-01 |
| Token em localStorage ou na URL | SESS-04 |
| Logout que apenas apaga o token no navegador | SESS-01, SESS-02 |
| Segredo, senha ou chave fixos no código | CRYPTO-06 |
| Desativar a validação de certificado | CRYPTO-02 |
| Gerar token de segurança com gerador aleatório comum | CRYPTO-05 |
| Usuário administrador criado com senha padrão | CRYPTO-08 |
| Endpoint que recebe do cliente o texto do log de auditoria | LOG-01 |
| Senha ou token gravado em log | LOG-04 |
| Webhook que confia no corpo sem validar assinatura | INTEG-01 |
| Aplicação conectando ao banco com conta administradora | INFRA-03 |

## 9. Rastreabilidade: vulnerabilidade, classificação e regras

Classificação pelo OWASP Top 10 Web 2025 (A01 a A10) e pelo OWASP API Security Top 10 2023 (API1 a API10).

| Vulnerabilidade | CWE | OWASP Web / API | Severidade típica | Regras |
|---|---|---|---|---|
| Ausência de autenticação em funções críticas | 306 | A07 / API2 | Crítica | AUTH-01, AUTH-02 |
| Enumeração de usuários | 204 | A07 / API2 | Alta | AUTH-03, AUTH-04, AUTHZ-06 |
| Brute force e credential stuffing | 307 | A07 / API2 | Média | AUTH-05, AUTH-06, AUTH-07, LOG-02 |
| Password spraying | 307 | A07 / API2 | Média | AUTH-05, AUTH-06, AUTH-07, LOG-05 |
| Ausência de MFA | 308 | A07 / API2 | Alta | AUTH-06 |
| Senhas fracas e armazenamento inseguro | 521, 916 | A04, A07 | Alta | AUTH-07, AUTH-08 |
| Recuperação de conta insegura | 640 | A07 / API2 | Alta | AUTH-09, AUTH-10 |
| Falhas na validação de tokens | 347 | A07 / API2 | Crítica | AUTH-02, CRYPTO-06 |
| Ausência de revogação de tokens | 613 | A07 / API2 | Baixa | SESS-01, SESS-02, SESS-03 |
| Sessão e cookies inseguros | 384, 614, 1004 | A07 | Média | SESS-04, SESS-05 |
| Autorização por objeto ausente (BOLA / IDOR) | 639 | A01 / API1 | Crítica | AUTHZ-02, AUTHZ-07, FILE-05 |
| Autorização por função ausente | 862, 863 | A01 / API5 | Crítica | AUTHZ-01 |
| Elevação de privilégios e mass assignment | 269, 915 | A01 / API3 | Alta | AUTHZ-04, AUTHZ-05 |
| Identidade definida pelo cliente | 807 | A06 / API1 | Alta | AUTHZ-03 |
| Exposição excessiva de dados na resposta | 213 | A01 / API3 | Média | AUTHZ-06 |
| SQL Injection | 89 | A05 | Crítica | INPUT-01, INPUT-03, INFO-01, INFRA-03 |
| NoSQL Injection | 943 | A05 | Alta | INPUT-02 |
| Injeção de comandos | 78 | A05 | Crítica | INPUT-06, INFRA-06 |
| Injeção em templates (SSTI) | 1336 | A05 | Crítica | INPUT-07 |
| XML External Entity (XXE) | 611 | A02 | Alta | INPUT-08 |
| Desserialização insegura | 502 | A08 | Crítica | INPUT-09 |
| Injeção de cabeçalhos (CRLF) e de logs | 93, 117 | A05, A09 | Média | INPUT-10 |
| Falta de validação de entradas | 20 | A05 / API8 | Média | INPUT-03, INPUT-05 |
| Cross-Site Scripting (XSS) | 79 | A05 | Alta | INPUT-04, WEB-02, SESS-04 |
| Cross-Site Request Forgery (CSRF) | 352 | A01 | Alta | WEB-01 |
| Clickjacking | 1021 | A02 | Média | WEB-02 |
| Redirecionamento aberto | 601 | A01 | Média | WEB-04 |
| CORS mal configurado | 942 | A02 / API8 | Alta | WEB-03 |
| Cabeçalhos de segurança ausentes | 693 | A02 / API8 | Média | WEB-02 |
| Dados sensíveis no navegador | 922 | A06 | Média | WEB-05, SESS-04 |
| Upload irrestrito de arquivos | 434 | A06 / API8 | Alta | FILE-01 a FILE-06 |
| Path traversal e inclusão de arquivos | 22 | A01 | Alta | FILE-07 |
| Server-Side Request Forgery (SSRF) | 918 | A01 / API7 | Alta | FILE-08 |
| Negação de serviço (DoS) | 400 | A06 / API4 | Alta | RATE-01, RATE-03, RATE-04, RATE-05 |
| Rate limiting ausente | 770, 799 | A06 / API4 | Alta | RATE-01, RATE-02 |
| Envio descontrolado de mensagens | 799 | A06 / API4 | Baixa | RATE-02, RATE-06 |
| Expressões regulares vulneráveis (ReDoS) | 1333 | A06 | Média | INPUT-11 |
| Condições de corrida | 362 | A06 | Alta | RATE-07 |
| Abuso de regras de negócio | 840 | A06 / API6 | Alta | RATE-08, RATE-09, DESIGN-03 |
| Ausência de WAF | 693 | A02 / API8 | Alta | INFRA-01, INFRA-02 |
| Exposição de informações técnicas | 209 | A02, A10 / API8 | Média | INFO-01 a INFO-04 |
| Falhas criptográficas | 319, 327 | A04 | Alta | CRYPTO-01 a CRYPTO-05 |
| Segredos expostos e credenciais padrão | 798 | A02, A07 | Crítica | CRYPTO-06, CRYPTO-07, CRYPTO-08 |
| Componentes vulneráveis e cadeia de suprimentos | 1395 | A03, A08 | Alta | DEP-01, DEP-02, DEP-03, WEB-06 |
| Configuração insegura e recursos esquecidos | 489, 538 | A02 / API9 | Alta | INFO-04, DEP-04, INFRA-04, INFRA-05 |
| Privilégios excessivos no banco de dados | 250 | A02 | Média | INFRA-03 |
| Design inseguro | 657 | A06 | Média | DESIGN-01 a DESIGN-04 |
| Auditoria manipulável e monitoramento insuficiente | 778 | A09 | Média | LOG-01 a LOG-05 |
| Consumo inseguro de APIs de terceiros e webhooks | 345 | API10 | Média | INTEG-01, INTEG-02, INTEG-03 |
| Injeção de prompt em funcionalidades de IA | - | OWASP LLM | Alta | INTEG-04 |
