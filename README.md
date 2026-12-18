# Python PDF

Conversor de arquivos PDF para Excel (`.xlsx`), desenvolvido em Python em três fases de complexidade crescente, cada uma com suas próprias validações.

> **Status:** Fase 1 em desenvolvimento.

## Fases

| Fase | Tipo de PDF | Abordagem | Versão |
|---|---|---|---|
| 1 | Simples e estruturado (texto selecionável, tabelas bem definidas) | Extração direta de texto e tabelas | v1.0 |
| 2 | Imagem/foto (escaneado) | OCR | v2.0 |
| 3 | Sem estrutura definida | Regras de validação e ferramentas adicionais | v3.0 |

Uma fase só começa quando a anterior está funcionando, testada e publicada com tag no GitHub.

## Validações

- **Entrada:** apenas `.pdf`, tamanho máximo, arquivos corrompidos ou protegidos por senha tratados sem travar.
- **Saída:** conferência de linhas/colunas, tipos de dado (datas, números, moeda) e totais quando existirem.
- **Relatório:** o que foi extraído, o que falhou e o que ficou com baixa confiança.
- **Nenhum dado inventado:** o que não for lido com segurança fica marcado como pendente para revisão.

## Segurança

O projeto segue as premissas de [`PRINCIPIOS_DE_CIBERSEGURANCA.md`](PRINCIPIOS_DE_CIBERSEGURANCA.md) e [`ERROS_COMUNS_DE_SEGURANCA.md`](ERROS_COMUNS_DE_SEGURANCA.md), baseadas no OWASP Top 10 e no CWE Top 25.

- Todo o processamento é **local**: nenhum PDF é enviado para serviços externos.
- O PDF original nunca é sobrescrito; a saída é sempre um arquivo novo.
- Dados reais nunca entram no repositório; exemplos e testes usam apenas PDFs fictícios.
- Segredos, quando necessários, vêm de variáveis de ambiente (ver [`.env.example`](.env.example)).

Para reportar uma vulnerabilidade, veja [`SECURITY.md`](SECURITY.md).

## Como usar

Instruções de instalação e uso serão adicionadas ao final da Fase 1.

## Desenvolvimento

Desenvolvido por mim com apoio de IA (Claude Code), seguindo as regras de [`CLAUDE.md`](CLAUDE.md): revisão humana de todo código e aprovação antes de commits, instalações e comandos destrutivos.

## Licença

[MIT](LICENSE)
