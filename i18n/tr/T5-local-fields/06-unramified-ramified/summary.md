---
title: "Özet"
source: content/T5-local-fields/06-unramified-ramified/summary.md
source_hash: "79154164"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $K$ ayrık bir değerlemeyle tam olsun. $K$'nin dallanmamış genişlemeleri, aynı homomorfizmalarla, kalan sınıfı cisminin sonlu ayrılabilir genişlemelerine karşılık gelir (@thm:lunr-unramified).
- Bir yerel cismin her $n$ derecesinden yalnız bir $K_n$ dallanmamış genişlemesi vardır. Onu, mertebesi $q^n - 1$ olan birim kökler üretir ve grubu, üreteci Frobenius otomorfizması olan devirli bir gruptur (@cor:lunr-each-degree). $K$'nin her birimi $K_n$'den bir normdur (@prop:lunr-norm-units).
- Kalan sınıfı cismi genişlemesi ayrılabilir olan sonlu bir genişlemenin en büyük bir $L_0$ dallanmamış parçası vardır ve $L/L_0$ tam dallanır (@cor:lunr-inertia-field). Bütün dallanmamış genişlemelerin birleşimi olan $K^{ur}$'nin kalan sınıfı cismi, $k$'nin ayrılabilir kapanışıdır (@thm:lunr-maximal).
- Tam dallanan genişlemeler, bir Eisenstein polinomunun bir $\Pi$ köküyle $K(\Pi)$ cisimleridir ve $\mathcal{O}_L = \mathcal{O}_K[\Pi]$'dir (@thm:lunr-eisenstein).
- $e$ derecesi $k$'nin karakteristiğine bölünmeyen, tam dallanan bir genişleme, bir $\pi$ yerel üreteci için $K(\sqrt[e]{\pi})$'dir (@thm:lunr-tame). Bir yerel cisim üzerinde uysal bir Galois grubunun, $\varphi\tau\varphi^{-1} = \tau^q$ olan iki üreteci vardır (@prop:lunr-tame-group).
- Karakteristiği $n$'yi bölmeyen bir $K$ yerel cisminin $\bar K$'de $n$ dereceli yalnızca sonlu sayıda genişlemesi vardır (@thm:lunr-finitely-many). Serre kütle formülü, $q^{-(d(L) - n + 1)}$'in tam dallananlar üzerinden toplamını verir: bu toplam $n$'dir (@thm:lunr-mass).
- $\mathbb{Q}_p(\zeta_{p^n})$ cismi, yerel üreteci $1 - \zeta_{p^n}$ olmak üzere, $p^{n - 1}(p - 1)$ dereceli tam dallanan bir genişlemedir (@thm:lunr-cyclotomic). Mertebesi $p$ ile aralarında asal olan bir birim kök dallanmamış bir genişleme üretir (@cor:lunr-cyclotomic).
- Dallanmamış bir adımla ve bir Eisenstein adımıyla $\mathbb{Q}_p$'nin her sonlu genişlemesinde hesap yapabiliriz (@alg:lunr-arithmetic). Kütle formülü, bir cisim listesinin tam olduğunu gösterir (@ex:lunr-cubic-three).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $K_n$ | bir $K$ yerel cisminin $n$ dereceli dallanmamış genişlemesi | @sec:lunr-local |
| $K^{ur}$ | $K$'nin maksimal dallanmamış genişlemesi | @sec:lunr-maximal |
| $L_0$ | $K$'nin $L$'deki en büyük dallanmamış genişlemesi | @sec:lunr-maximal |
| $d(L)$ | $L$'nin bir yerel üretecinin Eisenstein polinomunun diskriminantının değerlemesi | @sec:lunr-finite |
