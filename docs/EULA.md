<!-- ====================== BEGIN NAV INDEX ====================== -->
<!-- NAV INDEX — auto-generated symbol map (refresh via the navindex skill: https://github.com/Codyte/navindex) -->
<!--   L25     389B  Contrato de licença de uso: Tia-Portal-CLI -->
<!--   L33     310B  1. Objeto -->
<!--   L39     264B  2. Propriedade -->
<!--   L45     1.2K  2.1 Conteúdo também publicado sob licença livre -->
<!--   L64     409B  3. Restrições -->
<!--   L75     237B  4. Terceiros -->
<!--   L81     1.1K  5. Responsabilidade técnica -->
<!--   L100    357B  6. Garantia e limitação de responsabilidade -->
<!--   L106     13B  7. Dados -->
<!--   L108    837B  7.1 Licença definitiva: ativação única e funcionamento offline -->
<!--   L112    932B  7.2 Ativação: uma única requisição -->
<!--   L124    1.6K  7.3 Dados do cadastro de avaliação -->
<!--   L149    938B  7.4 Dados da compra -->
<!--   L161    441B  7.5 Operadores e tratamento fora do Brasil -->
<!--   L168    364B  7.6 O que nunca sai da máquina do Licenciado -->
<!--   L174    430B  7.7 Direitos do titular -->
<!--   L181    698B  7.8 Relatório de atrito (opcional) -->
<!--   L191    690B  8. Suporte e atualizações -->
<!--   L195    160B  9. Rescisão -->
<!--   L200    108B  10. Foro -->
<!-- ======================= END NAV INDEX ======================= -->

# Contrato de licença de uso: Tia-Portal-CLI

**Versão 2026-12.4.** Esta é a versão deste contrato que o Licenciado aceita no momento da compra.

**Licenciante:** START Automação Industrial Ltda, CNPJ 67.756.261/0001-07, Rua Francisco Hilário Rebelo, 52,
Ponte Grande, Lages/SC, CEP 88523-474.
**Licenciado:** a pessoa ou empresa indicada no campo `customer` do arquivo `tia.lic`.

## 1. Objeto

O Licenciante concede ao Licenciado uma licença de uso do software Tia-Portal-CLI (o "Software"): não exclusiva,
intransferível e sem direito de sublicenciar. A licença vale somente para as máquinas identificadas no
arquivo `tia.lic` e até a data de validade indicada nele, quando houver.

## 2. Propriedade

O Software, sua documentação e suas atualizações pertencem ao Licenciante e são protegidos pela Lei
9.609/1998 (Lei do Software) e pela Lei 9.610/1998 (direitos autorais). Este contrato licencia o uso e não
transfere nenhuma propriedade.

## 2.1 Conteúdo também publicado sob licença livre

Parte do conteúdo deste pacote — os scripts de `scripts/`, os documentos ali publicados e os arquivos
`README` — é publicada pelo Licenciante também como software livre, sob a GNU Affero General Public
License versão 3, no repositório público `github.com/Codyte/Tia-Portal-CLI`. O Licenciante é titular dos
direitos e licencia o mesmo conteúdo das duas formas: a cópia obtida naquele repositório segue a AGPL, e a
cópia entregue neste pacote segue este contrato. Este pacote não inclui o texto da AGPL, que está no
arquivo `LICENSE` do repositório público.

Não são publicados sob licença livre, em nenhuma hipótese:

- os executáveis e bibliotecas compilados, entre eles `runtime/v*/tia.exe` e `Tia.Core.dll`;
- os arquivos da base de conhecimento selada (primeira linha começando em `tia-kb1`), entre eles
  `docs/LIMITES.md`, `docs/study-map.json`, `docs/error-map.json` e `docs/topicos/`;
- o arquivo `tia.lic` e os documentos comerciais do pacote (`LICENSE.md`, `INSTALL.md`, `README.md`).

As restrições da seção 3 valem para a cópia entregue neste pacote e não retiram direitos que a AGPL conceda
sobre a cópia obtida no repositório público.

## 3. Restrições

É proibido ao Licenciado:

- copiar, distribuir, revender, alugar ou emprestar o Software ou o arquivo `tia.lic`, observada a
  seção 2.1;
- descompilar, desmontar ou fazer engenharia reversa do Software, exceto na medida em que a lei aplicável
  permitir expressamente;
- alterar, contornar ou desativar a verificação de licença;
- usar o Software para criar produto concorrente.

## 4. Terceiros

O Software é independente e não tem afiliação com a Siemens AG. Ele não inclui nenhum componente da
Siemens. O Licenciado precisa ter as próprias licenças de TIA Portal e Openness e cumprir os termos da
Siemens.

## 5. Responsabilidade técnica

O Software altera projetos de automação. O Licenciado é o único responsável por:

- revisar e validar toda alteração antes de carregá-la em CPU física ou de colocá-la em operação;
- manter cópias de segurança dos seus projetos;
- usar o Software somente em cópias de projeto destinadas a teste ou engenharia, nunca no projeto que está
  em produção.

Toda alteração exige a opção explícita `--apply`; sem ela, o Software apenas mostra o que faria. Ao usar
`--apply`, o Licenciado assume a alteração.

O Software não abre conexão online nem faz download por iniciativa própria. Todo acesso online exige
`--apply` e, por padrão, só alcança o PLC virtual do S7-PLCSIM Advanced: nos verbos `go-online`,
`download`, `upload-station`, `fingerprint-station`, `sim-run` e `ua-write`, um ponto de acesso que não
seja PLCSIM é recusado. A opção explícita `--allow-physical` libera esse bloqueio e existe para
laboratório; ao usá-la, o Licenciado assume integralmente o acesso à CPU física e os deveres desta
seção.

## 6. Garantia e limitação de responsabilidade

O Software é fornecido no estado em que se encontra, sem garantia de adequação a uma finalidade
específica. Nos limites da lei, a responsabilidade total do Licenciante fica limitada ao valor pago pela
licença. O Licenciante não responde por lucros cessantes, parada de produção ou danos indiretos.

## 7. Dados

### 7.1 Licença definitiva: ativação única e funcionamento offline

A licença definitiva é ativada **uma única vez** pela internet, conforme a seção 7.2. Depois da ativação, o Software funciona sem internet: a validação da licença é feita na máquina do Licenciado, por conferência de assinaturas digitais. Quando houver conexão, o Software pode verificar periodicamente a lista de revogação assinada (`revoked.json`), mantida em cache local; essa verificação apenas baixa a lista e não envia dado do Licenciado. Atualizações (`update --apply`) e o relatório de atrito opcional (`feedback --apply`) só ocorrem quando o Licenciado os executa explicitamente. Nenhum conteúdo de projeto e nenhuma telemetria saem da máquina. Licença emitida para um `machineId` informado pelo Licenciado dispensa a ativação.

### 7.2 Ativação: uma única requisição

A licença de avaliação e a licença definitiva não emitida para um `machineId` precisam de **uma
ativação pela internet**, feita na instalação ou na primeira execução. A requisição envia exatamente
seis campos, e nenhum outro: a versão do protocolo, o identificador da máquina (`machineId`, valor
derivado por hash, que não identifica pessoa), um hash do identificador da placa-mãe, o número de
série da licença, o tipo da licença (avaliação ou definitiva) e um número aleatório de uso único. Não
são enviados nomes de projeto, caminhos de arquivo, nome de usuário, nome da máquina, conteúdo de
projeto nem qualquer dado de engenharia. Ativado, o Software funciona sem internet. Nova requisição
só ocorre se o registro local da ativação for perdido ou, na avaliação, se o registro de relógio for
perdido. Sem a ativação o Software não funciona.

### 7.3 Dados do cadastro de avaliação

Para receber uma licença de avaliação, o interessado informa um endereço de e-mail. O
Licenciante registra, desse cadastro:

| dado | para quê |
|---|---|
| endereço de e-mail e o domínio dele | identificar o cadastro e recusar endereços descartáveis |
| `machineId` | impedir que a mesma máquina abra um segundo período gratuito |
| número de série da licença de avaliação | ligar o cadastro à licença entregue |
| data e hora do cadastro e da ativação | delimitar o período gratuito |
| endereço IP de origem | conter abuso automatizado do cadastro |
| idioma da página do cadastro | enviar as mensagens de acompanhamento no idioma usado no pedido |
| resposta e comentário sobre o teste (quando enviados) | dar suporte e melhorar o Software |

A finalidade é impedir o uso repetido do período gratuito, conter abuso e acompanhar a avaliação
(base legal: legítimo interesse, art. 7º, IX, da Lei 13.709/2018). Para acompanhar a avaliação, o
Licenciante pode enviar ao e-mail cadastrado até duas mensagens por avaliação: uma de ajuda com a
instalação e uma perto do fim do teste, com pedido de opinião e o endereço de compra. Toda mensagem
traz um link para não receber mais, e as respostas são usadas apenas para dar suporte e melhorar o
Software. Esta regra vale para os cadastros feitos a partir desta versão. Fora isso, esses dados
não são usados para publicidade nem compartilhados com terceiros. **O endereço IP é apagado
automaticamente após 90 dias**, por rotina diária do próprio sistema. Os demais dados são mantidos
enquanto durar a finalidade acima.

### 7.4 Dados da compra

Na compra de uma licença, o Licenciante registra o identificador do pedido, o endereço de e-mail do
comprador, o valor e a moeda, o identificador do pagamento devolvido pelo provedor, a versão desta
EULA aceita no momento da compra, a data e o endereço IP dessa aceitação, e a situação do pedido.
Nenhum identificador de máquina é pedido nem registrado na compra: a licença definitiva se vincula
sozinha à primeira máquina em que for executada.
O e-mail serve para entregar a licença e dar suporte; o registro da aceitação é a prova de que esta
EULA foi aceita naquela versão (base legal: execução do contrato, art. 7º, V, e cumprimento de
obrigação legal, art. 7º, II). Esses dados são mantidos pelos prazos legais aplicáveis. O Licenciante não recebe nem armazena dados de cartão: o pagamento é processado pelo
provedor contratado, que atua como operador dos dados da transação.

### 7.5 Operadores e tratamento fora do Brasil

O Licenciante usa três fornecedores, cada um apenas para a função indicada: hospedagem do site e dos
registros, envio dos e-mails de cadastro e de entrega da licença, e processamento do pagamento.
Esses fornecedores podem tratar os dados acima fora do território nacional, nos termos do art. 33 da
Lei 13.709/2018. Nenhum dado de engenharia do Licenciado é enviado a qualquer um deles.

### 7.6 O que nunca sai da máquina do Licenciado

Os registros de uso do Software ficam no arquivo `workspace/telemetry.log`, na máquina do Licenciado, e
nunca são transmitidos. O mesmo vale para nomes e conteúdo de projeto, caminhos de arquivo, nome de
usuário e nome da máquina: nenhum deles é enviado em nenhuma das situações descritas nesta seção.

### 7.7 Direitos do titular

O titular pode pedir confirmação do tratamento, acesso, correção e exclusão dos dados pelo endereço
de contato do Licenciante. Na exclusão de um cadastro de avaliação, o `machineId`, o número de série
e a data são mantidos de forma desvinculada do e-mail, porque são justamente o que impede a
reabertura do período gratuito; essa retenção residual não permite identificar o titular.

### 7.8 Relatório de atrito (opcional)

O comando `tia feedback --apply` envia ao Licenciante um único arquivo Markdown escrito pelo próprio
Licenciado, junto com o arquivo `tia.lic` que comprova a licença. O envio é sempre voluntário: sem
`--apply` o comando apenas mostra o texto exato que sairia da máquina, já com caminhos de usuário,
e-mails e chaves removidos. O conteúdo é de responsabilidade de quem envia; não inclua dados de
clientes nem de projetos confidenciais. O Licenciante guarda o relatório para corrigir e melhorar o
Software e o exclui a pedido, pela seção 7.7. Esta seção é a única exceção à seção 7.6, e só ocorre
por ação explícita do Licenciado.

## 8. Suporte e atualizações

A licença definitiva é **perpétua** para o Software adquirido: continua funcionando indefinidamente após a ativação. Estão incluídos **12 meses de atualizações**, contados da data da compra, sem custo adicional: as atualizações publicadas pelo Licenciante, entregues como um novo pacote. Após os 12 meses, o Software continua funcionando, sem prazo, na última versão obtida; a renovação de manutenção para receber novas atualizações é opcional, contratada em separado e nunca obrigatória. O arquivo `tia.lic` continua válido na mesma máquina. Prazo de resposta e canal de suporte seguem a proposta comercial aceita pelo Licenciado.

## 9. Rescisão

Qualquer violação deste contrato encerra a licença automaticamente. Nesse caso, o Licenciado deve apagar
o Software e o arquivo `tia.lic`.

## 10. Foro

Fica eleito o foro da comarca de Lages/SC para resolver qualquer questão sobre este contrato.
