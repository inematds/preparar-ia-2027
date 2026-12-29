# Os 4 C da IA: pare de correr atrás e melhore enquanto ela melhora

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

[![Os 4 C da IA](guia/assets/banner.jpg)](https://inematds.github.io/preparar-ia-2027/guia/)

## O que é

Um kit grátis para quem usa IA no trabalho e sente que está sempre ficando para trás. Em vez de correr atrás de cada novidade, você dá um papel para a IA: consultor, colega, contratado ou coach. Cada papel vem com um pedido pronto e o sinal de quando passar para o próximo. Só precisa de um chat de IA; não há o que programar nem instalar.

## 📖 Guia de uso

**https://inematds.github.io/preparar-ia-2027/guia/**

🎬 Vídeo: [Pare de correr atrás da IA: os quatro C para usar em 2027 sem ficar para trás](https://www.youtube.com/watch?v=TlU-WJdi8Zo)

## Peça para a sua IA

```
Quero usar a IA com o método dos quatro C, em que ela tem um papel: consultor (responde), colega (conhece o meu trabalho), contratado (faz o serviço e para nos pontos que eu marcar) e coach (me treina).
Me faça uma pergunta de cada vez para descobrir qual papel serve à minha tarefa desta semana. Depois me dê o pedido pronto para esse papel e o sinal de que posso passar para o próximo. Não peça dados de clientes, de saúde nem das minhas finanças.
```

## Ficha dos 4 C

| | 1 · Consultor | 2 · Colega | 3 · Contratado | 4 · Coach |
|---|---|---|---|---|
| A IA | responde | pensa junto | faz o serviço | treina você |
| Você | pergunta melhor | pensa melhor | marca paradas e confere | aprende melhor |
| Suba quando | mesmo com AIMS, sai genérico porque ela não conhece você | o resultado soa como você | o serviço repetido roda semanas, as paradas funcionam e você confere | use desde o primeiro dia |

Versão para preencher: [kit/FICHA.md](kit/FICHA.md).

## Quanto custa

O guia e o kit são grátis e abertos. Você precisa de um chat de IA: muitos têm plano sem custo, com limite, e outros pedem assinatura. O kit não chama serviço pago por uso.

## O que vem no kit

Este kit serve para você usar a IA com um papel claro e continuar aprendendo. Para isso, você recebe:

- [1 · Consultor](kit/1-consultor.md): pedido em branco com AIMS e o exemplo do contrato.
- [2 · Colega](kit/2-colega.md): apresentação, entrevista e a sua ideia primeiro.
- [3 · Contratado](kit/3-contratado.md): ficha de pontos de parada e o que conferir.
- [4 · Coach](kit/4-coach.md): ensaio de conversa difícil e os dois baldes (informação × transformação).
- [Ficha dos 4 C](kit/FICHA.md): os papéis lado a lado e o seu próximo passo.
- [Playbook](PLAYBOOK.md): quatro semanas para pôr na rotina.

---

## Instalação técnica

Não há instalação: são arquivos Markdown. A pasta `guia/` é uma página estática publicada pelo GitHub Pages.

## O processo, do início ao fim

1. 🧠 Você abre a [ficha](kit/FICHA.md) e marca o seu papel de hoje.
2. 🧠 Cola o pedido do papel no chat de IA e faz uma tarefa real.
3. 🧠 Confere o resultado e anota o sinal para subir.
4. 🧠 Quem mantém o guia: edita o corpo da página, monta e confere com `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py .`
5. ⚙️ `git push` publica pelo GitHub Actions (`.github/workflows/pages.yml`).
