# Arquitetura: cliente ↔ gestão

## Princípio

Um dado só. O cliente cria, a gestão decide, o cliente consulta. Nenhuma cópia paralela, nenhuma planilha no meio.

## Registro de reserva

| Campo | Quem escreve | Observação |
|---|---|---|
| Código curto | Sistema | Identifica o pedido para o cliente |
| Nome e telefone | Cliente | Telefone é a chave de consulta, junto do código |
| Data, horário, pessoas, área, ocasião | Cliente | Validados contra o funcionamento da casa |
| Status | Gestão | `pendente` → `confirmada` → `chegou`, ou `cancelada` / `no_show` |
| Cancelamento | Cliente ou gestão | Cliente cancela com código + telefone |

## Regras já aplicadas no webapp do cliente

- Dias fechados não aceitam reserva.
- Última reserva: 1 hora antes do fechamento.
- Consulta exige código **e** telefone. Telefone errado retorna "não encontrado", sem vazar existência do código.
- O pedido nasce `pendente`. Nada é prometido ao cliente antes da casa confirmar.

## Cardápio

12 categorias e 60 itens estruturados com preço, a partir do site oficial. A edição pela casa entra na gestão sobre a mesma estrutura, sem republicar o app do cliente. No site estático, o cardápio é fixo no arquivo e muda republicando a página.

## O que a gestão adiciona

1. Reservas do dia e da semana, filtradas por status.
2. Confirmar, marcar chegada, cancelar e registrar no-show.
3. Editar cardápio, preços e horários de funcionamento.
4. Avisos para a equipe quando um pedido novo entra.

## Site estático (`site/index.html`)

Página única pronta para GitHub Pages, independente do webapp: não grava reserva nem conversa com a gestão. Mostra status aberto/fechado no fuso de São Paulo, cardápio com preços e monta o pedido de reserva como mensagem pronta para o WhatsApp público da casa, validando dia fechado (segunda e terça), passado, horário de funcionamento e última reserva 1 hora antes de fechar. Publicar no Pages é passo do dono do repositório; até lá, o site não está online. O logo é referenciado em `../assets/logo-estrago-bar.png`, então a publicação precisa incluir a pasta `assets/`.

## Fora do escopo por enquanto

- Pagamento ou sinal de reserva.
- Envio automático de WhatsApp. Hoje é mensagem pronta, enviada pelo cliente.
- Confirmação automática. A casa decide.
