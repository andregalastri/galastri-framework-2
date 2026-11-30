```php
/**
 * -----------------------------------------------------------------------------
 * 📖
 * ╔═══════════════════════════════════════════════════════════════════════════╗
 * ║             TUTORIAL: CLASSES MysqlDatabase E SqliteDatabase              ║
 * ╚═══════════════════════════════════════════════════════════════════════════╝
 *
 * Neste tutorial, vamos acompanhar casos de uso práticos das classes
 * `MysqlDatabase` e `SqliteDatabase` dentro de uma aplicação do Galastri
 * Framework.
 *
 * As duas classes compartilham a trait `CoreDatabase`, então toda a rotina de
 * consultas, parâmetros, transações, tratamento de erros e leitura de
 * resultados funciona do mesmo jeito em ambas. O que muda entre elas são os
 * dados necessários para abrir a conexão.
 *
 * Vamos montar um cenário contínuo de uma loja simples, partindo de uma
 * consulta básica até consultas parametrizadas, tratamento personalizado de
 * erros, fila de consultas nomeadas, transações e uso do SQLite.
 */



/**
 * 🟢 CENÁRIO E CONFIGURAÇÃO INICIAL
 * ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 * Antes de escrever os controllers, vamos definir em `/app/config/routes.php`
 * as rotas que vão conduzir os exemplos. Vamos também cadastrar em
 * `/app/config/database.php` as conexões que a aplicação vai utilizar.
 *
 * 🖥️ EXEMPLO DE CONFIGURAÇÃO EM /app/config/routes.php
 * ┌───────────────────────────────────────────────────────────────────────────┐
 * │ <?php                                                                     │
 * │                                                                           │
 * │ return [                                                                  │
 * │     '/' => [                                                              │
 * │         'output' => 'view',                                               │
 * │                                                                           │
 * │         '/clientes' => [                                                  │
 * │             '@main' => [                                                  │
 * │                 'onHttpMethod' => [                                       │
 * │                     'POST' => [                                           │
 * │                         'method' => 'cadastrar',                          │
 * │                     ],                                                    │
 * │                 ],                                                        │
 * │             ],                                                            │
 * │                                                                           │
 * │             '@detalhes' => [                                              │
 * │                 'parameters' => '/id',                                    │
 * │             ],                                                            │
 * │                                                                           │
 * │             '@resumo' => [                                                │
 * │                 'parameters' => '/id',                                    │
 * │             ],                                                            │
 * │         ],                                                                │
 * │                                                                           │
 * │         '/pedidos' => [                                                   │
 * │             '@main' => [                                                  │
 * │                 'onHttpMethod' => [                                       │
 * │                     'POST' => [                                           │
 * │                         'method' => 'criar',                              │
 * │                     ],                                                    │
 * │                 ],                                                        │
 * │             ],                                                            │
 * │         ],                                                                │
 * │                                                                           │
 * │         '/auditoria' => [                                                 │
 * │             '@main' => [],                                                │
 * │         ],                                                                │
 * │     ],                                                                    │
 * │ ];                                                                        │
 * └───────────────────────────────────────────────────────────────────────────┘
 *
 * Com essas rotas definidas:
 *
 * - Em `/clientes`, uma requisição `GET` executa `main()` para listar os
 *   clientes cadastrados, e uma requisição `POST` executa `cadastrar()`. Os
 *   endpoints `@detalhes` e `@resumo` recebem o identificador do cliente na
 *   URL pelo parâmetro `id`.
 *
 * - Em `/pedidos`, uma requisição `POST` executa `criar()`, onde vamos
 *   registrar um pedido e atualizar o estoque dentro de uma transação.
 *
 * - Em `/auditoria`, vamos acessar uma base local em SQLite para registrar e
 *   listar eventos da aplicação.
 *
 * Agora cadastramos as duas conexões em `/app/config/database.php`: uma para o
 * banco principal em MySQL e outra para o banco de auditoria em SQLite.
 *
 * 🖥️ EXEMPLO DE CONFIGURAÇÃO EM /app/config/database.php
 * ┌───────────────────────────────────────────────────────────────────────────┐
 * │ <?php                                                                     │
 * │                                                                           │
 * │ return [                                                                  │
 * │     'principal' => [                                                      │
 * │         'host'     => 'localhost',                                        │
 * │         'port'     => '3306',                                             │
 * │         'database' => 'loja_modelo',                                      │
 * │         'username' => 'root',                                             │
 * │         'password' => '123456',                                           │
 * │         'options'  => [                                                   │
 * │             \PDO::ATTR_TIMEOUT => 5,                                      │
 * │         ],                                                                │
 * │     ],                                                                    │
 * │                                                                           │
 * │     'auditoria' => [                                                      │
 * │         'location' => PROJECT_DIR.'/database/auditoria.sqlite',           │
 * │         'options'  => [],                                                 │
 * │     ],                                                                    │
 * │ ];                                                                        │
 * └───────────────────────────────────────────────────────────────────────────┘
 *
 * Cadastrar as conexões nesse arquivo evita repetir endereço, usuário, senha e
 * caminhos de arquivo em cada controller. Nos casos a seguir, vamos passar
 * apenas `'principal'` ou `'auditoria'` ao construtor da classe escolhida e,
 * mais adiante, veremos também como preencher esses dados manualmente pelos
 * setters quando não quisermos usar o arquivo de configuração.
 */



/**
 * 🟢 CASO 1: PRIMEIRA CONSULTA SIMPLES (SELECT)
 * ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 * Vamos começar pelo caso mais direto: listar os clientes cadastrados ao
 * acessar `/clientes` via `GET`, usando o controller
 * `/app/controllers/Clientes.php`.
 *
 * Neste primeiro passo, usamos a configuração `'principal'` que cadastramos em
 * `/app/config/database.php`, conectamos ao MySQL, executamos um `SELECT`,
 * lemos os registros retornados e encerramos a conexão.
 *
 * 🖥️ EXEMPLO DE CONTROLLER EM /app/controllers/Clientes.php
 * ┌───────────────────────────────────────────────────────────────────────────┐
 * │ <?php                                                                     │
 * │                                                                           │
 * │ namespace app\controllers;                                                │
 * │                                                                           │
 * │ use galastri\modules\Controller;                                          │
 * │ use galastri\modules\database\MysqlDatabase;                              │
 * │                                                                           │
 * │ final class Clientes extends Controller                                   │
 * │ {                                                                         │
 * │     protected function main(): array                                      │
 * │     {                                                                     │
 * │         $db = new MysqlDatabase('principal');                             │
 * │                                                                           │
 * │         $db->connect()                                                    │
 * │            ->query('SELECT id, nome, email FROM clientes ORDER BY nome')  │
 * │            ->submit();                                                    │
 * │                                                                           │
 * │         $clientes = [];                                                   │
 * │                                                                           │
 * │         if ($db->hasResult()) {                                           │
 * │             $resultado = $db->getResult();                                │
 * │             $clientes = $resultado['data'];                               │
 * │         }                                                                 │
 * │                                                                           │
 * │         $db->disconnect();                                                │
 * │                                                                           │
 * │         return ['clientes' => $clientes];                                 │
 * │     }                                                                     │
 * │ }                                                                         │
 * └───────────────────────────────────────────────────────────────────────────┘
 *
 * O que acontece aqui na prática:
 *
 * 1. Ao instanciar `new MysqlDatabase('principal')`, carregamos os dados da
 *    chave `'principal'` de `/app/config/database.php`. Como o construtor
 *    apenas prepara esses valores, precisamos chamar `connect()` para abrir de
 *    fato a conexão com o MySQL.
 *
 * 2. Como os métodos retornam a própria instância, podemos encadear
 *    `connect()`, `query()` e `submit()` na mesma chamada. Note que `query()`
 *    não executa o SQL na hora: ele apenas coloca a consulta na fila, e quem
 *    envia tudo ao banco é `submit()`.
 *
 * 3. Depois de `submit()`, usamos `hasResult()` para conferir se o `SELECT`
 *    encontrou ao menos um registro. Se a tabela estiver vazia, retornamos
 *    `$clientes` como `[]`.
 *
 * 4. Quando há resultado, `getResult()` sem argumentos devolve o array da
 *    última consulta executada com cinco chaves padronizadas:
 *
 *    - `label`: rótulo da consulta, ou `null` quando não foi nomeada como neste
 *      caso.
 *
 *    - `data`: lista de registros retornados em arrays associativos.
 *
 *    - `found`: `true` se encontrou registros ou afetou linhas, ou `false` caso
 *      contrário.
 *
 *    - `affectedRows`: quantidade de linhas afetadas pela operação.
 *
 *    - `lastId`: último ID gerado por `INSERT`, ou `-1` quando não se aplica.
 *
 * 5. Por fim, chamamos `disconnect()` para fechar a conexão `PDO` e limpar os
 *    dados temporários da instância.
 *
 * 💡 OBSERVAÇÃO
 * ┌───────────────────────────────────────────────────────────────────────────┐
 * │ Sempre leia os resultados com `hasResult()`, `getResult()` e              │
 * │ `getLastId()` antes de chamar `disconnect()`. Além de limpar os           │
 * │ resultados guardados, esses métodos exigem uma conexão ativa e lançam     │
 * │ exceção se forem chamados com o banco desconectado.                       │
 * └───────────────────────────────────────────────────────────────────────────┘
 */



/**
 * 🟢 CASO 2: CONSULTAS COM PARÂMETROS (bind E clearBind)
 * ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 * Agora vamos implementar o endpoint `@detalhes` em
 * `/app/controllers/Clientes.php`, acessado por URLs como
 * `/clientes/detalhes/42`.
 *
 * Em vez de concatenar o valor de `$id` diretamente no texto SQL, usamos
 * marcadores nomeados como `:id` e passamos os valores separados pelo método
 * `bind()`. Assim o `PDO` envia a estrutura da consulta separada dos dados,
 * protegendo a aplicação contra SQL injection e respeitando o tipo de cada
 * valor.
 *
 * Também vamos fazer uma segunda consulta na mesma conexão com marcadores
 * diferentes, mostrando por que precisamos chamar `clearBind()` entre elas.
 *
 * 🖥️ MÉTODO ADICIONADO EM /app/controllers/Clientes.php
 * ┌───────────────────────────────────────────────────────────────────────────┐
 * │     protected function detalhes(): array                                  │
 * │     {                                                                     │
 * │         $id = (int) $this->getParameter('id');                            │
 * │                                                                           │
 * │         $db = new MysqlDatabase('principal');                             │
 * │                                                                           │
 * │         $db->connect()                                                    │
 * │            ->bind(':id', $id)                                             │
 * │            ->query('SELECT id, nome, email FROM clientes WHERE id = :id') │
 * │            ->submit();                                                    │
 * │                                                                           │
 * │         if (!$db->hasResult()) {                                          │
 * │             $db->disconnect();                                            │
 * │             return ['erro' => 'Cliente não encontrado.'];                 │
 * │         }                                                                 │
 * │                                                                           │
 * │         $cliente = $db->getResult()['data'][0];                           │
 * │                                                                           │
 * │         $db->clearBind()                                                  │
 * │            ->bind(':clienteId', $id)                                      │
 * │            ->bind(':ativo', true)                                         │
 * │            ->query(                                                       │
 * │                'SELECT rua, numero, cidade FROM enderecos                 │
 * │                 WHERE cliente_id = :clienteId AND ativo = :ativo'         │
 * │            )                                                              │
 * │            ->submit();                                                    │
 * │                                                                           │
 * │         $enderecos = [];                                                  │
 * │                                                                           │
 * │         if ($db->hasResult()) {                                           │
 * │             $enderecos = $db->getResult()['data'];                        │
 * │         }                                                                 │
 * │                                                                           │
 * │         $db->disconnect();                                                │
 * │                                                                           │
 * │         return [                                                          │
 * │             'cliente' => $cliente,                                        │
 * │             'enderecos' => $enderecos,                                    │
 * │         ];                                                                │
 * │     }                                                                     │
 * └───────────────────────────────────────────────────────────────────────────┘
 *
 * O que acontece aqui na prática:
 *
 * 1. Lemos o parâmetro da URL com `$this->getParameter('id')` e, na primeira
 *    consulta, passamos um único parâmetro com `bind(':id', $id)`.
 *
 * 2. Quando `hasResult()` retorna `false`, desconectamos e devolvemos a
 *    mensagem de erro antes de seguir para a segunda consulta. Quando encontra
 *    o cliente, pegamos o primeiro item de `getResult()['data']`.
 *
 * 3. Antes da segunda consulta, chamamos `clearBind()`. O motivo disso é que
 *    `submit()` não apaga os parâmetros registrados, justamente para permitir
 *    reaproveitá-los quando várias consultas usam os mesmos marcadores. Como a
 *    nova consulta usa `:clienteId` e `:ativo` e não possui mais `:id`, limpar
 *    a lista evita que o `PDO` tente vincular um marcador inexistente.
 *
 * 4. Na segunda consulta, passamos os dois parâmetros em binds separados, mas
 *    também poderíamos passar os parâmetros de uma vez em um array associativo
 *    como `bind([':clienteId' => $id, ':ativo' => true])`.
 * 
 * 5. A classe identifica automaticamente o tipo de cada valor, como `int`,
 *    `string`, etc., ao vinculá-lo no `PDO`.
 *
 * ⚠️ IMPORTANTE
 * ┌───────────────────────────────────────────────────────────────────────────┐
 * │ Os marcadores nomeados precisam sempre começar com dois pontos `:`, como  │
 * │ `':id'` ou `':ativo'`. Se preferir marcadores posicionais `?`, use        │
 * │ índices numéricos começando em `1` no `bind()`.                           │
 * └───────────────────────────────────────────────────────────────────────────┘
 */



/**
 * 🟢 CASO 3: INSERÇÃO, getLastId E TRATAMENTO DE ERROS (onError)
 * ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 * Agora vamos implementar o método `cadastrar()` em
 * `/app/controllers/Clientes.php`, acionado quando a aplicação recebe um `POST`
 * em `/clientes`.
 * 
 * 💡 OBSERVAÇÃO
 * ┌────────────────────────────────────────────┐
 * │ Usaremos o módulo `HttpData` neste exemplo │
 * └────────────────────────────────────────────┘
 *
 * Além de gravar o novo cliente e recuperar o ID gerado com `getLastId()`,
 * vamos usar `onError()` logo após `query()` para informar erros usando
 * mensagens e códigos próprios.
 *
 * 🖥️ MÉTODO ADICIONADO EM /app/controllers/Clientes.php
 * ┌───────────────────────────────────────────────────────────────────────────┐
 * │     protected function cadastrar(): array                                 │
 * │     {                                                                     │
 * │         $nome = (string) HttpData::getValue('nome');                      │
 * │         $email = (string) HttpData::getValue('email');                    │
 * │         $cpf = (string) HttpData::getValue('cpf');                        │
 * │                                                                           │
 * │         $db = new MysqlDatabase('principal');                             │
 * │                                                                           │
 * │         $db->connect()                                                    │
 * │            ->bind([                                                       │
 * │                ':nome' => $nome,                                          │
 * │                ':email' => $email,                                        │
 * │                ':cpf' => $cpf,                                            │
 * │            ])                                                             │
 * │            ->query(                                                       │
 * │                'INSERT INTO clientes (nome, email, cpf)                   │
 * │                 VALUES (:nome, :email, :cpf)'                             │
 * │            )                                                              │
 * │            ->onError(                                                     │
 * │                'Já existe um cliente cadastrado com este e-mail.',        │
 * │                'EMAIL_DUPLICADO',                                         │
 * │                'clientes_email_unique',                                   │
 * │                ['campo' => 'email']                                       │
 * │            )                                                              │
 * │            ->onError(                                                     │
 * │                ['O {{}} informado já está em uso.', 'CPF'],               │
 * │                'CPF_DUPLICADO',                                           │
 * │                'clientes_cpf_unique',                                     │
 * │                ['campo' => 'cpf']                                         │
 * │            )                                                              │
 * │            ->onError(                                                     │
 * │                'Não foi possível concluir o cadastro do cliente.',        │
 * │                'ERRO_CADASTRO_CLIENTE'                                    │
 * │            )                                                              │
 * │            ->submit();                                                    │
 * │                                                                           │
 * │         $novoId = $db->getLastId();                                       │
 * │                                                                           │
 * │         $db->disconnect();                                                │
 * │                                                                           │
 * │         return [                                                          │
 * │             'id' => $novoId,                                              │
 * │             'mensagem' => 'Cliente cadastrado com sucesso.',              │
 * │         ];                                                                │
 * │     }                                                                     │
 * └───────────────────────────────────────────────────────────────────────────┘
 *
 * O que acontece aqui na prática:
 *
 * 1. Registramos os `onError()` sempre depois de `query()`, porque cada
 *    tratamento fica ligado à última consulta adicionada na fila. Se chamarmos
 *    `onError()` sem nenhuma consulta antes, o framework lança uma exceção
 *    imediatamente.
 *
 * 2. O segundo parâmetro de `onError()` é o código de erro da própria
 *    aplicação, como `'EMAIL_DUPLICADO'`, que será repassado à `Exception`
 *    lançada. Já o terceiro parâmetro, `$matchesWith`, é o critério opcional
 *    usado para corresponder ao erro do `PDO`, seja pelo SQLSTATE, pelo código
 *    numérico do driver como `1062` ou por um trecho da descrição e da
 *    constraint violada, como `'clientes_email_unique'`.
 *
 * 3. No segundo `onError()`, passamos um array no primeiro parâmetro com o
 *    placeholder `{{}}` e o valor `'CPF'` que vai preenchê-lo. Também podemos
 *    enviar dados extras no quarto parâmetro, como `['campo' => 'email']`, para
 *    que eles acompanhem a exceção lançada.
 *
 * 4. No terceiro `onError()`, omitimos `$matchesWith`, deixando-o como `null`.
 *    Isso o transforma em um fallback genérico para qualquer outra falha do
 *    `PDO` nessa consulta. Tratamentos específicos sempre têm prioridade sobre
 *    o genérico.
 *
 * 5. Quando um tratamento é escolhido, seja específico ou genérico, o framework
 *    libera a exibição da mensagem no `ErrorHandler` mesmo com `displayErrors`
 *    definido como `false` nas rotas. Se nenhum tratamento específico bater e
 *    também não houver fallback genérico, a exceção leva os dados originais do
 *    `PDO`, que permanecem ocultos neste caso.
 *
 * 6. Se o `INSERT` for concluído sem falhas, `getLastId()` devolve o ID gerado
 *    automaticamente pelo banco como inteiro, ou `-1` quando o comando não gera
 *    ID. Ao final do `submit()`, tanto a fila de consultas quanto os
 *    tratamentos de `onError()` são limpos automaticamente.
 *
 * ⚠️ IMPORTANTE
 * ┌───────────────────────────────────────────────────────────────────────┐
 * │ Cada `onError()` vale apenas para a consulta `query()` registrada     │
 * │ anteriormente. Em uma fila com várias consultas antes do mesmo        │
 * │ `submit()`, podemos encadear tratamentos independentes logo após cada │
 * │ `query()`.                                                            │
 * └───────────────────────────────────────────────────────────────────────┘
 */



/**
 * 🟢 CASO 4: MÚLTIPLAS CONSULTAS NOMEADAS NA MESMA FILA
 * ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 * Agora vamos implementar o endpoint `@resumo` em
 * `/app/controllers/Clientes.php`, acessado por URLs como
 * `/clientes/resumo/42`.
 *
 * Quando precisamos executar mais de uma consulta que usa os mesmos parâmetros,
 * podemos enfileirar todas com `query()`, dar um rótulo para cada uma no
 * segundo parâmetro e disparar tudo de uma vez com um único `submit()`. Depois,
 * lemos cada resultado separadamente pelo rótulo escolhido.
 *
 * 🖥️ MÉTODO ADICIONADO EM /app/controllers/Clientes.php
 * ┌───────────────────────────────────────────────────────────────────────────┐
 * │     protected function resumo(): array                                    │
 * │     {                                                                     │
 * │         $id = (int) $this->getParameter('id');                            │
 * │                                                                           │
 * │         $db = new MysqlDatabase('principal');                             │
 * │                                                                           │
 * │         $db->connect()                                                    │
 * │            ->bind(':id', $id)                                             │
 * │            ->query(                                                       │
 * │                'SELECT id, nome, email FROM clientes WHERE id = :id',     │
 * │                'cliente'                                                  │
 * │            )                                                              │
 * │            ->query(                                                       │
 * │                'SELECT id, total, criado_em FROM pedidos                  │
 * │                 WHERE cliente_id = :id ORDER BY criado_em DESC',          │
 * │                'pedidos'                                                  │
 * │            )                                                              │
 * │            ->submit();                                                    │
 * │                                                                           │
 * │         if (!$db->hasResult('cliente')) {                                 │
 * │             $db->disconnect();                                            │
 * │             return ['erro' => 'Cliente não encontrado.'];                 │
 * │         }                                                                 │
 * │                                                                           │
 * │         $cliente = $db->getResult('cliente')['data'][0];                  │
 * │         $pedidos = [];                                                    │
 * │                                                                           │
 * │         if ($db->hasResult('pedidos')) {                                  │
 * │             $pedidos = $db->getResult('pedidos')['data'];                 │
 * │         }                                                                 │
 * │                                                                           │
 * │         $db->disconnect();                                                │
 * │                                                                           │
 * │         return [                                                          │
 * │             'cliente' => $cliente,                                        │
 * │             'pedidos' => $pedidos,                                        │
 * │         ];                                                                │
 * │     }                                                                     │
 * └───────────────────────────────────────────────────────────────────────────┘
 *
 * O que acontece aqui na prática:
 *
 * 1. Registramos `bind(':id', $id)` uma única vez e enfileiramos duas consultas
 *    seguidas: a primeira com o rótulo `'cliente'` e a segunda com o rótulo
 *    `'pedidos'`. Como ambas usam o mesmo marcador `:id`, o parâmetro é
 *    reaproveitado automaticamente nas duas execuções.
 *
 * 2. Quando chamamos `submit()`, a classe executa as consultas na ordem em que
 *    foram enfileiradas. Se não tivéssemos informado rótulos, o resultado da
 *    segunda consulta sobrescreveria `$lastResult` e perderíamos o acesso ao
 *    resultado da primeira.
 *
 * 3. Com os rótulos definidos, cada resultado fica guardado separadamente e
 *    pode ser consultado com `hasResult('cliente')`, `getResult('cliente')`,
 *    `hasResult('pedidos')` e `getResult('pedidos')`.
 *
 * 💡 OBSERVAÇÃO
 * ┌───────────────────────────────────────────────────────────────────────────┐
 * │ Se passarmos um rótulo que não existe para `hasResult()`, o método        │
 * │ retorna `false` sem erro. Já `getResult()` lança uma exceção quando o     │
 * │ rótulo informado não foi executado, evitando erros silenciosos por        │
 * │ digitação incorreta ou esquecimento de `submit()`.                        │
 * └───────────────────────────────────────────────────────────────────────────┘
 */