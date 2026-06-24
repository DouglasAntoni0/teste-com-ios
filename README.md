# Teste iOS - EBAC Shop com WebdriverIO, Appium e Sauce Labs

![WebdriverIO](https://img.shields.io/badge/WebdriverIO-mobile%20testing-EA5906?style=for-the-badge&logo=webdriverio&logoColor=white)
![Appium](https://img.shields.io/badge/Appium-iOS%20automation-472BDE?style=for-the-badge&logo=appium&logoColor=white)
![Sauce Labs](https://img.shields.io/badge/Sauce%20Labs-cloud%20execution-E2231A?style=for-the-badge)
![QA](https://img.shields.io/badge/QA-testability%20analysis-0A66C2?style=for-the-badge)

Projeto de automação mobile iOS para a EBAC Shop, usando WebdriverIO, Appium, XCUITest e Sauce Labs. Além da tentativa de execução automatizada, o repositório documenta um diagnóstico técnico importante: a testabilidade do aplicativo impacta diretamente a confiabilidade da automação.

## Visão geral

Automação mobile iOS exige mais do que configurar runner. É necessário que a aplicação exponha elementos identificáveis, fluxos previsíveis e uma estrutura compatível com inspeção. Este projeto registra tanto a configuração de execução quanto a análise de bloqueios encontrados durante a tentativa de automatizar o app.

Essa leitura é valiosa em QA porque nem toda falha é “erro do teste”. Às vezes o teste revela um problema de testabilidade do produto.

## Objetivo do projeto

O objetivo é validar a viabilidade de automação do fluxo de compra/cadastro em iOS usando:

- WebdriverIO;
- Appium;
- XCUITest;
- Sauce Labs;
- simulador iPhone;
- execução remota com app em storage.

## Stack utilizada

| Tecnologia | Papel |
| --- | --- |
| WebdriverIO | Runner de automação |
| Appium | Automação mobile |
| XCUITest | Engine iOS |
| Sauce Labs | Execução em nuvem |
| Mocha | Framework de teste |
| JavaScript | Linguagem da automação |

## O que este projeto demonstra

| Competência | Evidência no projeto | Valor técnico |
| --- | --- | --- |
| Mobile testing | Configuração WebdriverIO/Appium para iOS | Prepara execução em app real/simulado |
| Execução em cloud | Uso de Sauce Labs via variáveis de ambiente | Permite teste remoto escalável |
| XCUITest | Capability `appium:automationName` configurada | Usa engine adequada para iOS |
| Diagnóstico de testabilidade | Identificação de ausência de seletores estáveis | Separa falha de script de limitação do app |
| Comunicação técnica | Registro objetivo do bloqueio | Ajuda tomada de decisão sobre qualidade do produto |

## Estado técnico

A infraestrutura de execução foi configurada para Sauce Labs com:

- credenciais por variáveis de ambiente;
- simulador iPhone;
- versão iOS definida;
- aplicativo referenciado via storage;
- runner Mocha com WebdriverIO.

O ponto crítico identificado está na aplicação alvo: elementos sem identificadores de acessibilidade estáveis dificultam a automação confiável. Em projetos reais, isso deve ser tratado como requisito de qualidade do produto, não como detalhe da automação.

## Diagnóstico de testabilidade

Automação mobile confiável depende de atributos estáveis, como:

- `accessibilityId`;
- labels consistentes;
- fluxo inicial previsível;
- hierarquia acessível por ferramentas de inspeção;
- estados de tela bem definidos.

Quando esses elementos não existem ou são instáveis, a suíte tende a ficar frágil, cara de manter e sujeita a falsos negativos.

## Como executar

Clone o repositório:

```bash
git clone https://github.com/DouglasAntoni0/teste-com-ios.git
cd teste-com-ios
```

Instale dependências:

```bash
npm install
```

Configure as variáveis de ambiente:

```bash
SAUCE_USERNAME=seu_usuario
SAUCE_ACCESS_KEY=sua_chave
```

Execute:

```bash
npm run wdio
```

> Nunca exponha credenciais reais em README, logs ou commits. Use secrets/variáveis de ambiente.

## Estratégia de QA aplicada

A estratégia deste repositório inclui duas frentes:

1. **Configuração da automação:** preparar WebdriverIO/Appium/Sauce Labs.
2. **Avaliação de testabilidade:** identificar se a aplicação oferece condições adequadas para automação estável.

Essa segunda parte é especialmente importante. Um QA maduro não apenas escreve scripts; ele aponta riscos técnicos que impedem a automação de gerar confiança.

## Recomendações técnicas para o app alvo

Para melhorar a automação, a aplicação deveria expor:

- identificadores de acessibilidade únicos para botões e campos;
- fluxo inicial documentado;
- estados de carregamento claros;
- mensagens previsíveis;
- elementos críticos com nomes estáveis.

## Resultado técnico

Este projeto valoriza uma competência sênior em QA: saber quando o problema não está no teste, mas na testabilidade do produto. A automação mobile depende de seletores estáveis, fluxos previsíveis e contrato claro entre desenvolvimento e qualidade.

## Competências evidenciadas

- WebdriverIO.
- Appium.
- XCUITest.
- Sauce Labs.
- Diagnóstico de testabilidade.
- Execução remota mobile.
- Comunicação técnica de bloqueios.

## Possíveis evoluções

- Adicionar Appium Inspector ao fluxo de análise.
- Documentar árvore de elementos encontrada.
- Usar accessibility IDs caso sejam adicionados ao app.
- Criar screenshots automáticos em falhas.
- Integrar execução a pipeline.
- Separar testes por fluxo mobile.

## Conclusão

Este repositório comunica uma habilidade que diferencia QA operacional de QA técnico: entender o produto como sistema testável. A automação só gera confiança quando o app oferece estabilidade suficiente para ser automatizado. Identificar isso é parte essencial da engenharia de qualidade.
