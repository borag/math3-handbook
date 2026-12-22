---
title: "Özet"
source: content/G7-algebraic-varieties/05-tangent-spaces-of-varieties/summary.md
source_hash: "189b9aaf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $T_pX$ teğet uzayı, $I(X)$'teki denklemlerin $p$'deki bütün doğrusal kısımlarının sıfıra götürdüğü vektörlerin kümesidir (@def:tspc-tangent). Yalnızca sıfır kümesi $X$ olan polinomlar yetmez (@pit:tspc-generators).
- $T_pX$, $\mathfrak{m}_p/\mathfrak{m}_p^2$'nin dual uzayıdır ve $p$'deki türetmelerin uzayıdır, dolayısıyla bir gömmeye bağlı değildir (@thm:tspc-cotangent). Her zaman $\dim T_pX \ge \dim_p X$ olur.
- Bir morfizmanın, Jacobi matrisiyle verilen ve zincir kuralını sağlayan bir $d_p\varphi$ diferansiyeli vardır (@prop:tspc-chain). Bir lifin teğet uzayı onun çekirdeğinin içindedir ve daha küçük olabilir (@prop:tspc-fibre).
- $\dim T_pX = \dim_p X$ ise nokta pürüzsüzdür. O zaman yalnız bir bileşen üzerindedir (@prop:tspc-one-component). Pürüzsüz noktalar, her karakteristikte, açık ve yoğun bir kümedir (@thm:tspc-smooth-dense).
- Pürüzsüz bir noktada $r$ yerel parametre her fonksiyon için bir Taylor serisi verir (@prop:tspc-power-series). Transversal bir kesişim pürüzsüzdür ve boyutu beklenen boyuttur (@prop:tspc-transversal).
- $\mathbb{P}^n$ içinde formların türevleri projektif teğet uzayı tanımlar (@def:tspc-projective). Karakteristik dereceyi bölüyorsa türevlerin bir ortak sıfırı hiperyüzeyin üzerinde olmayabilir (@pit:tspc-euler).
- Pürüzsüz bir projektif varyetenin genel bir hiperdüzlem kesiti pürüzsüzdür (@thm:tspc-bertini). Derecesi $d \ge 2$ olan tekil formlar, bütün formların uzayında bir hiperyüzeydir (@prop:tspc-general-hypersurface).
- Karakteristik $2$ değilse, matrisi $A$ olan koniğin dualinin matrisi $A^{-1}$'dir (@prop:tspc-dual-conic). Karakteristik $2$'de pürüzsüz bir koniğin bütün teğet doğruları tek bir noktadan geçer.
- Karakteristik $0$'da, pürüzsüz bir varyeteden çıkan baskın bir morfizmanın genel lifi pürüzsüzdür (@thm:tspc-generic-smooth). Karakteristik $p$'de bu yanlıştır (@ex:tspc-cusp-family).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $T_pX$ | $X$'in $p$'deki teğet uzayı | @sec:tspc-tangent |
| $\dim_p X$ | $X$'in $p$'den geçen bileşenlerinin boyutlarının en büyüğü | @sec:tspc-tangent |
| $d_p\varphi$ | $\varphi$ morfizmasının $p$'deki diferansiyeli | @sec:tspc-differential |
| $\operatorname{Sing} X$ | $X$'in tekil noktalarının kümesi | @sec:tspc-smooth |
| $T(f)$ | $f$ fonksiyonunun yerel parametrelere göre Taylor serisi | @sec:tspc-parameters |
| $\mathbb{T}_pX$ | $X \subseteq \mathbb{P}^n$'nin $p$'deki projektif teğet uzayı | @sec:tspc-bertini |
| $\check{\mathbb{P}}^n$ | dual projektif uzay, $\mathbb{P}^n$'nin hiperdüzlemlerinin uzayı | @sec:tspc-bertini |
| $X^*$ | $X$'in dual varyetesi | @sec:tspc-dual |
