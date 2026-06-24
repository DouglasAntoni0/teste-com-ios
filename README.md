# Teste iOS - EBAC Shop com WebdriverIO, Appium e Sauce Labs

![WebdriverIO](https://img.shields.io/badge/WebdriverIO-mobile%20testing-EA5906?style=for-the-badge&logo=webdriverio&logoColor=white)
![Appium](https://img.shields.io/badge/Appium-iOS%20automation-472BDE?style=for-the-badge&logo=appium&logoColor=white)
![Sauce Labs](https://img.shields.io/badge/Sauce%20Labs-cloud%20execution-E2231A?style=for-the-badge)
![QA](https://img.shields.io/badge/QA-testability%20analysis-0A66C2?style=for-the-badge)

Projeto de automação mobile iOS para a EBAC Shop, usando WebdriverIO, Appium, XCUITest e Sauce Labs. Além da tentativa de execução automatizada, o repositório documenta um diagnóstico técnico importante: a testabilidade do aplicativo impacta diretamente a confiabilidade da automação.

## O que este projeto demonstra

| Competência | Evidência no projeto |
| --- | --- |
| Mobile testing | Configuração WebdriverIO/Appium para iOS |
| Execução em cloud | Uso de Sauce Labs com credenciais via variáveis de ambiente |
| XCUITest | Capability `appium:automationName` configurada para iOS |
| Diagnóstico de testabilidade | Identificação de ausência de seletores estáveis e divergência de fluxo |
| Comunicação técnica | Registro objetivo do bloqueio, sem confundir falha de ambiente com falha de teste |

## Estado técnico

A infraestrutura de execução foi configurada para Sauce Labs com:

- `SAUCE_USERNAME` e `SAUCE_ACCESS_KEY` via ambiente.
- Simulador `iPhone 13`, iOS `15.4`.
- Aplicativo `LojaEBAC-sim.zip` referenciado via storage.
- Runner Mocha com WebdriverIO.

O ponto crítico identificado está na aplicação alvo: elementos sem identificadores de acessibilidade estáveis dificultam a automação confiável. Em projetos reais, isso deve ser tratado como requisito de qualidade do produto, não como detalhe da automação.

## Como executar

```bash
git clone https://github.com/DouglasAntoni0/teste-com-ios.git
cd teste-com-ios
npm install
```

Configure as variáveis:

```bash
SAUCE_USERNAME=seu_usuario
SAUCE_ACCESS_KEY=sua_chave
```

Execute:

```bash
npm run wdio
```

## Resultado técnico

Este projeto valoriza uma competência sênior em QA: saber quando o problema não está no teste, mas na testabilidade do produto. A automação mobile depende de seletores estáveis, fluxos previsíveis e contrato claro entre desenvolvimento e qualidade.
