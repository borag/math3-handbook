---
title: "Özet"
source: content/T2-algebraic-number-theory/04-ramification/summary.md
source_hash: "3d33a506"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $K$'nin bir $L$ genişlemesi için, $e_if_i$'lerin $L$'nin $\mathfrak{p}$'nin üstündeki asalları üzerinden toplamı $[L : K]$'dir (@thm:ramk-fundamental).
- $p$, $a$'nın indeksini bölmüyorsa, $a$'nın minimal polinomunun $p$ modülündeki çarpanları, $p$'nin üstündeki asalları $e$ ve $f$'leriyle birlikte verir (@thm:ramk-kummer-dedekind). Dedekind ölçütü, $p$'nin indeksi bölüp bölmediğini aynı çarpanlardan belirler (@thm:ramk-criterion).
- $2$'nin, normu $2$ olan üç asala parçalandığı bir cisimde hiçbir tam sayının indeksi tek sayı değildir (@prop:ramk-no-power-basis).
- Bir $p$ asalı ancak ve ancak $p$, $d_K$'yi bölerse $K$'de dallanır (@thm:ramk-discriminant).
- Diferent, $\mathcal{O}_L$'nin iz için dualinin tersidir. $\operatorname{N}\mathfrak{D}_K = \lvert d_K \rvert$'dir (@thm:ramk-different-norm). $\mathfrak{P}$'nin üssü en az $e - 1$'dir ve ancak ve ancak kalan sınıfı karakteristiği $e$'yi bölmüyorsa $e - 1$'dir (@thm:ramk-different-exponent). Diferentler bir kulede çarpılır (@cor:ramk-tower).
- Bir Galois genişlemesinde grup, $\mathfrak{p}$'nin üstündeki asalları geçişli olarak permüte eder ve $efg = [L : K]$'dir (@thm:ramk-transitive). Ayrışma grubunun mertebesi $ef$, eylemsizlik grubunun mertebesi $e$'dir (@prop:ramk-decomposition).
- Dallanmamış bir $\mathfrak{P}$'nin, mertebesi $f$ olan bir Frobenius elemanı vardır (@def:ramk-frobenius). Bir polinomun kökleri üzerindeki devir uzunlukları, $p$ modülündeki çarpanların dereceleridir (@prop:ramk-cycles).
- $p \nmid n$ ile $\mathbb{Q}(\zeta_n)$'de Frobenius elemanı $\zeta_n \mapsto \zeta_n^p$'dir ve $f$, $p$'nin $n$ modülündeki mertebesidir (@thm:ramk-cyclotomic). $\mathbb{Q}(\sqrt{q^*})$ cismi üzerinde bu, karesel karşılıklılıktır (@thm:ramk-reciprocity).
- $K$'nin Galois kapanışı $\mathbb{Q}$ üzerinde değişmeli değilse, hangi asalların $K$'de tam parçalandığını hiçbir denklik belirlemez (@prop:ramk-no-congruence).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $e(\mathfrak{P}/\mathfrak{p})$, $f(\mathfrak{P}/\mathfrak{p})$ | $\mathfrak{P}$'nin $\mathfrak{p}$ üzerindeki dallanma indeksi ve kalan sınıfı derecesi | @sec:ramk-efg |
| $g$ | $\mathfrak{p}$'nin üstündeki asalların sayısı | @sec:ramk-efg |
| $\mathfrak{f}$ | bir düzenin kondüktörü | @sec:ramk-kummer-dedekind |
| $\mathcal{O}_L^{\vee}$ | $\mathcal{O}_L$'nin iz için duali | @sec:ramk-different |
| $\mathfrak{D}_{L/K}$, $\mathfrak{D}_K$ | $L$'nin $K$ üzerindeki ve $K$'nin $\mathbb{Q}$ üzerindeki diferenti | @sec:ramk-different |
| $D(\mathfrak{P})$, $I(\mathfrak{P})$ | $\mathfrak{P}$'nin ayrışma grubu ve eylemsizlik grubu | @sec:ramk-galois |
| $L^D$, $L^I$ | bu grupların sabit cisimleri | @sec:ramk-galois |
| $\operatorname{Frob}_{\mathfrak{P}}$ | $\mathfrak{P}$'nin Frobenius elemanı | @sec:ramk-frobenius |
| $\sigma_a$ | $\zeta_n \mapsto \zeta_n^a$ otomorfizması | @sec:ramk-frobenius |
| $q^*$ | $(-1)^{(q-1)/2}$ işaretiyle $q$ asalı | @sec:ramk-frobenius |
