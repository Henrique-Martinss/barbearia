# Barbearia

Site para uma barbearia, com catálogo de serviços e fluxo de agendamento online. Projeto de estudo/prática de front-end, com integração real ao Firebase.

## O que o site tem

- **Hero** com a identidade visual da barbearia
- **Serviços** — 10 cards com preço: Acabamento, Barba, Corte + Botox Prime, Sobrancelha, Luzes, Corte Infantil, Tesoura, Máquina e Tesoura, Máquina e Corte Sensorial
- **Depoimentos** de clientes
- **Agendamento por barbeiro** (Rodrigo e Melqui), em um fluxo de modais em etapas:
  1. escolha de data e horário;
  2. escolha do serviço (com busca e lista de mais de 50 serviços com preços);
  3. nome do cliente;
  4. produtos opcionais, com soma do total;
  5. oferta do clube de assinatura ("RA Club");
  6. convite para avaliar a barbearia no Google.
- **Verificação de disponibilidade e gravação do agendamento no Firestore** (coleção `agendamentos`): o site consulta os horários já ocupados antes de confirmar e salva a reserva
- **Confirmação via WhatsApp**: ao final, abre o WhatsApp com a mensagem do agendamento pronta
- **Mapa do Google Maps** embutido com a localização da barbearia, botão flutuante de WhatsApp e links para as redes sociais
- **Menu mobile** responsivo e rolagem suave

Parte dos dados de contato exibidos no site é fictícia (por exemplo, o telefone "(81) 0000-0000" e o WhatsApp "5554999999999" dos botões de agendamento), e o fluxo de agendamento depende do projeto Firebase configurado no `script.js`.

## Tecnologias

- HTML5
- CSS3 (`style.css`)
- JavaScript (módulo ES, `script.js`)
- Firebase Firestore (via CDN, v10.12.2) — consulta de disponibilidade e gravação dos agendamentos
- Google Fonts (Poppins) e Boxicons (via CDN)
- Google Maps (embed)

## Como rodar localmente

Como o `script.js` é um módulo ES e importa o Firebase via CDN, o ideal é servir os arquivos por um servidor local (abrir o `index.html` direto pode bloquear o módulo):

```bash
python3 -m http.server 8000
```

E acessar `http://localhost:8000`.

## Demonstração

[Ver o site no ar](https://henrique-martinss.github.io/barbearia/)
