# PortugueseGame — protótipo de palavras

Experimento de alfabetização de Sidiney Rodrigues em Python e Tkinter. A intenção é apresentar uma palavra com uma letra ocultada para o estudante reconhecer a letra ausente.

## Estado atual

O arquivo main.py é um protótipo e está fora da seleção pública do portfólio até revisão do fluxo. A leitura do código identificou:

- dependência de um dicionário externo baixado ao iniciar, sem alternativa local;
- chamadas a tk.messagebox sem importação explícita do módulo;
- nova letra ocultada na tela sem atualização do estado usado pelo botão de conferência;
- palavras sorteadas de um dicionário geral, sem seleção por etapa de alfabetização.

Não é apresentado como atividade pronta para aplicação em turma. Uma revisão precisa manter a intenção pedagógica, corrigir o estado de cada rodada, permitir retentar com feedback e selecionar vocabulário apropriado ao público. A interface e a atividade ainda precisam ser testadas em uso.

Para praticar escrita com um recurso disponível, conheça o [CallGuide](https://sidineyr.github.io/callguide/). Seus arquivos estão no GitHub; a publicação na Google Play aguarda autorização do Google.

## English

An early Python/Tkinter missing-letter activity. The current prototype has an external dictionary dependency, message-box imports and round-state issues. It is outside the selected portfolio until the workflow and educational vocabulary are reviewed. No classroom readiness is claimed.

## Español

Prototipo de actividad de letras ausentes en Python/Tkinter. La versión actual depende de un diccionario externo y tiene problemas de importación de mensajes y estado de ronda. Queda fuera del portafolio seleccionado hasta revisar el flujo y el vocabulario educativo. No se presenta como listo para el aula.
