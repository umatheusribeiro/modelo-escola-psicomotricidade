---
name: comecar
description: "Configura este repositório com uma entrevista simples sobre a escola. Use na primeira vez, em 'começar', 'configurar' ou 'continuar a configuração'."
---

# Começar

A pessoa pode nunca ter usado GitHub. Faça por ela e explique em uma frase.

## Como conduzir

- Uma rodada por mensagem, até cinco perguntas. Aceite áudio transcrito, foto da logo, site ou texto bagunçado.
- "Não sei" vale: deixe `PENDENTE` e siga.
- Grave ao fim de cada rodada. Se pode só ler o repositório, entregue os arquivos inteiros para ela colar.
- Já preenchido? Mostre e pergunte antes de mudar.
- Nome de criança, laudo, documento ou senha no chat: não grave e avise.

## Antes das perguntas

1. Abra com uma frase: "Oi! Vou te fazer perguntas em rodadas curtas para deixar tudo com a cara do seu projeto. Pode responder do seu jeito e pular o que não souber." Faça a rodada 1 **na mesma mensagem**.
2. Se você tem terminal, confira sem perguntar: `gh repo view --json owner,visibility`. A cópia precisa ser **dela** e **privada**. Não é? Explique e ajude a resolver antes de gravar respostas. Sem `gh`, pergunte.
3. Alguma rodada já gravada? Diga o que já sabe e continue da primeira com `PENDENTE`.

## Rodadas

1. **A escola** → `projeto/visao.md`: nome, cidade, situação, serviços, o que é e o que não é, responsável técnica.
2. **As famílias** → `projeto/publico.md`: quem procura, por quê, dúvidas, idades.
3. **A voz** → `projeto/tom-de-voz.md`: três palavras, um texto real, palavras que incomodam.
4. **O visual** → `design-system/`: logo, cores, referências. Mude `tokens.json` e as tabelas do `README.md` juntos e confira o contraste.
5. **A linha de trabalho** → `conhecimento/psicomotricidade/fundamentos.md`: autores, abordagem, o que não usa.
6. **O funcionamento** → `escola/`: turmas, espaço, materiais, equipe, processos.
7. **O foco** → `projeto/prioridades.md`: 90 dias e horas por semana.

## Fim

Troque a linha **Configuração** de `projeto/visao.md` por "feita em (data)". Mostre um resumo de até 20 linhas, corrija, liste o que ficou `PENDENTE` e lembre que `escola/processos/seguranca-e-emergencia.md` precisa estar pronto antes de receber crianças. Apresente os três agentes mais úteis para o foco dela, com o comando de cada um. Ofereça a skill `salvar`.
