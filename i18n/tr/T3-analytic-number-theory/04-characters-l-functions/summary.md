---
title: "Özet"
source: content/T3-analytic-number-theory/04-characters-l-functions/summary.md
source_hash: "35e1542e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $q$ modülünde $\varphi(q)$ karakter vardır ve bunlar bir grup oluşturur (@thm:anch-count). Ortogonallik bağıntıları tek bir kalan sınıfını seçer (@thm:anch-orthogonality).
- Her karakteri tek bir $\chi^*$ [[primitive-dirichlet-character|ilkel karakteri]] indükler. Bunun modülü kondüktördür (@thm:anch-primitive). İndüklenmiş bir karakterin L-fonksiyonu, $\chi^*$'ınkinin $p \mid q$'lardaki Euler çarpanları olmadan alınmışıdır (@eq:anch-l-induced).
- Modülü $1$'den büyük olan gerçek ilkel karakterler, her $D$ temel diskriminantı için bir tane olmak üzere, $\chi_D$'lerdir (@thm:anch-real-characters).
- İlkel bir karakter için bütün $a$'larda $\sum_n \chi(n) e(\frac{an}{q}) = \bar\chi(a) g(\chi)$ ve $|g(\chi)| = \sqrt q$'dur (@thm:anch-gauss-sum). $\chi_D$ için bu, $\sqrt D$ ya da $i \sqrt{|D|}$'dir (@cor:anch-real-gauss).
- $\chi \neq \chi_0$ için $\chi(n)$'nin bir aralık üzerinden toplamı mutlak değerce $2 \sqrt q \log q$'dan küçüktür (@thm:anch-polya-vinogradov).
- $\chi \neq \chi_0$ için $L(s, \chi)$ tam fonksiyondur ve $\varphi(q)$ Hurwitz zeta fonksiyonunun bir doğrusal bileşimidir (@prop:anch-continuation). $\sigma = 1$ yakınında $L$, $O(\mathcal{L})$'dir ve $L'$, $O(\mathcal{L}^2)$'dir (@prop:anch-near-one).
- İlkel $\chi$ için $|W(\chi)| = 1$ ile $\xi(s, \chi) = W(\chi) \, \xi(1 - s, \bar\chi)$'dir (@thm:anch-functional-equation) ve $W(\chi_D) = 1$'dir (@cor:anch-real-root-number). Kritik şeritteki sıfırlar kritik doğruya göre simetriktir (@prop:anch-zeros). $q > 1$ için $\xi(s, \chi)$ bunlar üzerinden bir çarpımdır ve $\operatorname{Re} B(\chi) = -\sum_\rho \operatorname{Re} \frac1\rho$'dur (@thm:anch-product). Demek ki $\frac{L'}{L}$'nin gerçek kısmı $B(\chi)$'yi içermez (@cor:anch-log-derivative).
- Kritik doğru üzerinde, ilkel $\chi$ için $L(s, \chi) = O_\varepsilon((q (|t| + 2))^{1/4 + \varepsilon})$'dur (@prop:anch-convexity).

## Semboller

| Sembol | Anlam | Kısım |
|---|---|---|
| $\chi_0$ | $q$ modülündeki esas karakter | 4.2 |
| $\chi^*$, $f$ | $\chi$'yi indükleyen ilkel karakter ve onun modülü, yani kondüktör | 4.3 |
| $\varphi^*(q)$ | $q$ modülündeki ilkel karakterlerin sayısı | 4.3 |
| $\chi_D$ | $D$ diskriminantının gerçek ilkel karakteri | 4.4 |
| $g(\chi)$ | $\chi$'nin Gauss toplamı | 4.5 |
| $L(s, \chi)$ | $\chi$'nin L-fonksiyonu | 4.6 |
| $\zeta(s, a)$ | Hurwitz zeta fonksiyonu | 4.6 |
| $\mathcal{L}$ | $\log(q (\lvert t \rvert + 2))$ | 4.6 |
| $a$ | çift karakter için $0$, tek karakter için $1$ | 4.7 |
| $W(\chi)$ | $\chi$'nin kök sayısı | 4.7 |
| $\theta(t, \chi)$ | $\chi$'nin teta fonksiyonu | 4.7 |
| $\xi(s, \chi)$ | tamamlanmış L-fonksiyonu | 4.7 |
| $B(\chi)$ | çarpımdaki sabit | 4.8 |
| $Z(t, \chi)$ | $\chi$'nin Hardy fonksiyonu | 4.9 |
