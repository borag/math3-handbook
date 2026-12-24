---
title: Özet
source: content/G1-topology/04-connected-spaces/summary.md
source_hash: "59be003c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Ayrık ve boş olmayan hiçbir iki açık küme onu ayırmıyorsa bir uzay bağlantılıdır (@def:tcon-connected). Denk olarak, uzayın tek açık-kapalı kümeleri $\varnothing$ ve uzayın kendisidir ve $\{ 0, 1 \}$'e giden her sürekli dönüşüm sabittir (@prop:tcon-clopen).
- Sürekli dönüşümler bağlantılı kümeleri bağlantılı kümelere gönderir (@thm:tcon-image). Ortak bir noktası olan ya da bir zincir oluşturan bağlantılı kümelerin birleşimi bağlantılıdır (@thm:tcon-union). Bağlantılı bir küme ile kapanışı arasında kalan her küme bağlantılıdır (@thm:tcon-closure). Bağlantılı uzayların bölüm uzayları bağlantılıdır.
- Bağlantılı uzayların her çarpımı, çarpım topolojisinde bağlantılıdır (@thm:tcon-products). Kutu topolojisinde $\mathbb{R}^\omega$ uzayı bağlantılı değildir (@prop:tcon-box).
- Bileşenler, en büyük bağlantılı kümelerdir (@def:tcon-component). Bileşenler kapalıdır ve uzayı bölüntüler (@prop:tcon-components-partition). Yarı bileşenler, açık-kapalı kümelerin kesişimleridir (@def:tcon-quasi-component). Her bileşen bir yarı bileşenin içinde yer alır ve bazen bu, bir öz alt küme olur (@prop:tcon-quasi).
- Yol bağlantılı bir uzay bağlantılıdır (@def:tcon-path-connected, @thm:tcon-paths). Yol bileşenleri, “$x$ ile $y$'yi bir yol birleştirir” bağıntısının sınıflarıdır (@def:tcon-path-component). Tarak uzayı yol bağlantılıdır, delinmiş tarak uzayı ise bağlantılıdır ama yol bağlantılı değildir (@prop:tcon-comb).
- Yerel bağlantılılık ve yerel yol bağlantılılık, her noktanın çevresinde küçük bağlantılı açık kümeler ister (@def:tcon-locally-connected, @def:tcon-locally-path-connected). Böyle bir uzayda açık kümelerin bileşenleri açıktır. Yerel yol bağlantılı bir uzayda ise bu bileşenler yol bileşenleriyle aynıdır (@thm:tcon-open-path-connected).
- Kesim noktaları ve noktalar çıkarıldıktan sonra kalan bileşenler, uzayları birbirinden ayırır. $\mathbb{R}$'nin boş olmayan hiçbir açık kümesi, $n \ge 2$ olmak üzere $\mathbb{R}^n$'nin bir açık kümesine homeomorf değildir (@prop:tcon-r-r2).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $C(x)$ | $x$'in bileşeni | @sec:tcon-components |
| $Q(x)$ | $x$'in yarı bileşeni | @sec:tcon-components |
| $x \simeq y$ | $x$ ile $y$'yi bir yol birleştirir | @sec:tcon-paths |
