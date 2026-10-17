# EBAC Shop no iOS — WebdriverIO e Sauce Labs

Estudo de automação de compra com JavaScript, WebdriverIO 8, Mocha, Appium e XCUITest. A configuração usa Sauce Labs na região `us-west-1`.

## Fluxo e limites

O spec `test/specs/compra.ios.e2e.js` tenta realizar login, selecionar Ingrid Running Jacket, adicionar ao carrinho, cadastrar endereço e finalizar com Cash on Delivery. Ao final, procura `Transaction successful!`.

A reprodução depende dos accessibility IDs e do fluxo da versão do aplicativo enviada ao storage. Foram identificados bloqueios de testabilidade no app; a presença do spec e da configuração não comprova aprovação da compra. Os seletores e pausas fixas precisam ser revisados quando o app mudar.

## Pré-requisitos

- Node.js 20 ou 22 e npm.
- Conta Sauce Labs com execução em simulador iOS disponível.
- App compilado para simulador, enviado ao App Storage como `LojaEBAC-sim.zip` na região `us-west-1`.
- Acesso ao aplicativo e aos dados de teste usados pelo cenário.

O app não acompanha o repositório. A configuração seleciona `iPhone 13 Simulator`, iOS `15.4` e XCUITest; confira a disponibilidade dessa combinação na sua conta antes de executar. O serviço Sauce Connect está habilitado no arquivo WDIO.

## Executar

```bash
git clone https://github.com/DouglasAntoni0/teste-com-ios.git
cd teste-com-ios
git checkout main
npm ci
```

No PowerShell:

```powershell
$env:SAUCE_USERNAME = "seu-usuario"
$env:SAUCE_ACCESS_KEY = "sua-chave"
npm run wdio
```

No Bash:

```bash
export SAUCE_USERNAME="seu-usuario"
export SAUCE_ACCESS_KEY="sua-chave"
npm run wdio
```

`wdio.conf.js` lê as credenciais de `process.env`. As variáveis precisam estar exportadas no terminal que inicia o comando; um arquivo `.env` não é carregado automaticamente. Não versione valores reais.

## Diagnóstico

Consulte a sessão, o vídeo e os logs no Sauce Labs. Se a sessão não iniciar, confira credenciais, região, arquivo no storage e capabilities. Se iniciar mas falhar ao localizar elementos, compare a árvore de acessibilidade da versão do app com os seletores do spec.

## Integração contínua

Este repositório não possui workflow de CI. A versão com pipeline está em [testes-ci-mobile](https://github.com/DouglasAntoni0/testes-ci-mobile).

## Evolução

- Registrar os elementos e os bloqueios encontrados com Appium Inspector.
- Substituir pausas fixas por esperas de estado.
- Usar accessibility IDs estáveis para os passos críticos.
- Preservar screenshots e logs de falha junto à execução.
