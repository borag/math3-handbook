---
title: Özet
source: content/T1-elementary-number-theory/12-olympiad-methods/summary.md
source_hash: "77e0f54b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $p \mid a^n - 1$ ise $a$'nın $p$ modülündeki mertebesi hem $n$'yi hem $p - 1$'i böler (@prop:oly-order-divides). $n$'nin en küçük asal çarpanıyla birlikte bu, $n \mid 2^n - 1$ koşulunun yalnızca $n = 1$ için sağlandığını gösterir (@prop:oly-n-divides-2n).
- $p \mid a - b$ ve $p \nmid ab$ olan ve tek sayı olan her $p$ asalı için $v_p(a^n - b^n) = v_p(a - b) + v_p(n)$ olur (@thm:oly-lte). $p = 2$ ve çift $n$ için $v_2(a + b) - 1$ terimi eklenir (@thm:oly-lte-two).
- Vieta atlaması, bir ikinci dereceden denklemin bir kökünü öbür kökle değiştirir ve küçük bir çözüme iner (@def:oly-vieta-jump). Bu yöntem, $(x^2 + y^2)/(xy + 1)$ bir tam sayı olduğunda onun bir kare olduğunu ispatlar (@prop:oly-imo1988) ve $(1, 1, 1)$ üçlüsünden bütün Markov üçlülerini oluşturur (@thm:oly-markov-tree).
- $a^n - b^n$ sayısının, kendinden önceki hiçbir $a^k - b^k$ sayısını bölmeyen bir asal çarpanı vardır. İstisnalar $2^6 - 1$ ile $a + b$'nin 2'nin bir kuvveti olduğu $n = 2$ durumudur (@thm:oly-zsigmondy). $\Phi_n(a)$ sayısının ilkel olmayan asal çarpanları yalnızca $n$'nin en büyük asal çarpanıdır ve bu çarpan birinci kuvvettedir (@prop:oly-zsigmondy-weak).
- İyi seçilmiş bir modül, kuvvetlerin az sayıda değer almasını sağlar: 8 modülünde kareler, 16 modülünde dördüncü kuvvetler, 7 ve 9 modülünde küpler (@prop:oly-cubes-mod-9). Bir denklik, çözümü olan bir denklemi dışlayamaz. O zaman ispatı çarpanlara ayırma ve büyüklük karşılaştırması tamamlar.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Phi_n(x)$ | $n$. siklotomik polinom | @sec:oly-zsigmondy |
