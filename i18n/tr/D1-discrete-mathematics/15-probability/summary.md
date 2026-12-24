---
title: Özet
source: content/D1-discrete-mathematics/15-probability/summary.md
source_hash: "96272313"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Sonlu bir olasılık uzayı, toplamı 1 olan $p(\omega) \ge 0$ ağırlıklarına sahip sonlu bir $\Omega$ kümesidir (@def:finite-probability-space). Olay, bir $A$ alt kümesidir ve $\mathbb{P}(A)$ onun ağırlıklarının toplamıdır (@def:event). Düzgün uzayda $\mathbb{P}(A) = \lvert A \rvert / \lvert \Omega \rvert$ olur.
- Tümleyenler, birleşimler ve birleşim sınırı için kurallar, sonlu toplamların toplamsallığından çıkar (@prop:dp-rules).
- Koşullu olasılık $\mathbb{P}(A \mid B) = \mathbb{P}(A \cap B)/\mathbb{P}(B)$ ile verilir (@def:conditional-probability-finite). Toplam olasılık kuralı (@thm:total-probability-finite) ve Bayes kuralı (@thm:bayes-finite) ondan çıkar.
- Kesişimlerinin olasılıkları çarpım olan olaylar bağımsızdır (@def:independent-events). Bir çarpım uzayının farklı koordinatlarıyla ilgili olaylar bağımsızdır (@prop:dp-product-independent).
- Bir rastgele değişken, $\Omega$ üzerinde bir fonksiyondur (@def:random-variable-finite). Beklenen değeri, değerlerinin ağırlıklı toplamıdır (@def:expectation-finite). Beklenen değer bütün rastgele değişkenler için doğrusaldır (@thm:linearity-expectation-finite). Bir olayın gösterge değişkeninin beklenen değeri $\mathbb{P}(A)$ olur (@def:indicator-variable).
- Varyans, ortalamadan uzaklığın karesinin ortalamasıdır (@def:variance-finite). Bağımsız rastgele değişkenlerde varyanslar toplanır (@prop:dp-variance-rules). Chebyshev eşitsizliği $\mathbb{P}(\lvert X - \mu \rvert \ge t)$ değerini $\operatorname{Var}(X)/t^2$ ile sınırlar (@thm:chebyshev-finite).
- $n$ bağımsız denemedeki başarı sayısının dağılımı binom dağılımıdır; ortalaması $nq$, varyansı $nq(1 - q)$'dur (@prop:dp-binomial). Bir başarı için bekleme süresinin ortalaması $1/q$'dur.
- $N$ eş olasılıklı doğum günüyle, ortak bir doğum günü yaklaşık $\sqrt{N}$ kişiden sonra olası hâle gelir. $N = 365$ için bu sayı 23'tür (@prop:birthday). Kupon toplayıcının ortalama $n H_n$ çekilişe ihtiyacı vardır (@prop:coupon-collector).
- Olasılıksal yöntem: bir rastgele değişken ortalamasına eşit ya da ondan büyük bir değer alır ve ortalaması 1'den küçük olan bir sayım bazen 0 olur (@prop:dp-first-moment). Bu yüzden her çizgenin ayrıtlarının yarısını içeren bir kesimi vardır (@prop:large-cut) ve $2^{k/2}$ köşeli, $k$ büyüklüğünde ne kliği ne de bağımsız kümesi olan bir çizge vardır (@prop:dp-random-graph).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Omega$ | örnek uzay, bütün sonuçların kümesi | @sec:finite-spaces |
| $\mathbb{P}(A)$ | $A$ olayının olasılığı, sonuçlarının ağırlıklarının toplamı; çubukla yazılan $\mathbb{P}(A \mid B)$, $B$ verildiğinde $A$'nın koşullu olasılığıdır | @sec:finite-spaces |
| $\chi_{A}$ | bir alt kümenin gösterge fonksiyonu, alt kümede 1, dışında 0 değerini alır | @sec:expectation-finite |
| $\mathbb{E}[X]$ | $X$ rastgele değişkeninin beklenen değeri | @sec:expectation-finite |
| $\operatorname{Var}(X)$ | $X$ rastgele değişkeninin varyansı | @sec:variance-chebyshev |
| $H_{n}$ | $n$'inci harmonik sayı $1 + 1/2 + \dots + 1/n$ | @sec:birthdays-coupons |
