# Radar do Comércio Brasileiro 🇧🇷

Site de uma página, em formato **scrollytelling**, sobre as **exportações, importações e a balança comercial do Brasil**. Enquanto o leitor rola a página, o texto avança e o gráfico ao lado muda para acompanhar a história. Todos os dados vêm de fontes oficiais: MDIC/Secex (Comex Stat) e Banco Central do Brasil.

Este é o meu primeiro repositório no GitHub, criado para aprender como a plataforma funciona: repositórios, branches, pull requests e GitHub Pages.

🔗 **Site publicado:** https://d-gianni.github.io/claude_test/ (funciona depois de ativar o GitHub Pages; veja abaixo)

---

## A história, capítulo por capítulo

| Capítulo | O que o gráfico mostra enquanto você rola |
| --- | --- |
| **1. Uma década de superávits** | Exportações → importações → saldo (recorde de 2023) → corrente de comércio, de 2015 a 2025 |
| **2. O que o Brasil vende** | Setores (ISIC) em US$ e em % → 15 principais produtos (SH4) → concentração nos cinco primeiros |
| **3. Preço × volume** | Volume e valor unitário de petróleo, minério de ferro, soja e café → decomposição de 2025 |
| **4. Parceiros e tarifas** | Fluxos por país → China e EUA em destaque → saldo bilateral → efeito das tarifas americanas |
| **5. O que o Brasil compra** | Importações por categoria econômica (CGCE) em 2025 e 2024 → variação |
| **6. 2026** | Exportações mensais de 2025 e 2026 → saldo acumulado no ano |
| **Método e fontes** | Diferença entre o saldo do MDIC (IMTS) e o do Banco Central (BPM6), notas de verificação e fontes |

O público-alvo são estudantes de economia de nível intermediário a avançado. Passe o mouse (ou toque) nos gráficos para ver os valores exatos.

### Como funciona o scrollytelling

Cada capítulo é uma `<section class="scrolly">` com duas partes:

- **`.graphic`**: o gráfico, que fica fixo na tela (`position: sticky`);
- **`.steps`**: os blocos de texto, que rolam ao lado do gráfico.

Um `IntersectionObserver` em JavaScript percebe quando um bloco de texto chega ao meio da tela e chama o passo correspondente no objeto `CHAPTERS`. Cada passo devolve o título e a configuração do gráfico. No celular, o gráfico fica fixo no topo e o texto passa por cima.

Para adicionar um passo novo: crie um `<div class="step">` no HTML do capítulo e acrescente, na mesma posição, uma função na lista do capítulo dentro de `CHAPTERS`.

## Estrutura do repositório

```
claude_test/
├── index.html   # o site inteiro: HTML, CSS e JavaScript num só arquivo
├── README.md    # este arquivo
└── .nojekyll    # avisa ao GitHub Pages para publicar os arquivos como estão
```

O site não precisa de instalação nem de build. Ele carrega só duas coisas de fora:

- **Chart.js 4.4.1** (via jsDelivr), a biblioteca dos gráficos
- **Google Fonts** (Space Grotesk e Inter)

## Como publicar no GitHub Pages

1. Faça o merge do pull request na branch `main`.
2. No repositório, vá em **Settings → Pages**.
3. Em **Build and deployment → Source**, escolha **Deploy from a branch**.
4. Em **Branch**, selecione `main` e a pasta `/ (root)`, e clique em **Save**.
5. Espere um ou dois minutos. O endereço aparece no topo da página de configurações: `https://d-gianni.github.io/claude_test/`.

> O GitHub Pages é gratuito para repositórios públicos. Em repositórios privados, ele exige um plano pago.

## Como ver o site no seu computador

Baixe o `index.html` e abra o arquivo no navegador com um duplo clique. É preciso estar conectado à internet para carregar os gráficos e as fontes.

## Fontes dos dados

Todos os números foram consultados em **05/12/2026** diretamente nas bases oficiais:

- **[Comex Stat](https://comexstat.mdic.gov.br/)** (MDIC/Secex): valores FOB anuais e mensais, setores (ISIC), produtos (SH4), países e categorias econômicas (CGCE)
- **[Banco Central do Brasil — SGS](https://www3.bcb.gov.br/sgspub/)**: série 22707 (balança comercial, BPM6) e série 22701 (transações correntes)
- **[Release do MDIC de 06/01/2026](https://www.gov.br/mdic/pt-br/assuntos/noticias/2026/janeiro/exportacoes-brasileiras-alcancam-us-349-bi-em-2025-e-batem-recorde-historico)** sobre o resultado de 2025

### Cuidados ao interpretar

- **Revisões:** a Secex revisa os dados depois da divulgação. Por isso, os totais de 2025 no site (exportações de US$ 348,3 bi) diferem um pouco do release de janeiro (US$ 348,7 bi).
- **2026 é parcial** (janeiro a novembro).
- **Valores nominais** em dólares, sem correção pela inflação.
- **Valor unitário** = valor FOB ÷ peso líquido. É uma média, não um preço de mercado.
- **MDIC × Banco Central:** os dois órgãos usam metodologias diferentes (IMTS e BPM6), e o saldo comercial de cada um não coincide.

## Como atualizar os dados

Os dados ficam no começo do bloco `<script>` do `index.html`, em constantes com nomes claros (`ANOS`, `EXP`, `IMP`, `SETOR`, `MES`, `PV`, `PROD`, `PAIS`, `CGCE`). Para atualizar:

1. Abra o [Comex Stat → Dados Gerais](https://comexstat.mdic.gov.br/pt/geral).
2. Escolha o período, o fluxo (exportação ou importação) e o detalhamento (país, SH4, ISIC etc.).
3. Converta os valores para **US$ bilhões** e substitua os números na constante correspondente.
4. Atualize também os textos dos passos que citam números, os cartões da abertura e a data de consulta.
5. Faça um commit em uma nova branch e abra um pull request.

## Licença e uso

Projeto educacional. Os dados são públicos e pertencem aos órgãos de origem (MDIC/Secex e Banco Central do Brasil). Confira sempre as fontes oficiais para os números mais recentes.

---

Feito por **Daniel Gianni**.
