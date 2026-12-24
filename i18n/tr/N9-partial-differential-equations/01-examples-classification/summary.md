---
title: "Özet"
source: content/N9-partial-differential-equations/01-examples-classification/summary.md
source_hash: "d04962a6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir kısmi diferansiyel denklemin çözümleri serbest fonksiyonlar içerir. En yüksek mertebeli terimler denklemin mertebesini verir ve kuazi doğrusal olup olmadığına karar verir (@def:pcl-order-linear).
- Bir denge yasası $u_t + \operatorname{div} \mathbf{F} = f$ denklemidir (@prop:pcl-balance). Akı için bir yasayla birlikte taşıma, ısı, dalga ve Laplace denklemlerini verir.
- İki değişkende $b^2 - ac$'nin işareti, koordinatlara bağlı olmayan tipi verir (@def:pcl-types, @prop:pcl-invariant). Tipi sabit olan bir noktanın yakınında kanonik biçimler vardır: $v_{\xi\eta}$, $v_{\eta\eta}$ ya da $v_{\xi\xi} + v_{\eta\eta}$ artı düşük mertebeli terimler (@thm:pcl-canonical).
- $n$ değişkende tip, baş sembolün özdeğerlerinin işaretlerinden gelir (@def:pcl-symbol, @def:pcl-types-n, @prop:pcl-sylvester).
- Yüzey karakteristik değilse, Cauchy verileri ve denklem yüzey üzerindeki bütün ikinci türevleri verir (@def:pcl-characteristic-surface, @prop:pcl-cauchy-data).
- Bir problem, tek bir çözümü varsa ve bu çözüm verilere sürekli bağlıysa iyi konulmuştur (@def:pcl-well-posed). Laplace denklemi için Cauchy problemi iyi konulmuş değildir (@prop:pcl-hadamard).
- $x$'e göre $1$. mertebeden, katsayıları ve verileri holomorf olan bir $u_t = Lu$ doğrusal sisteminin $|t| < \delta/(eC)$ için $\sum t^k L^k u_0/k!$ çözümü vardır ve başka holomorf çözümü yoktur (@thm:pcl-kovalevskaya). $u_{tt}$ için çözülebilen ikinci mertebeden denklemler bu biçimdedir (@cor:pcl-second-order).
- Isı denklemi için $t = 0$ karakteristiktir ve $1/(1 + x^2)$ verisi her $t \ne 0$ için ıraksayan bir seri verir (@prop:pcl-heat-diverges).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $D^\alpha u$ | $u$'nun $\alpha$ çoklu indisli kısmi türevi | @sec:pcl-opening |
| $\nu$ | bir sınırın dışa doğru birim normali ya da bir yüzeyin birim normali | @sec:pcl-models |
| $Q$ | 2 mertebeli terimlerin $a p^2 + 2b\, pq + c q^2$ kuadratik formu | @sec:pcl-two-variables |
| $\sigma(x, \xi)$ | bir doğrusal operatörün baş sembolü | @sec:pcl-principal-symbol |
| $n_+$ | 2 mertebeli bir baş sembolün matrisinin, katlılıkla sayılan pozitif özdeğerlerinin sayısı | @sec:pcl-principal-symbol |
| $n_-$ | 2 mertebeli bir baş sembolün matrisinin, katlılıkla sayılan negatif özdeğerlerinin sayısı | @sec:pcl-principal-symbol |
| $n_0$ | 2 mertebeli bir baş sembolün matrisinin 0 özdeğerinin katlılığı | @sec:pcl-principal-symbol |
| $P_r$ | 0 merkezli $r$ yarıçaplı polidisk | @sec:pcl-kovalevskaya |
| $\lVert v \rVert_r$ | $v$'nin bileşenlerinin $P_r$ üzerindeki büyüklüklerinin en büyüğü | @sec:pcl-kovalevskaya |
