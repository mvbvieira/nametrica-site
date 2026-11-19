# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Static HTML/CSS, sem build, publicado na Vercel (pedido do usuário: "um projeto separado para eu subir na vercel"). Domínio: nametrica.com.br.

## Users

- Donos e gestores de empresas que atendem clientes pelo WhatsApp; academias e redes de academia são o primeiro segmento (piloto). Abrem pelo celular, entre uma tarefa e outra, e querem saber se o atendimento está bom sem ler conversa por conversa.
- Revisores da Meta, que conferem a empresa, a política de privacidade e as instruções de exclusão de dados para aprovar a Nametrica como Tech Provider da WhatsApp Business Platform.

## Product Purpose

A Nametrica lê as conversas de atendimento do WhatsApp da empresa e mostra, em números, como o atendimento está: tempo de resposta no horário de atendimento, perguntas que ficaram sem resposta, conversas abandonadas, oportunidades de venda perdidas e a qualidade das mensagens. O site existe para apresentar o produto e publicar a política de privacidade exigida pela Meta.

## Positioning

Só lê, nunca envia: a plataforma nunca manda mensagem pelo WhatsApp. Os tempos são calculados de forma determinística no calendário e no horário da empresa; a IA classifica intenção e se a pergunta foi respondida, mas nunca calcula tempo.

## Capabilities and Constraints

- Métricas: primeira resposta, tempo de resposta em horário útil, SLA, perguntas sem resposta, conversas abandonadas, oportunidades, qualidade das mensagens, visão por unidade e da rede.
- IA (OpenAI) recebe só o texto necessário, sem nome nem telefone; transcrição de áudio só quando a empresa liga, e o áudio nunca é guardado.
- Telefone cifrado no banco. A empresa cliente é a controladora dos dados dos clientes dela; a Nametrica é a operadora.
- Retenção proposta: mensagens e análises por 12 meses, payload bruto por 30 dias (a confirmar por contrato).
- Suboperadores conhecidos: Meta (WhatsApp Business Platform), OpenAI, DigitalOcean (hospedagem), Resend (e-mail), Tawk.to (suporte no painel).

## Brand Commitments

- Nome: Nametrica. Textos em português do Brasil.
- Responsável legal: 63.474.834 JESSICA VIEIRA DA SILVA OMENA, CNPJ 63.474.834/0001-59 (MEI), Santo André/SP, CEP 09251-000. Endereço completo não é exibido.
- Contato e encarregado de dados: privacidade@nametrica.com.br.
- Não imitar marca da Meta nem do WhatsApp (sem verde do WhatsApp, sem ícones deles).

## Evidence on Hand

Nenhum depoimento, cliente nomeado, número de resultado ou preço publicado. Não inventar.

## Product Principles

1. Número antes de opinião: o gestor vê o tempo medido, não um "achômetro".
2. Só ler: nada sai pelo WhatsApp da empresa.
3. Mínimo de dado pessoal: cada dado tem finalidade; o resto não é coletado.
4. Sem base, sem número: métrica sem dado aparece como "—", nunca 0.
