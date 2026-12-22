---
title: "Özet"
source: content/T2-algebraic-number-theory/06-class-group/summary.md
source_hash: "7423b58a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\operatorname{Cl}(K)$'nin her sınıfı, $\mathcal{O}_K$'nin normu en çok $M_K$ Minkowski sınırı olan bir idealini içerir. Demek ki sınıf grubu sonludur ve $h_K$ mertebesi sınıf sayısıdır (@thm:fcls-finite).
- Bir $c$ sınıfında küçük bir ideal bulmak için, $c^{-1}$ sınıfının bir $\mathfrak{a}$ idealinin küçük bir $\alpha$ elemanını alın. $(\alpha) = \mathfrak{a}\mathfrak{c}$ olan $\mathfrak{c}$ ideali $c$'dedir.
- Normu en çok $M_K$ olan asalların sınıfları sınıf grubunu üretir ve $K^\times$'in, ideali bu asalların bir çarpımı olan her elemanı bir bağıntı verir (@prop:fcls-generators).
- Elle yapılan bir hesabın iki yarısı vardır. Normu küçük elemanlar bağıntıları verir ve çözümü olmayan bir norm denklemi bir idealin esas olmadığını gösterir (@sec:fcls-by-hand).
- Bağıntılardan oluşan bir matrisin Smith biçimi, $\operatorname{Cl}(K)$'nin üzerine giden bir grup verir. Bir arama $h_K$ için yalnızca bir üst sınır ispatlar. Cevap, gruptaki mertebesi asal olan hiçbir eleman bir esas ideal vermediğinde doğrudur (@prop:fcls-search).
- Bir gerçek kuadratik cisimde bir $\varepsilon > 1$ birimi bir üretecin büyüklüğünü sınırlar, dolayısıyla bir idealin esas olup olmadığını sonlu bir test belirler (@lem:fcls-real-generator).
- $d > 1$ karesiz, $d \not\equiv 3 \pmod 4$ ve $K = \mathbb{Q}(\sqrt{-d})$ için $3 \nmid h_K$ olsun. O zaman $x^2 + d = y^3$'ün yalnızca $d = 3a^2 \pm 1$ için tam sayı çözümleri vardır; bunlar $y = a^2 + d$ ve $x = \pm a(a^2 - 3d)$'dir (@thm:fcls-cubes).
- $S$'deki asalların sınıfları $\operatorname{Cl}(K)$'yi üretiyorsa S-tam sayılar halkası $\mathcal{O}_{K,S}$ bir esas ideal bölgesidir (@prop:fcls-s-integers).
- $K$'nin bütün idealleri, derecesi en çok $h_K$ olan tek bir genişlemede esas olur (@cor:fcls-all-principal).
- Hurwitz lemması zayıf bir kalanlı bölmedir: $1 \leq t \leq T$ olan bir $ta$ katının $b$ modülünde küçük bir kalanı vardır. Sonluluğun, hacim kullanmayan ikinci bir ispatını verir (@lem:fcls-hurwitz, @prop:fcls-divisors).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $M_K$ | $K$'nin Minkowski sınırı (Bölüm 5) | @sec:fcls-finite |
| $h_K$ | $K$'nin sınıf sayısı, yani $\operatorname{Cl}(K)$'nin mertebesi | @sec:fcls-finite |
| $\Lambda$ | seçilen üreteçler arasındaki bütün bağıntıların grubu | @sec:fcls-machine |
| $S$ | $K$'nin sıfırdan farklı asallarının sonlu bir kümesi | @sec:fcls-s-integers |
| $\mathcal{O}_{K,S}$ | $K$'nin S-tam sayılar halkası | @sec:fcls-s-integers |
| $T$ | Hurwitz lemmasındaki katların sayısı | @sec:fcls-second-proof |
