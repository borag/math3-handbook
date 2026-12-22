---
title: "Özet"
source: content/A7-commutative-algebra/10-valuations-dedekind/summary.md
source_hash: "a6752791"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $K$'nin bir $V$ değerleme halkası, sıfırdan farklı her $\alpha \in K$ için $\alpha$'yı ya da $\alpha^{-1}$'i içerir. Yereldir ve tam kapalıdır, sonlu üreteçli idealleri esastır (@prop:dede-valuation-local). Değerleme halkaları ile değerlemeler birbirini belirler (@prop:dede-value-group).
- Bir cismin her yerel alt halkasına, cismin bir değerleme halkası baskındır (@thm:dede-existence). Demek ki bir halkanın bir cisim içindeki tam kapanışı değerleme halkalarının bir kesişimidir (@cor:dede-intersection).
- Boyutu $1$ olan bir yerel Noether bölgesi için şunlar denktir: bir DVR'dir, tam kapalıdır, maksimal ideali esastır, sıfırdan farklı idealleri maksimal idealin kuvvetleridir (@thm:dede-dvr). Bir cisim bir değerleme halkasıdır ve DVR değildir.
- Bir Dedekind bölgesi, boyutu en çok $1$ olan, tam kapalı bir Noether bölgesidir. Bir Noether bölgesi için bu, sıfırdan farklı her asaldaki yerelleştirmenin bir DVR olması demektir (@prop:dede-local). Cisimler içeridedir.
- Bir Dedekind bölgesinin sonlu ayrılabilir bir genişleme içindeki tam kapanışı bir Dedekind bölgesidir (@prop:dede-closure). Demek ki tam sayılar halkaları Dedekind bölgesidir.
- Bir tamlık bölgesi ancak ve ancak sıfırdan farklı kesirli idealleri tersinir ise Dedekind bölgesidir (@thm:dede-invertible). O zaman bunlar bir grup oluşturur ve her biri, üsleri $v_{\mathfrak{p}}(I)$ olan asal kuvvetlerinin bir çarpımıdır (@thm:dede-factorization).
- Sonlu sayıda asalda kalan sınıfları ve değerlemeler önceden verilebilir (@prop:dede-crt). Her idealin iki üreteci vardır ve birincisi sıfırdan farklı herhangi bir eleman olabilir (@prop:dede-two-generators).
- Sınıf grubu, sıfırdan farklı kesirli ideallerin grubunun esas olanlara göre bölüm grubudur. Tam olarak esas ideal bölgeleri için aşikârdır (@prop:dede-class-trivial). $\mathbb{Z}[\sqrt{-5}]$ için mertebesi $2$'dir (@prop:dede-class-z-sqrt-5).
- Bir $R$ Dedekind bölgesi üzerindeki sonlu üreteçli burulmasız bir $M \ne 0$ modülü projektiftir ve $R^{n-1} \oplus J$'ye izomorftur. Onu $n$ rankı ve $J$'nin sınıfı belirler (@thm:dede-steinitz).

## Semboller

| Sembol | Anlamı | Kısım |
| --- | --- | --- |
| $N(\alpha)$ | $\mathbb{Z}[\sqrt d]$'nin bir $\alpha = a + b\sqrt d$ elemanının $a^2 - db^2$ normu | @sec:dede-opening |
| $v(\alpha)$ | bir $v$ değerlemesi altında $\alpha$'nın değeri; $v(0) = \infty$ | @sec:dede-valuation |
| $v_{\mathfrak{p}}(I)$ | sıfırdan farklı bir $\mathfrak{p}$ asalının $I$ içindeki üssü ve $v_{\mathfrak{p}}(\alpha) = v_{\mathfrak{p}}(\alpha A)$ | @sec:dede-dedekind, @sec:dede-fractional |
| $[a, b, c]$ | $\mathbb{Z}[\sqrt d]$'nin bir idealinin Hermite biçimi, tabanı $a$, $b + c\sqrt d$ olan kafes | @sec:dede-fractional |
| $I^{-1}$ | sıfırdan farklı bir kesirli idealin $\{\beta \in K : \beta I \subseteq A\}$ tersi | @sec:dede-fractional |
| $\operatorname{Cl}(A)$ | bir Dedekind bölgesinin ideal sınıf grubu | @sec:dede-class-group |
| $[I]$ | sıfırdan farklı bir $I$ kesirli idealinin $\operatorname{Cl}(A)$ içindeki sınıfı | @sec:dede-class-group |
| $N(I)$ | sıfırdan farklı bir idealin normu, $A/I$'nın elemanlarının sayısı | @sec:dede-class-group |
| $T(M)$ | $M$'nin burulma alt modülü | @sec:dede-modules |
