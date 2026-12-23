---
title: "Ornstein teoremi"
source: content/N16-ergodic-theory/09-ornstein-theorem/07-orn-ornstein.md
source_hash: "acd6aab3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$p$ ve $q$ aynı entropili iki dağılım olsun. @thm:orn-sinai gereğince iki kaydırmanın her biri ötekinin bir çarpanıdır. Bu henüz bir izomorfizma vermez, çünkü çarpan dönüşümlerinden hiçbiri birebir olmak zorunda değildir. Ama ispat, çarpan dönüşümlerini yoğun açık kümelerin ortak noktaları olarak bulur ve iki yönü birden isteyebiliriz.

::: theorem thm:orn-ornstein (Ornstein)
$p$ ve $q$ sonlu kümeler üzerinde dağılımlar olsun. $p$ ile $q$'nun kaydırmaları ancak ve ancak $H(p) = H(q)$ ise izomorftur.
:::

Koşulun yeterli olduğuna dair ispatımız, bu cildin ispatsız ifade ettiği @lem:orn-approximation üzerine kuruludur.

::: proof
@prop:kse-invariant gereğince izomorf sistemlerin entropisi aynıdır ve @cor:kse-bernoulli gereğince $p$'nin kaydırmasının entropisi $H(p)$'dir. Demek ki koşul gereklidir.

Şimdi $H(p) = H(q)$ olsun. Bu sayı $0$ ise iki sistemin de bir tek noktası vardır. Sayı pozitif olsun ve $p$ ve $q$, $A$ ve $B$ üzerinde dağılımlar olsun. $J$, $p^{\mathbb{Z}}$ ve $q^{\mathbb{Z}}$'nin birleştirmelerinin kümesi, $J_e$ ergodik olanların kümesi, $K$ da $J_e$'nin kapanışı olsun. @thm:orn-sinai ispatındaki gibi, $J$'nin $J_e = \bigcap_j U_j$ olan $U_j$ açık kümeleri vardır. $V_m$'nin yanında, bir $n$ ve bir $g : B^{2n+1} \to A$ için $\lambda \{ x_0 \ne g(y_{-n}, \dots, y_n) \} < \frac1m$ olan $\lambda$ birleştirmelerinin $V'_m$ kümelerini kullanıyoruz.

$x$ ile $y$'nin yer değiştirmesi, $J$'yi $q^{\mathbb{Z}}$ ve $p^{\mathbb{Z}}$'nin birleştirmelerinin uzayına, ergodik birleştirmeleri ergodik birleştirmelere, açık kümeleri açık kümelere götürür. Demek ki @lem:orn-approximation lemmasını iki kez kullanabiliriz: bir kez $\nu = p^{\mathbb{Z}}$ ve $q$ dağılımı için, bir kez de $\nu = q^{\mathbb{Z}}$ ve $p$ dağılımı için. $V_m$ ve $V'_m$'nin $K$ üzerindeki izleri $K$ içinde açık ve yoğundur. @cor:baire-category gereğince bütün $V_m$'lerde ve bütün $V'_m$'lerde bulunan bir $\lambda \in J_e$ vardır.

O ispatın 6. adımı gereğince, $\lambda$'ya göre hemen hemen her $(x, y)$ için $y = \varphi(x)$ ve $x = \psi(y)$ olan $\varphi$ ve $\psi$ çarpan dönüşümleri vardır. Demek ki hemen hemen her $x$ için $\psi(\varphi(x)) = x$ ve hemen hemen her $y$ için $\varphi(\psi(y)) = y$'dir. $X'$, $\psi(\varphi(x)) = x$ olan $x$'lerin kümesi, $Y'$ ise $\varphi(\psi(y)) = y$ olan $y$'lerin kümesi olsun. O zaman $\varphi$, $X'$'nden $Y'$'ne, tersi $\psi$ olan birebir örten bir dönüşümdür ve iki dönüşüm de $\sigma$ ile değişmelidir. Demek ki $\varphi$ bir izomorfizmadır.
:::

İspat somut bir izomorfizma vermez. $K$ içinde izomorfizmaların, açık kümelerin yoğun bir kesişimini oluşturduğunu gösterir, ama hiçbirinin adını vermez. @sec:orn-opening kısmındaki $p$ ve $q$ dağılımları için karşılaştırma yapabiliriz: @thm:orn-meshalkin bu kümenin açıkça verilmiş bir noktasını verir.

## Teoremin verdikleri

*Her kaydırma için bir tek sayı.* @sec:orn-opening kısmının sonundaki iki kaynak izomorftur. Her $h > 0$ için, izomorfizma farkıyla, sonlu sayıda sembolü ve $h$ entropisi olan tam olarak bir tane Bernoulli kaydırması vardır.

*Kuvvetler ve kökler.* $p$'nin iki anda bir gözlenen kaydırması yine bir Bernoulli kaydırmasıdır ve entropisi $2H(p)$'dir (@exr:orn-square). $H(r) = \frac12 H(p)$ ise $r$'nin kaydırmasının karesi, $p$'nin kaydırmasına izomorftur. Demek ki her Bernoulli kaydırmasının bir karekökü vardır: hemen her yerde $R \circ R = \sigma$ olan bir $R$ dönüşümü vardır (@exr:orn-roots).

*Çarpımlar.* $p$ ile $q$'nun kaydırmalarının çarpımı, $p \times q$ dağılımının kaydırmasıdır (@exr:orn-product). Örneğin iki bağımsız hilesiz para $(\frac14, \frac14, \frac14, \frac14)$'ün kaydırmasıdır ve iki paranın her biri bir çarpandır.

::: check chk:orn-ornstein
1. $(\frac14, \frac14, \frac14, \frac14)$'ün kaydırması $(\frac12, \frac12)$'nin kaydırmasının karesine izomorf mudur?
2. Lemmanın iki kullanımında $J_e$ neden aynı kümedir?
3. $p$'nin kaydırmasının aynı entropili bir çarpanına her zaman hemen her yerde birebir olan bir dönüşümle mi ulaşılır? Teorem bunun hakkında ne söyler?
:::
