---
title: Özet
source: content/T4-elliptic-curves/05-two-descent/summary.md
source_hash: "dc5326fd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $e_i$ tam sayı olmak üzere $y^2 = (x - e_1)(x - e_2)(x - e_3)$ eğrisi için iniş dönüşümü, $P$ noktasını $x - e_1$ ve $x - e_2$ sayılarının kareler modülündeki sınıflarına gönderir (@def:tdsc-descent-map). Bu dönüşüm, çekirdeği $2E(\mathbb{Q})$ olan bir homomorfizmadır (@thm:tdsc-descent-hom).
- Görüntüsü, köklerin farklarının karesiz bölenlerinden oluşan ikililer arasındadır (@thm:tdsc-image-finite) ve $2^{r+2}$ elemanı vardır (@thm:tdsc-rank-formula).
- Bir $(d_1, d_2)$ ikilisi, ancak ve ancak iki kuadriğin kesişimi olan 2-örtüsü rasyonel bir noktaya sahip ise görüntüdedir (@def:tdsc-covering, @prop:tdsc-covering-point). Bir arama noktaları bulur (@alg:tdsc-search).
- Gerçek ya da $p$-adik noktası olmayan bir örtünün rasyonel noktası yoktur (@def:tdsc-locally-soluble). $\mathbb{Q}_p$ içindeki kareler mod $p$, $p = 2$ için ise mod 8 okunur (@prop:tdsc-local-test) ve @alg:tdsc-grid bütün testleri çalıştırır.
- $y^2 = x^3 - n^2x$ eğrisinde iniş, $n = 1, 2, 3$ için rank 0, $n = 5, 6, 7$ için rank 1 verir (@prop:tdsc-x3-minus-x, @prop:tdsc-n2-n3, @prop:tdsc-n6, @alg:tdsc-rank).
- Mertebesi 2 olan bir rasyonel nokta varsa, 2-izojeni ile iniş, @prop:mord-alpha-hom içindeki $\alpha$ ve $\bar{\alpha}$ dönüşümlerini, @prop:mord-index-formula indeks formülünü ve örtüler yerine dördüncü dereceden denklemleri kullanır. $y^2 = x^3 + 3x$ için $r = 1$, $y^2 = x^3 + px$ için $r \leq 2$ verir.
- Selmer grubu, yerel çözülebilir örtülerin kümesidir (@def:tdsc-selmer). Bu grubun $\delta$ dönüşümünün görüntüsüne göre bölüm grubu Ш$[2]$ grubudur (@def:tdsc-sha) ve $|S^{(2)}(E/\mathbb{Q})|$ sayısı, Ш$[2]$ grubunun mertebesinin $2^{r+2}$ katıdır (@thm:tdsc-selmer-sequence). $n = 17$ için Ш$[2]$ grubunun mertebesi 4'tür.
- Selmer kübiği $3x^3 + 4y^3 + 5z^3 = 0$, her yerde yerel olarak noktalara sahiptir ama $\mathbb{Q}$ üzerinde hiç noktası yoktur (@prop:tdsc-selmer-cubic). Rankı genel olarak hesaplayan bir algoritma bilinmiyor.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\delta(P)$ | mertebesi 2 olan üç rasyonel noktalı bir eğri için, $E(\mathbb{Q})$ grubundan, rasyonel sayıların kareler modülündeki sınıflarının ikililerine giden iniş dönüşümü | @sec:tdsc-map |
| $C_{d_1, d_2}$ | bir eliptik eğrinin $C_{d_1, d_2}$ 2-örtüsü, projektif 3-uzayda iki kuadriğin kesişimi | @sec:tdsc-candidates |
| $S^{(2)}(E/\mathbb{Q})$ | bir eliptik eğrinin 2-Selmer grubu $S^{(2)}(E/\mathbb{Q})$, 2-örtüsü $\mathbb{R}$ üzerinde ve her $\mathbb{Q}_p$ üzerinde noktalara sahip olan ikililer | @sec:tdsc-selmer |
