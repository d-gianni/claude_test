# Radar do Comércio Brasileiro 🇧🇷

Site de uma página sobre as **exportações, importações e a balança comercial do Brasil**, com gráficos interativos feitos a partir de dados oficiais do MDIC/Secex (Comex Stat) e do Banco Central do Brasil.

Este é o meu primeiro repositório no GitHub, criado para aprender como a plataforma funciona: repositórios, branches, pull requests e GitHub Pages.

🔗 **Site publicado:** https://d-gianni.github.io/claude_test/ (funciona depois de ativar o GitHub Pages; veja abaixo)

---

## O que o site mostra

| Seção | Gráfico interativo |
| --- | --- |
| **Panorama** | Números de 2025 e do acumulado de 2026 |
| **Histórico** | Exportações, importações, saldo e corrente de comércio de 2015 a 2025 |
| | Composição das exportações por setor (ISIC), em US$ ou em % do total |
| | Comparação mês a mês entre 2025 e 2026, com saldo acumulado |
| **Preço × volume** | Volume embarcado e valor unitário (US$/t) de petróleo, minério de ferro, soja e café |
| | Decomposição da variação de 2025 em efeito preço e efeito volume |
| | Os 15 principais produtos exportados (SH4) em 2025 e 2024 |
| **Parceiros** | Fluxos, saldo bilateral e variação das exportações por país |
| **Importações** | Importações por grande categoria econômica (CGCE) |
| **Método** | Diferença entre o saldo do MDIC (IMTS) e o do Banco Central (BPM6), mais notas de verificação |

O público-alvo são estudantes de economia de nível intermediário a avançado.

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
4. Atualize também os textos que citam números (cartões do Panorama e caixas 💡) e a data de consulta.
5. Faça um commit em uma nova branch e abra um pull request.

## Licença e uso

Projeto educacional. Os dados são públicos e pertencem aos órgãos de origem (MDIC/Secex e Banco Central do Brasil). Confira sempre as fontes oficiais para os números mais recentes.

---

Feito por **Daniel Gianni**.
