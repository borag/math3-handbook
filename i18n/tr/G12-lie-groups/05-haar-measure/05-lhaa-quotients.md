---
title: "Bölüm uzaylarında ölçüler"
source: content/G12-lie-groups/05-haar-measure/05-lhaa-quotients.md
source_hash: "9b329304"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Dönmeler $S^2$ küresini hareket ettirir, hareketler de düzlemin doğrularını hareket ettirir. İkisi de $G/H$ uzayıdır. $G/H$'nin, $G$'nin koruduğu bir ölçüsü ne zaman vardır ve bu ölçü $\mu_G$ ve $\mu_H$ ile nasıl uyuşur?

$H$, $G$'nin kapalı bir alt grubu ve $\pi \colon G \to G/H$, [[coset|yan kümelere]] giden dönüşüm olsun. @thm:gsub-quotient gereğince $G/H$ bir manifolddur. $G/H$ üzerindeki bir $\lambda$ Radon ölçüsü, bütün $g \in G$ ve bütün $A$ Borel kümeleri için $\lambda(gA) = \lambda(A)$ ise $G$-değişmezdir. $C_c(M)$, $M$ üzerindeki kompakt destekli gerçek sürekli fonksiyonların uzayı olsun.

## Yan kümeler üzerinde integraller

$f \in C_c(G)$ için $gH$ yan kümesi üzerinde integral alırız:
$$ f^H(gH) = \int_H f(gh) \, d\mu_H(h) . $$ {#eq:lhaa-fiber}
Yan kümenin başka bir $gh'$ elemanı aynı değeri verir, çünkü $\mu_H$ sol değişmezdir.

::: lemma lem:lhaa-fiber (Yan kümeler üzerinde integraller) {lean="none: the proof is long and is left to a later pass"}
$f \mapsto f^H$ dönüşümü, $C_c(G)$'den $C_c(G/H)$ üzerine bir doğrusal dönüşümdür. $C_c(G/H)$'deki her $F \ge 0$, bir $f \ge 0$ için $f^H$'dir.
:::

::: proof
$S$, $f$'nin desteği olsun. $g$ kompakt bir $C$ kümesinde kalırsa, $f(gh) \ne 0$ yalnızca kompakt $C^{-1}S \cap H$ kümesindeki $h$'ler için olur. $C$ üzerinde $f(gh)$ fonksiyonu $g$'ye göre süreklidir ve bu süreklilik, bu kompakt kümedeki $h$'lere göre düzgündür. Demek ki $g \mapsto f^H(gH)$ $G$ üzerinde süreklidir, dolayısıyla $f^H$ $G/H$ üzerinde süreklidir. Desteği $\pi(S)$'nin içindedir.

$F \in C_c(G/H)$'nin desteği $L$ olsun. $G$'nin, kapanışı kompakt olan açık kümelerinin $\pi$ altındaki görüntüleri $L$'yi örter ve bunların sonlu sayıda olanı yeter. Demek ki $\pi(C) \supseteq L$ olan kompakt bir $C \subseteq G$ kümesi vardır. @thm:rmk-urysohn-lch gereğince $C_c(G)$'de, $C$ üzerinde $u = 1$ olan bir $u \ge 0$ fonksiyonu vardır. O zaman $L$ üzerinde $u^H > 0$'dır. $u^H(gH) > 0$ olan yerlerde $f(g) = u(g)F(gH)/u^H(gH)$, başka yerlerde $f(g) = 0$ olsun. $\{u^H \circ \pi > 0\}$ ve $G \setminus \pi^{-1}(L)$ açık kümeleri $G$'yi örttüğünden bu fonksiyon süreklidir. Desteği $u$'nun desteğinin içindedir. $F/u^H$ çarpanı yan kümeler üzerinde sabittir, dolayısıyla $f^H = Fu^H/u^H = F$'dir. $F \ge 0$ ise $f \ge 0$'dır.
:::

## Teorem

::: theorem thm:lhaa-quotient-measure (Bölüm uzaylarında değişmez ölçüler) {lean="none: the proof is long and is left to a later pass"}
$H$, bir $G$ Lie grubunun kapalı bir alt grubu olsun. $G/H$ üzerinde $G$-değişmez bir $\lambda \ne 0$ Radon ölçüsü ancak ve ancak şu geçerliyse vardır:
$$ \Delta_G(h) = \Delta_H(h) \qquad \text{şunların her biri için: } h \in H . $$ {#eq:lhaa-quotient-condition}
O zaman bu ölçü pozitif bir çarpan farkıyla biriciktir. Uygun bir çarpanla, bütün $f \in C_c(G)$ ve $G$ üzerindeki bütün $f \ge 0$ Borel fonksiyonları için
$$ \int_G f \, d\mu_G = \int_{G/H} \Big( \int_H f(gh) \, d\mu_H(h) \Big) d\lambda(gH) . $$ {#eq:lhaa-weil}
:::

@eq:lhaa-weil, **Weil integral formülü**dür (Weil's integration formula): önce $gH$ lifleri üzerinde, sonra $G/H$ üzerinde integral alırız (@fig:lhaa-fibres).

::: proof
*Koşul gereklidir.* $\lambda \ne 0$ değişmez olsun. $C_c(G)$ üzerindeki $\Lambda(f) = \int f^H \, d\lambda$ fonksiyoneli pozitiftir. @lem:lhaa-fiber gereğince $0$ değildir. $f$ bir sol ötelemeyle hareket ettirilirse değişmez. @thm:rmk-riesz gereğince bu, bir Radon ölçüsünün integralidir ve bu ölçü bir sol Haar ölçüsüdür. Demek ki $\lambda$'yı, $\Lambda(f) = \int f \, d\mu_G$ olacak biçimde pozitif bir çarpanla çarpabiliriz. Bu, $f \in C_c(G)$ için @eq:lhaa-weil eşitliğidir. Bir $f$ için $F = f^H$ olduğundan, bu eşitlik bütün $F \in C_c(G/H)$ için $\int F \, d\lambda$'nın değerini verir. Demek ki $\lambda$ bir çarpan farkıyla biriciktir.

$k \in H$'yi ve $\int f \, d\mu_G \ne 0$ olan bir $f \in C_c(G)$'yi sabit tutun ve $f_1(g) = f(gk^{-1})$ olsun. $G$'de ve $H$'de @eq:lhaa-right-translate gereğince $\int f_1 \, d\mu_G = \Delta_G(k)\int f \, d\mu_G$ ve $f_1^H = \Delta_H(k)f^H$'dir. Şimdi $f$ ve $f_1$ için @eq:lhaa-weil, $\Delta_G(k) = \Delta_H(k)$ verir.

*Koşul yeterlidir.* $\int f^H \, d\lambda$'yı $\int f \, d\mu_G$ olarak tanımlamak istiyoruz. Bunun için $f^H = 0$ olmasının $\int f \, d\mu_G = 0$ olmasını gerektirdiğini göstermeliyiz. $f^H = 0$ ve $\varphi \in C_c(G)$ olsun. $G \times H$ üzerindeki $\varphi(g)f(gh)$ fonksiyonu sürekli ve kompakt desteklidir, iki ölçü de σ-sonludur. Demek ki integrallerin yerlerini değiştirebiliriz (@thm:fub-fubini):
$$ 0 = \int_G \varphi(g)f^H(gH) \, dg = \int_H\!\int_G \varphi(g)f(gh) \, dg \, dh = \int_H \Delta_G(h)^{-1} \int_G \varphi(gh^{-1})f(g) \, dg \, dh . $$
Son adım @eq:lhaa-right-translate eşitliğidir. Yerleri yeniden değiştiririz. Koşul gereğince $\Delta_G$ yerine $\Delta_H$ yazabiliriz ve $H$ için @eq:lhaa-inversion gereğince $\int_H \varphi(gh^{-1})\Delta_H(h)^{-1} \, dh = \varphi^H(gH)$'dir. Demek ki bütün $\varphi$'ler için $0 = \int_G f(g)\varphi^H(gH) \, dg$'dir. @thm:rmk-urysohn-lch ve @lem:lhaa-fiber gereğince, kompakt $\pi(\operatorname{supp} f)$ kümesi üzerinde $\varphi^H = 1$ olan bir $\varphi$ vardır. O hâlde $\int f \, d\mu_G = 0$'dır.

Demek ki $f^H \mapsto \int f \, d\mu_G$, $C_c(G/H)$ üzerinde bir doğrusal fonksiyoneldir. @lem:lhaa-fiber gereğince pozitiftir ve $G$ onu korur. @thm:rmk-riesz teoreminin verdiği $\lambda$ ölçüsü, oradaki teklik gereğince değişmezdir ve @eq:lhaa-weil, $f \in C_c(G)$ için geçerlidir.

*Borel fonksiyonları.* $A \subseteq G$ bir Borel kümesi olsun. $G \times H$ üzerinde @thm:fub-tonelli gereğince $g \mapsto \int_H 1_A(gh) \, dh$ fonksiyonu Borel'dir. Yan kümeler üzerinde sabittir ve @thm:gsub-bundle gereğince $\pi$'nin pürüzsüz yerel kesitleri vardır, dolayısıyla $G/H$ üzerinde bir Borel fonksiyonudur. O hâlde $f = 1_A$ ile @eq:lhaa-weil eşitliğinin sağ tarafı $A$'ya göre bir ölçüdür. Kompakt $A$ için sonludur, çünkü bir $f \in C_c(G)$ için $1_A \le f$'dir. Demek ki bu, $C_c(G)$ üzerindeki integralleri $\mu_G$'ninkilerle aynı olan bir Radon ölçüsüdür (@thm:rmk-regular) ve $\mu_G$'dir. Bu, formülü gösterge fonksiyonlarının $\ge 0$ çarpanlı toplamları için, monoton limitlerle de bütün $f \ge 0$ Borel fonksiyonları için verir.
:::

::: figure fig:lhaa-fibres {fig=g12-lhaa-fibres width=1.0}
$ax + b$ dönüşümleri ve $x \mapsto x + b$ ötelemelerinin $H$ alt grubu için Weil formülü. (a) $G$ üzerinde kompakt destekli bir $f$ fonksiyonunun seviye eğrileri. Yatay doğrular $gH$ lifleridir. (b) Liflerin üzerindeki $f^H$ integrali; bu, $a$'nın bir fonksiyonudur. $f^H$'nin $da/a$'ya göre integrali, $f$'nin $da \, db/a^2$'ye göre integralidir.
:::

$H$ kompaktsa koşul sağlanır, çünkü o zaman iki taraf da $H$ üzerinde $1$'dir. $G$ ve $H$ unimodüler ise de sağlanır.

::: example ex:lhaa-quotients (Matris gruplarının iki bölümü)
**Bir küre.** $O(n)$, $S^{n-1} = O(n)/O(n - 1)$ üzerinde etki eder ve $\sigma$ yüzey ölçüsü değişmezdir. Demek ki bir çarpan farkıyla biricik değişmez ölçüdür. $f = F \circ \pi$ için @eq:lhaa-weil, $\int_{O(n)} F(g\mathbf{e}_1) \, dg = \int F \, d\lambda$'dır. Demek ki $g$, $O(n)$'de $\mu_{O(n)}$ dağılımıyla rastgele ise ilk sütunu $g\mathbf{e}_1$, küre üzerinde düzgün dağılmış bir noktadır.

**Ölçüsü olmayan bir doğru.** $SL(2, \mathbb{R})$, projektif doğru üzerinde, yani $\mathbb{R}^2$'de $0$'dan geçen doğruların kümesi üzerinde etki eder. $\mathbb{R}\mathbf{e}_1$'in $H$ sabitleyeni, $a \ne 0$ olan $h = \begin{pmatrix} a & b \\ 0 & 1/a \end{pmatrix}$ matrislerinden oluşur. $\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$, $\begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ tabanıyla $\mathfrak{h}$ üzerinde $\operatorname{Ad}(h)$ dönüşümünün determinantı $a^2$'dir. Demek ki $\Delta_H(h) = a^{-2}$'dir, ama @prop:lhaa-unimodular gereğince $\Delta_G = 1$'dir. Projektif doğru üzerinde $0$ dışında değişmez Radon ölçüsü yoktur.
:::

::: example ex:lhaa-lines (Rastgele doğrular)
$M$, $A \in SO(2)$ olmak üzere düzlemin $x \mapsto Ax + v$ hareketlerinin grubu olsun. Bir doğru, $0 \le \varphi < \pi$ olan bir $(\cos\varphi, \sin\varphi)$ birim normali ve bir $p \in \mathbb{R}$ sayısı ile verilir:
$$ \ell(p, \varphi) = \{ (x_1, x_2) : x_1\cos\varphi + x_2\sin\varphi = p \} . $$ {#eq:lhaa-line}
$M$ grubu doğruların kümesi üzerinde geçişli etki eder. $dp \, d\varphi$ ölçüsü değişmezdir. $0$ çevresinde $\alpha$ açılı bir dönme $\varphi$'ye $\alpha$ ekler. Bundan sonra $\varphi$, $[0, \pi)$'nin dışına çıkarsa $(p, \varphi)$ yerine $(-p, \varphi - \pi)$ koyarız ve bu, ölçüyü korur. $v$ ile öteleme, $p$'ye $v_1\cos\varphi + v_2\sin\varphi$ ekler ve $\varphi$'yi değiştirmez. Demek ki her $\varphi = \text{sabit}$ doğrusu üzerindeki ölçüyü korur.

$0$ merkezli, $r$ yarıçaplı bir diskle kesişen doğrular $|p| \le r$ olanlardır. Bunların ölçüsü $2r \cdot \pi$'dir ve bu, çemberin uzunluğudur. Sınırı pürüzsüz bir eğri olan dışbükey bir küme için, @exr:lhaa-crofton gereğince, onunla kesişen doğruların ölçüsü eğrinin uzunluğudur. Demek ki diskle kesişen doğrular arasından rastgele seçilen bir doğru, diskin içindeki bir $B$ dışbükey kümesiyle de $L(\partial B)/(2\pi r)$ olasılıkla kesişir (@fig:lhaa-lines).
:::

::: figure fig:lhaa-lines {fig=g12-lhaa-lines width=0.6}
$1$ yarıçaplı diskle kesişen altmış rastgele doğru. $\varphi$ açısı $[0, \pi)$ üzerinde, $p$ de $[-1, 1]$ üzerinde düzgün dağılır. Elipsin yarı eksenleri $0.7$ ve $0.4$, uzunluğu $3.52$'dir. Demek ki bir doğru onunla $3.52/(2\pi) \approx 0.560$ olasılıkla kesişir. Burada $60$ doğrudan $36$'sı onunla kesişir.
:::

::: check chk:lhaa-quotients
1. $G = \mathbb{R}^2$ ve $H = \mathbb{Z}^2$ olsun. $G/H$ simidi üzerinde $\lambda$ nedir ve @eq:lhaa-weil ne söyler?
2. $H$, $G$'nin kapalı bir normal alt grubu olsun. $G/H$'nin değişmez bir ölçüsü olduğunu, dolayısıyla $H$ üzerinde $\Delta_G = \Delta_H$ olduğunu gösterin.
3. $r$ yarıçaplı çember üzerinde düzgün dağılmış ve bağımsız iki nokta seçin ve bunları bir doğruyla birleştirin. Bu, @ex:lhaa-lines örneğindeki dağılım mıdır?
:::
