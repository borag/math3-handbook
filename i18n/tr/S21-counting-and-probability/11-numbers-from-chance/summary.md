---
title: Özet
source: content/S21-counting-and-probability/11-numbers-from-chance/summary.md
source_hash: "49138d61"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. Bir $X$ rastgele değişkeni, bir örnek uzayın her $\omega$ çıktısına bir $X(\omega)$ sayısı veren bir kuraldır. Bu sabit bir fonksiyondur; yalnızca çıktı rastgeledir. Her değer bir $X = x$ olayı verir: $X(\omega) = x$ olan çıktıların kümesi.
2. $X$'in olasılık dağılımı, değerlerinin $P(X = x)$ olasılıklarıyla birlikte listesidir. Olasılıklar en az 0'dır ve toplamları 1'dir. Farklı rastgele değişkenlerin dağılımı aynı olabilir.
3. $X$'in beklenen değeri $E(X) = \sum_i x_i P(X = x_i)$ ifadesidir ve sütun grafiğinin denge noktasıdır. Aynı değer, çıktılar üzerinden alınan $\sum_\omega X(\omega)\, p(\omega)$ toplamıdır. $X$'in bir değeri olmak zorunda değildir.
4. $E(aX + b) = aE(X) + b$ olur, ama genel olarak $E(X^2) \ne E(X)^2$ ve $E(XY) \ne E(X)E(Y)$ olur.
5. Beklenen değerin doğrusallığı: Aynı örnek uzaydaki bütün rastgele değişkenler için, hiçbir koşul olmadan, $E(X + Y) = E(X) + E(Y)$ olur.
6. $I_A$ gösterge değişkeni, $A$ olunca 1, olmayınca 0 değerini alır ve $E(I_A) = P(A)$ olur. Olayların sayısı göstergelerin toplamıdır, bu yüzden ortalaması olayların olasılıklarının toplamıdır.
7. $n$ kartın $n$ sahibine rastgele dağıtılmasında, kendi kartını alan sahiplerin beklenen sayısı her $n$ için 1'dir.
8. $\operatorname{Var}(X) = E\big((X - E(X))^2\big) = E(X^2) - E(X)^2$ varyansı ve $\sigma = \sqrt{\operatorname{Var}(X)}$ standart sapması, $X$'in ortalaması çevresindeki yayılımını ölçer. $\operatorname{Var}(aX + b) = a^2 \operatorname{Var}(X)$ olur ve $p = P(A)$ için $\operatorname{Var}(I_A) = p(1 - p)$ olur.
9. Bağımsız rastgele değişkenler için $E(XY) = E(X)E(Y)$ ve $\operatorname{Var}(X + Y) = \operatorname{Var}(X) + \operatorname{Var}(Y)$ olur. Bağımsızlık yoksa varyans kuralı bozulabilir: $\operatorname{Var}(X + X) = 4\operatorname{Var}(X)$.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $P(.)$ | bir olayın olasılığı, örneğin $P(X = 2)$ | @sec:rvr-numbers |
| $E(.)$ | bir rastgele değişkenin beklenen değeri | @sec:rvr-expected |
| $\operatorname{Var}(.)$ | bir rastgele değişkenin varyansı | @sec:rvr-spread |
| $\sigma$ | bir rastgele değişkenin standart sapması | @sec:rvr-spread |
