---
title: Alıştırmalar
source: content/A3-groups/09-composition-series/exercises.md
source_hash: "23738ef7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:jh-cyclic-count {level=1}
$\mathbb{Z}/105$ ve $\mathbb{Z}/16$ için birer bileşim serisi, çarpanlarıyla birlikte yazın. Her grubun kaç bileşim serisi vardır?
:::

::: exercise exr:jh-which-series {level=1}
Aşağıdaki zincirlerden hangileri bileşim serisidir? Bileşim serisi olmayan her biri için nedenini söyleyin.

1. $S_4 \supseteq A_4 \supseteq V \supseteq \{e\}$.
2. $S_4 \supseteq A_4 \supseteq V \supseteq \langle (1\ 2)(3\ 4) \rangle \supseteq \{e\}$.
3. $\mathbb{Z}/8 \supseteq \langle 4 \rangle \supseteq \{0\}$.
4. $\mathbb{Z}/6 \supseteq \langle 2 \rangle \supseteq \langle 2 \rangle \supseteq \{0\}$.
:::

::: exercise exr:jh-d6-series {level=1}
12 mertebeli dihedral grup $D_6$ için bir bileşim serisi, çarpanlarıyla birlikte yazın. Çarpanların farklı bir sırayla geldiği ikinci bir seri bulun.
:::

::: exercise exr:jh-q8-series {level=1}
Kuaterniyon grubu $Q_8$ için bileşim çarpanlarını bulun. $Q_8$'in tam üç bileşim serisi olduğunu gösterin.
:::

::: exercise exr:jh-pq-squared {level=2}
$p$ ve $q$ farklı asal sayılar olsun. $\mathbb{Z}/p^2 q$ grubunun bütün bileşim serilerini bulun ve bunların denk olduğunu kontrol edin.
:::

::: exercise exr:jh-dihedral {level=2}
$n \geq 3$ olsun. $D_n$ grubunun bileşim çarpanlarının, $\mathbb{Z}/2$ ile $\mathbb{Z}/n$ grubunun bileşim çarpanlarından oluştuğunu gösterin. $D_{30}$ grubunun bileşim uzunluğunu bulun.
:::

::: exercise exr:jh-length-bound {level=2}
Sonlu bir $G$ grubu için $\Omega(|G|)$, $|G|$ sayısının asal çarpanlarının katlılıklarıyla sayılmış sayısı olsun. $G$ grubunun bileşim uzunluğunun en çok $\Omega(|G|)$ olduğunu ve eşitliğin ancak ve ancak her bileşim çarpanı asal mertebeli devirli grup ise sağlandığını gösterin.
:::

::: exercise exr:jh-order-eight {level=2}
$\mathbb{Z}/8$, $\mathbb{Z}/4 \times \mathbb{Z}/2$, $(\mathbb{Z}/2)^3$, $D_4$ ve $Q_8$ gruplarının beşinin de aynı bileşim çarpanlarına sahip olduğunu ve bunlardan hiçbir ikisinin izomorf olmadığını gösterin. Bu durum, @thm:jh-jordan-holder teoreminin karşıtı hakkında ne söyler?
:::

::: exercise exr:jh-abelian-finite {level=2}
Değişmeli bir grubun ancak ve ancak sonlu ise bir bileşim serisi olduğunu gösterin. Buradan $\mathbb{Z}$ ve $\mathbb{Q}$ gruplarının bileşim serisinin olmadığını yeniden çıkarın.
:::

::: exercise exr:jh-series-compute {level=2 compute=true}
@alg:jh-maximal-normal içindeki `series` paketini kullanın.

1. `AllComposition` ile $D_4$, $A_4$ ve $\mathbb{Z}/2 \times \mathbb{Z}/6$ gruplarının bileşim serilerini sayın.
2. $D_4$ için bulunan sayıyı elle açıklayın: $D_4$ grubunun indeksi 2 olan alt gruplarından ve bunların indeksi 2 olan alt gruplarından yararlanın.
3. `FactorOrders` ile $\mathbb{Z}/2 \times \mathbb{Z}/6$ grubunun her serisinin çarpan mertebelerini yazdırın ve her birinin $2, 2, 3$ sayılarının bir yeniden sıralaması olduğunu kontrol edin.
:::

::: exercise exr:jh-subgroup-series {level=3}
$H$, sonlu bir $G$ grubunun alt grubu olsun ve $G = G_0 \supseteq \dots \supseteq G_n = \{e\}$, $G$ grubunun bir bileşim serisi olsun.

1. Her $i$ için $H \cap G_{i+1}$ grubunun $H \cap G_i$ içinde normal olduğunu gösterin.
2. $(H \cap G_i)/(H \cap G_{i+1})$ grubunun $G_i / G_{i+1}$ grubunun bir alt grubuna izomorf olduğunu gösterin.
3. $G = A_5$ içinde $H = A_4$ alın. 2. maddedeki çarpanlar $G$ grubunun bileşim çarpanlarının alt grupları olsa da, $H$ grubunun bileşim uzunluğunun $G$ grubununkinden büyük olabileceğini gösterin.
:::

::: exercise exr:jh-quotient-series {level=3}
$N$, sonlu bir $G$ grubunun normal alt grubu olsun ve $G = G_0 \supseteq \dots \supseteq G_n = \{e\}$, $G$ grubunun bir bileşim serisi olsun. $G_i N / N$ alt gruplarının $G/N$ grubunun bir alt normal serisini oluşturduğunu ve bu serinin her çarpanının ya aşikâr ya da $G_i / G_{i+1}$ grubuna izomorf olduğunu gösterin. Çarpanlardan kaç tanesi aşikârdır?
:::

::: exercise exr:jh-p-group-orders {level=3}
$G$, $p$ asal olmak üzere $p^n$ mertebeli bir grup olsun ve $0 \leq k \leq n$ olsun.

1. $G$ grubunun $p^k$ mertebeli bir normal alt grubu olduğunu gösterin.
2. $G$ grubunun her $H$ alt grubunun, $G$ için yazılan ve her çarpanının mertebesi $p$ olan bir alt normal serinin terimi olduğunu gösterin.
:::

::: exercise exr:jh-direct-cancel {level=3}
$G$, $H$ ve $K$ sonlu gruplar olsun ve $G \times K \cong H \times K$ olsun. $G$ ve $H$ gruplarının aynı bileşim çarpanlarına sahip olduğunu gösterin. Sonra bunun karşıtının geçerli olmadığını gösterin: aynı bileşim çarpanlarına sahip olduğu hâlde $G \times \mathbb{Z}/2$ ve $H \times \mathbb{Z}/2$ gruplarının izomorf olmadığı sonlu $G$ ve $H$ grupları verin.
:::

::: exercise exr:jh-two-maximal {level=3}
$M$ ve $N$, sonlu bir $G$ grubunun farklı maksimal normal alt grupları olsun. $G/M \cong N/(M \cap N)$ ve $G/(M \cap N) \cong G/M \times G/N$ olduğunu gösterin.
:::

::: exercise exr:jh-chief-series {level=4 source=schreier1928}
$G$ grubunun bir esas serisi, $G$ grubunun normal alt gruplarından oluşan $G = G_0 \supsetneq G_1 \supsetneq \dots \supsetneq G_n = \{e\}$ zinciridir; öyle ki $G$ grubunun hiçbir normal alt grubu $G_i$ ile $G_{i+1}$ arasında kesin olarak bulunmaz.

1. Sonlu bir grubun esas serisi olduğunu gösterin.
2. @thm:jh-schreier teoreminin ispatındaki bütün $H_i$ ve $K_j$ grupları $G$ içinde normalse, bütün $H_{i,j}$ ve $K_{j,i}$ gruplarının da normal olduğunu gösterin.
3. Sonlu bir grubun herhangi iki esas serisinin aynı uzunluğa ve sıra farkıyla izomorf çarpanlara sahip olduğunu çıkarın.
4. $S_4$ için bir esas seri bulun ve bu serinin $V$ çarpanının basit olmadığını gösterin.
:::

::: exercise exr:jh-zassenhaus-cyclic {level=4 source=zassenhaus1934}
$\mathbb{Z}/n$ grubunda, $n$ sayısını bölen her $d$ mertebesi için tek bir alt grup vardır. Bu alt grubu $\langle d \rangle'$ ile yazın; böylece $\langle a \rangle'$ ile $\langle b \rangle'$ alt gruplarının toplamı $\langle \operatorname{lcm}(a, b) \rangle'$, kesişimleri $\langle \gcd(a, b) \rangle'$ olur.

1. $a^* \mid a$ ve $b^* \mid b$ olmak üzere $A = \langle a \rangle'$, $A^* = \langle a^* \rangle'$, $B = \langle b \rangle'$ ve $B^* = \langle b^* \rangle'$ olsun. @lem:jh-zassenhaus içindeki iki bölüm grubunun mertebelerinin şunlar olduğunu gösterin:
$$ \frac{\operatorname{lcm}(a^*, \gcd(a, b))}{\operatorname{lcm}(a^*, \gcd(a, b^*))} \quad \text{ve} \quad \frac{\operatorname{lcm}(b^*, \gcd(a, b))}{\operatorname{lcm}(b^*, \gcd(a^*, b))} . $$
2. $n = 60$, $a = 60$, $a^* = 4$, $b = 30$ ve $b^* = 5$ için iki mertebenin eşit olduğunu kontrol edin.
3. Her asalın üssünü karşılaştırarak iki mertebenin genel olarak eşit olduğunu ispatlayın.
:::

::: exercise exr:jh-refine-to-composition {level=4 source=holder1889}
$G$ sonlu bir grup olsun.

1. $G$ grubunun her alt normal serisinin bir bileşim serisine inceltilebileceğini gösterin.
2. $G$ grubunun, tekrarlanan terimi olmayan bir alt normal serisinin uzunluğunun en çok $G$ grubunun bileşim uzunluğu kadar olduğunu gösterin.
3. $N$, $G$ grubunun normal alt grubu olsun. $G$ grubunun bileşim uzunluğunun, $N$ ve $G/N$ gruplarının bileşim uzunluklarının toplamı olduğunu gösterin.
:::
