# EXPFIS — Experiências de Física com aquisição de dados

Aplicativos abertos, de acesso direto pelo navegador, que usam os sensores
(microfone, acelerômetro, giroscópio, cronômetro) do celular ou do computador para medir e analisar experiências de Física.
Projeto irmão do [SIMFIS](https://simfis.netlify.app), que reúne as simulações.

Grupo de Pesquisa Espaços e Recursos Alternativos de Ensino e Aprendizagem (CNPq),
Departamento de Física e Química, ICEI, PUC Minas.

## Aplicativos

| Aplicativo | Sensor | Página | Materiais |
|---|---|---|---|
| Análise de colisões inelásticas | microfone | `colisoes_inelasticas.html` | `colisoes_inelasticas_materiais.html` |
| Análise da queda livre | microfone | `analise_queda.html` | `analise_queda_materiais.html` |
| Análise do movimento de um elevador | acelerômetro | `analise_elevador.html` | `analise_elevador_materiais.html` |
| Análise do movimento de um carrinho | acelerômetro | `analise_carrinho.html` | `analise_carrinho_materiais.html` |
| Análise do deslizamento | acelerômetro | `analise_deslizamento.html` | `analise_deslizamento_materiais.html` |
| Análise da corrida | acelerômetro | `analise_corrida.html` | `analise_corrida_materiais.html` |
| Momento de inércia de um volante | acelerômetro | `analise_volante.html` | `analise_volante_materiais.html` |
| Análise do pêndulo simples | giroscópio (ou acelerômetro) | `analise_pendulo.html` | `analise_pendulo_materiais.html` |
| Análise de uma experiência de movimento | cronômetro (instalável, funciona sem internet) | `analise_movimento.html` | `analise_movimento_materiais.html` |
| Análise do tempo de reação | cronômetro (toque na tela) | `analise_reacao.html` | `analise_reacao_materiais.html` |

Cada página é um arquivo HTML autônomo, sem bibliotecas externas. O aplicativo de
movimento é instalável (PWA): `manifest.webmanifest`, `sw-analise.js` e os ícones.

Os sensores só funcionam em HTTPS (o Netlify já serve assim). No iPhone, o acesso ao
acelerômetro é pedido ao tocar em "Iniciar".

## Publicação

Site estático, publicado no Netlify. Sem etapa de build: a pasta inteira é o site.
