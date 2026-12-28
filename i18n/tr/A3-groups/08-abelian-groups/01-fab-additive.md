---
title: Toplamsal yazılan değişmeli gruplar
source: content/A3-groups/08-abelian-groups/01-fab-additive.md
source_hash: "3acb305c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümde her grup değişmelidir ve toplamsal olarak yazılır. İşlem $g + h$, birim eleman $0$, $g$'nin tersi $-g$'dir. Bir $n$ tam sayısı için $ng$ elemanı, $n > 0$ olduğunda $g$'nin $n$ kopyasının toplamıdır, $n = 0$ olduğunda $0$'dır, $n < 0$ olduğunda ise $(-n)(-g)$'dir. Bu, Bölüm 1'deki $g^n$ kuvvetinin yeni gösterimidir. Her zamanki kurallar geçerlidir:
$$ (m + n) g = mg + ng, \qquad m(ng) = (mn) g, \qquad n(g + h) = ng + nh . $$
Son kural grubun değişmeli olmasını kullanır.

## Tam sayı katsayılı bileşimler

$\mathbb{Z}^2$ grubu, koordinat koordinat toplanan $(x, y)$ tam sayı ikililerinin kümesidir. Her ikili, $e_1 = (1, 0)$ ve $e_2 = (0, 1)$'in tam sayı katsayılı bir bileşimidir, çünkü $(x, y) = x e_1 + y e_2$. $\mathbb{Z}/2 \times \mathbb{Z}/3$ grubu da iki elemanla üretilir: $(1, 0)$ ve $(0, 1)$. Her iki grupta da her eleman, sabit birkaç elemanın tam sayı katsayılı bir bileşimidir. Değişmeli bir grupta $g_1, \dots, g_n$ ile üretilen alt grup (@def:cos-generated) bu bileşimlerin kümesidir:
$$ \langle g_1, \dots, g_n \rangle = \{ a_1 g_1 + \dots + a_n g_n : a_1, \dots, a_n \in \mathbb{Z} \} . $$
Sağdaki küme her $g_i$'yi içerir, toplamlar ve negatifler altında kapalıdır, bu yüzden bir alt gruptur. $g_i$'leri içeren her alt grup onların bütün bileşimlerini de içerir. Yani bu küme, $g_i$'leri içeren en küçük alt gruptur.

::: definition def:fab-finitely-generated (Sonlu üreteçli değişmeli grup)
Bir $G$ değişmeli grubunda $G = \langle g_1, \dots, g_n \rangle$ olacak biçimde $G$'nin sonlu sayıda $g_1, \dots, g_n$ elemanı varsa $G$ grubuna **sonlu üreteçli** (finitely generated) denir. $g_i$ elemanlarına bu durumda $G$'nin *üreteçleri* denir.
:::

::: lean def:fab-finitely-generated
:::

::: example ex:fab-fg (Sonlu üreteçli gruplar)
1. $\mathbb{Z}^n$ grubu $e_1, \dots, e_n$ olmak üzere $n$ vektörle üretilir. Burada $e_i$'nin $i$. yeri $1$, diğer yerleri $0$'dır.
2. Devirli bir grup tek elemanla üretilir. Yani $\mathbb{Z}$ ve her $\mathbb{Z}/n$ sonlu üreteçlidir.
3. Sonlu bir değişmeli grup, bütün elemanlarının listesiyle üretilir.
4. $G$ ve $H$ sırasıyla $g_1, \dots, g_m$ ve $h_1, \dots, h_n$ ile üretiliyorsa $G \times H$, $(g_i, 0)$ ve $(0, h_j)$ biçimindeki $m + n$ elemanla üretilir.
5. Rasyonel sayıların toplama altındaki $\mathbb{Q}$ grubu sonlu üreteçli değildir (@exr:fab-q-not-fg). $\mathbb{R}$ de değildir, çünkü sonlu üreteçli bir grup sayılabilirdir.
:::

## Her sonlu üreteçli grup bir kafesin bölüm grubudur

$G$, $g_1, \dots, g_n$ ile üretilsin. Şunu tanımlayın:
$$ \varphi \colon \mathbb{Z}^n \to G, \qquad \varphi(a_1, \dots, a_n) = a_1 g_1 + \dots + a_n g_n . $$
Yukarıdaki kurallar $\varphi$'nin bir homomorfizma olduğunu gösterir. $g_i$'ler $G$'yi ürettiği için $\varphi$ örtendir. Çekirdeği $K$, $a_1 g_1 + \dots + a_n g_n = 0$ olan $(a_1, \dots, a_n)$ vektörlerinin kümesidir. Bu vektörlere üreteçler arasındaki *bağıntılar* diyoruz. Birinci izomorfizma teoremi (@thm:hom-first-isomorphism) şunu verir.

::: proposition prop:fab-quotient-of-zn ($\mathbb{Z}^n$'nin bölüm grupları)
Bir $G$ değişmeli grubu ancak ve ancak $\mathbb{Z}^n$'nin bir $K$ alt grubu için $G \cong \mathbb{Z}^n / K$ ise $n$ elemanla üretilir.
:::

::: proof
$G$, $g_1, \dots, g_n$ ile üretiliyorsa yukarıdaki $\varphi$ dönüşümü $\mathbb{Z}^n / K \cong G$ verir. Tersine, $\mathbb{Z}^n / K$ grubu $e_i + K$ biçimindeki $n$ yan kümeyle üretilir ve bir izomorfizma üreteçleri üreteçlere taşır.
:::

::: lean prop:fab-quotient-of-zn
:::

Yani sonlu üreteçli değişmeli grupların incelenmesi, $\mathbb{Z}^n$'nin $K$ alt gruplarının incelenmesidir. Örneğin $(1, 0)$ ve $(0, 1)$ üreteçleriyle $\mathbb{Z}/2 \times \mathbb{Z}/3$ grubunun bağıntıları $(2, 0)$, $(0, 3)$ ve bunların bütün bileşimleridir, dolayısıyla $K = 2\mathbb{Z} \times 3\mathbb{Z}$.

$\mathbb{Z}^n$'yi $\mathbb{R}^n$ içinde koordinatları tam sayı olan noktalar olarak çiziyoruz. $\mathbb{Z}^2$'nin, paralel olmayan iki vektörün gerdiği bir alt grubu, $\mathbb{Z}^2$ ızgarasının içinde bir nokta ızgarasıdır. Buna *alt kafes* diyoruz. Girişteki @fig:fab-opening içinde $L$ alt kafesi $(3, 1)$ ve $(1, 2)$ ile gerilir. $(x, y) \mapsto x + 2y \bmod 5$ dönüşümü, $\mathbb{Z}^2$'den $\mathbb{Z}/5$ üzerine bir homomorfizmadır, iki vektörü de $0$'a gönderir ve çekirdeği @sec:fab-structure kısmında gösterildiği gibi $L$'dir. Böylece $\mathbb{Z}^2 / L \cong \mathbb{Z}/5$. Şekildeki etiketler $L$'nin yan kümeleridir.

## Burulma

$\mathbb{Z} \times \mathbb{Z}/4$ grubunda $(0, 1)$ elemanının mertebesi 4, $(1, 0)$ elemanının mertebesi ise sonsuzdur. Sonlu mertebeli elemanlar, $\mathbb{Z}/4$'ün $\{0\} \times \mathbb{Z}/4$ kopyasını oluşturur. Değişmeli bir grupta sonlu mertebeli elemanlar her zaman bir alt grup oluşturur.

::: definition def:fab-torsion (Burulma alt grubu)
Bir $G$ değişmeli grubunun sonlu mertebeli elemanına *burulma elemanı* denir. $G$'nin **burulma alt grubu** (torsion subgroup), burulma elemanlarının şu kümesidir:
$$ T(G) = \{ g \in G : ng = 0 \text{ şu tam sayılardan biri için: } n \geq 1 \} $$
$T(G) = \{0\}$ ise $G$ grubuna *burulmasız* denir.
:::

::: lean def:fab-torsion
:::

$T(G)$ kümesi bir alt gruptur. $0$'ı içerir. $m, n \geq 1$ için $mg = 0$ ve $nh = 0$ ise
$$ mn(g - h) = n(mg) - m(nh) = 0 , $$
yani $g - h \in T(G)$. Bu adım $n(g + h) = ng + nh$ kuralını kullanır, bu yüzden $G$'nin değişmeli olması gerekir. Değişmeli olmayan bir grupta, sonlu mertebeli iki elemanın çarpımı sonsuz mertebeli olabilir. $\mathbb{R}$'den kendisine giden $s(x) = -x$ ve $t(x) = 1 - x$ dönüşümlerinin mertebesi 2'dir, ama $t s (x) = 1 + x$ sonsuz mertebeli bir ötelemedir.

::: example ex:fab-torsion (Burulma alt grupları)
1. $T(\mathbb{Z}^n) = \{0\}$, yani $\mathbb{Z}^n$ burulmasızdır. $\mathbb{Q}$ ve $\mathbb{R}$ de öyledir.
2. Sonlu bir grubun her elemanı burulma elemanıdır: @prop:grp-order-divides gereğince $T(G) = G$.
3. Gerçek sayıların 1 modülündeki $\mathbb{R}/\mathbb{Z}$ grubunda, $x + \mathbb{Z}$ yan kümesinin mertebesi ancak ve ancak bir $n \geq 1$ için $nx$ tam sayı ise, yani $x$ rasyonel ise sonludur. Bu yüzden $T(\mathbb{R}/\mathbb{Z}) = \mathbb{Q}/\mathbb{Z}$, sonsuz bir burulma grubudur.
4. Sıfırdan farklı karmaşık sayıların çarpma altındaki $\mathbb{C}^\times$ grubunda burulma elemanları birim köklerdir.
:::

::: proposition prop:fab-torsion-quotient (Burulmaya göre bölüm grubu burulmasızdır)
Her $G$ değişmeli grubu için $G / T(G)$ bölüm grubu burulmasızdır.
:::

::: proof
$g + T(G)$, $G / T(G)$ içinde sonlu $n$ mertebesine sahip olsun. O zaman $ng \in T(G)$, yani bir $m \geq 1$ için $m(ng) = 0$. Dolayısıyla $(mn) g = 0$ ve $g \in T(G)$. Böylece $g + T(G)$, bölüm grubunun birim elemanıdır.
:::

::: lean prop:fab-torsion-quotient
:::

@sec:fab-structure kısmındaki yapı teoremi, sonlu üreteçli bir değişmeli grubun, sonlu olan burulma alt grubu ile bir $\mathbb{Z}^s$ grubunun çarpımı olduğunu gösterir. Burulma alt grubu sayabildiğimiz kısımdır, $\mathbb{Z}^s$ ise çizebildiğimiz kısımdır.

::: check chk:fab-additive
1. $\mathbb{Z}/4 \times \mathbb{Z}/6$ grubunu $\mathbb{Z}^2$'nin bir bölüm grubu olarak yazın ve çekirdeği üreten iki bağıntı verin.
2. $\mathbb{Z}^2 \times \mathbb{Z}/6$ grubunun ve çarpma altında sıfırdan farklı gerçek sayılar olan $\mathbb{R}^\times$ grubunun burulma alt grubunu bulun.
3. $\mathbb{Z} \times \mathbb{Z}/2$ grubunun $(1, 1)$ elemanının mertebesinin sonsuz olduğunu ve $2 (1, 1)$ elemanının da burulma elemanı olmadığını gösterin.
:::
