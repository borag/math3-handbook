---
title: Grubun koruduğu ölçüler
source: content/G17-geometric-group-theory/07-amenability/03-amen-measures.md
source_hash: "28704a9c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Z}$'nin bir elemanını, hiçbir eleman kayırılmayacak şekilde rastgele seçebilir miyiz? Alışılmış anlamda bir olasılık ölçüsü bunu yapamaz, çünkü her bir sayının olasılığı aynı olurdu ve bütün sayılar üzerinden toplam $1$'dir. Sayılabilir toplamlardan vazgeçeriz ve sonlu toplamları koruruz.

::: definition def:amen-measure (Değişmez sonlu toplamsal ölçü)
Bir $X$ kümesi üzerinde *sonlu toplamsal ölçü* burada, $X$'in bütün alt kümelerinin kümesinden $[0, 1]$'e giden, $\mu(X) = 1$ ve ayrık $A$ ve $B$ için $\mu(A \cup B) = \mu(A) + \mu(B)$ koşullarını sağlayan bir $\mu$ fonksiyonudur. $X = G$ kümesi üzerinde olan ve bütün $g \in G$ ve $A \subseteq G$ için $\mu(gA) = \mu(A)$ koşulunu sağlayan böyle bir ölçüye, $G$ grubu üzerinde bir **değişmez sonlu toplamsal ölçü** (invariant finitely additive measure) denir.
:::

Grup soldan etki eder. $\mu$ değişmez ise $A \mapsto \mu(A^{-1})$ sağdan çarpma altında değişmezdir, bu yüzden taraf seçimi bir uzlaşımdır.

::: example ex:amen-integers (Tam sayılar)
$\mu$, $\mathbb{Z}$ üzerinde değişmez bir ölçü olsun. Böyle bir ölçünün var olduğunu @thm:amen-measure içinde gösteriyoruz. Çift sayılar ve tek sayılar birbirinin ötelemesidir, bu yüzden her ikisinin ölçüsü $\frac12$'dir. Tek elemanlı bütün kümelerin ölçüsü aynı $c$ sayısıdır ve her $n$ için $nc \leq 1$ olur, dolayısıyla $c = 0$'dır. Buna göre her sonlu kümenin ölçüsü $0$'dır.

Ölçü biricik değildir. $A$, $I_k = [4^k, 2 \cdot 4^k)$ aralıklarının birleşimi olsun ve $J_k = [2 \cdot 4^k, 4^{k+1})$ olsun. Aşağıdaki ispat, kapalı $M_n$ kümelerinin kesişiminde değişmez bir ölçü bulur; bu kümeler uzun aralıklar üzerinden alınan ortalamaları içerir. Her $M_n$'ye $\mu(A) = 1$ koşulunu ekleyin. $I_k$ kümeleri üzerinden alınan ortalamalar bu koşulu sağlar, bu yüzden kesişim yine boş değildir ve $\mu(A) = 1$ olan değişmez bir ölçü vardır. $J_k$ kümeleriyle $\mu(A) = 0$ olan bir ölçü elde ederiz.
:::

## İntegral

Sonlu toplamsal bir ölçüyle her sınırlı fonksiyonun integralini alabiliriz. $\ell^\infty(X)$, sınırlı $f \colon X \to \mathbb{R}$ fonksiyonlarının $\|f\|_\infty = \sup |f|$ normuyla verilen uzayı olsun.

::: lemma lem:amen-integral (Sınırlı fonksiyonların integrali)
$\mu$, $X$ üzerinde sonlu toplamsal bir ölçü olsun. $\ell^\infty(X)$'ten $\mathbb{R}$'ye giden, bütün $A \subseteq X$ için $\int 1_A \, d\mu = \mu(A)$ ve bütün $f$ için $\int f \, d\mu \leq \sup f$ koşullarını sağlayan yalnız bir $f \mapsto \int f \, d\mu$ doğrusal dönüşümü vardır. $\mu$ bir grup üzerinde değişmez bir ölçü ise bütün $g$ için $\int f(gx) \, d\mu(x) = \int f \, d\mu$ olur.
:::

::: proof
Sonlu sayıda değer alan bir fonksiyon, $X$'in $A_i$ kümelerine bir bölüntüsü için $f = \sum c_i 1_{A_i}$ biçimindedir. $\int f \, d\mu = \sum c_i \mu(A_i)$ tanımlayalım. $A_i$ kümelerini daha küçük parçalara ayırırsak toplam değişmez, çünkü $\mu$ toplamsaldır. İki fonksiyon için ortak bir bölüntü kullanırız, bu yüzden integral doğrusaldır. İntegral en çok $\sup f$'dir, çünkü $\sum \mu(A_i) = 1$'dir. $-f$ ile $|\int f \, d\mu| \leq \|f\|_\infty$ elde ederiz.

Her sınırlı $f$, sonlu sayıda değer alan fonksiyonların düzgün limitidir: $f$'yi $\frac1n$'nin katlarına aşağı doğru yuvarlayın. Bu yüzden integralin $\ell^\infty(X)$'e yalnız bir sürekli genişlemesi vardır ve $\sup f$ ile verilen sınır doğru kalır. Bu sınırı sağlayan her doğrusal dönüşüm süreklidir, bu da biricikliği verir.

$f = 1_A$ için $x \mapsto f(gx)$ fonksiyonu $1_{g^{-1}A}$'dır ve $\mu$ değişmez ise integrali $f$'nin integraliyle aynıdır. Doğrusallık ve limitler sayesinde bu, bütün $f$ için geçerlidir.
:::

## İki kavram örtüşür

::: theorem thm:amen-measure (Amenabl gruplar ve değişmez ölçüler)
$G$ sonlu üreteçli bir grup olsun. $G$ ancak ve ancak $G$ üzerinde değişmez sonlu toplamsal bir ölçü varsa amenabldır.
:::

İlk yarı, sonlu kümelerin bir limitini alır. İkinci yarı için, açıkça yazamadığımız bir ölçüden sonlu kümeler bulmamız gerekir.

::: proof
*Kümelerden ölçüye.* $h(G, S) = 0$ olsun. Her $n \geq 1$ için $|\partial F| \leq \frac1n |F|$ olan sonlu ve boş olmayan bir $F$ seçelim ve $\mu_n(A) = |A \cap F^{-1}| / |F|$ tanımlayalım. Bu, sonlu toplamsal bir ölçüdür. $s \in S$ için $sA \cap F^{-1}$ kümesinin eleman sayısı $|A \cap s^{-1}F^{-1}|$'dir ve şu geçerlidir:
$$ |A \cap s^{-1}F^{-1}| - |A \cap F^{-1}| \leq |s^{-1}F^{-1} \setminus F^{-1}| = |Fs \setminus F| \leq |\partial F| . $$
Buna göre bütün $s \in S$ ve $A \subseteq G$ için $\mu_n(sA) - \mu_n(A) \leq \frac1n$ olur. $s$ ve $A$ yerine $s^{-1}$ ve $sA$ alarak $|\mu_n(sA) - \mu_n(A)| \leq \frac1n$ elde ederiz.

$G$'nin bütün alt kümelerinin kümesinden $[0, 1]$'e giden bir fonksiyon, aralıkların bir çarpımının bir noktasıdır. Bu çarpım @thm:tych-tychonoff gereğince kompakttır. $M_n$, bütün $s$ ve $A$ için $|\mu(sA) - \mu(A)| \leq \frac1n$ olan sonlu toplamsal $\mu$ ölçülerinin kümesi olsun. Bu küme kapalıdır, çünkü koşullarının her biri yalnızca sonlu sayıda koordinat içerir. $M_n$ kümeleri azalır ve $\mu_n \in M_n$'dir. Bu yüzden kesişimleri boş değildir. Kesişimdeki her $\mu$, $s \in S$ için $\mu(sA) = \mu(A)$ eşitliğini sağlar, dolayısıyla $G$'nin bütün elemanları için de sağlar.

*Ölçüden fonksiyonlara.* $\mu$ değişmez bir ölçü olsun. $P$, $G$ üzerinde sonlu destekli ve $\sum p(x) = 1$ olan $p \geq 0$ fonksiyonlarının kümesi olsun. $p \in P$ ve $s \in S$ için $(s \cdot p)(x) = p(s^{-1}x)$ olsun. İddiamız şudur: her $\epsilon > 0$ için şu koşulu sağlayan bir $p \in P$ vardır:
$$ \sum_{s \in S} \| s \cdot p - p \|_1 < \epsilon . $$ {#eq:amen-reiter}
$G$ sonlu ise sabit bir fonksiyon alalım. $G$ sonsuz olsun; o hâlde $G$ sayılabilirdir. $E$, $\ell^1(G)$ içindeki $(u_s)_{s \in S}$ ailelerinin $\sum_s \|u_s\|_1$ normuyla verilen uzayı olsun. $p \in P$ olmak üzere $(s \cdot p - p)_{s \in S}$ noktaları $E$ içinde dışbükey bir $D$ kümesi oluşturur. Bu kümenin kapanışı da dışbükeydir. $0$'ın $D$'nin kapanışında olmadığını varsayalım. @cor:hahn-closed-convex gereğince $E$ üzerinde sürekli bir $\varphi$ doğrusal fonksiyoneli ve bir $c > 0$ vardır, öyle ki bütün $d \in D$ için $\varphi(d) \geq c$ olur. @thm:bop-dual-ell1 gereğince bu fonksiyonel, sınırlı $f_s$ fonksiyonlarıyla $\varphi(u) = \sum_s \sum_x f_s(x) u_s(x)$ biçimindedir. Şimdi $p$ olarak, $y$'de $1$ ve başka her yerde $0$ olan fonksiyonu alalım. O zaman $s \cdot p$, $sy$'de $1$'dir, dolayısıyla şu geçerlidir:
$$ \sum_{s \in S} \big( f_s(sy) - f_s(y) \big) \geq c \qquad \text{şu değerlerin hepsi için: } y \in G . $$
$y$ üzerinden $\mu$ ile integral alalım. @lem:amen-integral gereğince sol taraf $0$ olur, sağ taraf ise $c$ kalır. Bu bir çelişkidir, bu yüzden $0$, $D$'nin kapanışındadır; iddia da budur.

*Fonksiyonlardan kümelere.* $p$, @eq:amen-reiter eşitsizliğindeki gibi olsun. $t > 0$ için $F_t = \{ x : p(x) > t \}$ olsun. $u, v \geq 0$ sayıları için, bunlardan yalnız birinin altında kalan $t > 0$ sayılarının kümesinin uzunluğu $|u - v|$'dir. Buna göre şunlar geçerlidir:
$$ \sum_{x} p(x) = \int_0^\infty |F_t| \, dt = 1 , \qquad \| s \cdot p - p \|_1 = \int_0^\infty |sF_t \mathbin{\triangle} F_t| \, dt . $$
@eq:amen-reiter gereğince $\epsilon |F_t| - \sum_s |sF_t \mathbin{\triangle} F_t|$ ifadesinin integrali pozitiftir. Bu yüzden $\sum_s |sF_t \mathbin{\triangle} F_t| < \epsilon |F_t|$ olan bir $t$ vardır ve bu $F_t$ sonludur ve boş değildir. $F = F_t^{-1}$ alalım. O zaman $|Fs \setminus F| = |s^{-1}F_t \setminus F_t|$ olur. $s \in S$ üzerinden toplam @eq:amen-count gereğince $|\partial F|$'dir ve $s^{-1}$, $S$'nin bütün elemanlarını dolaşır. Dolayısıyla $|\partial F| < \epsilon |F|$ ve $h(G, S) = 0$ olur.
:::

Değişmezliği yalnızca bir integral için kullandık, gerisini Hahn ile Banach'ın teoremi yaptı. İki yarının hiçbiri yapıcı değildir: $\mathbb{Z}$ üzerinde değişmez bir ölçüyü kimse açıkça yazamaz, ama böyle bir ölçünün her periyodik kümedeki değerini hesaplayabiliriz.

*Bütün gruplar.* Ölçüyle verilen tanım üreteç gerektirmez. Buradan itibaren, değişmez sonlu toplamsal bir ölçüsü olan her gruba, sonlu üreteçli olmasa da, *amenabl* deriz. Sonlu üreteçli gruplar için bu, eski anlamdır.

::: proposition prop:amen-local (Sonlu üreteçli alt gruplar yeter)
Bir $G$ grubunun her sonlu üreteçli alt grubu amenabl ise $G$ amenabldır.
:::

::: proof
Sonlu bir $K \subseteq G$ kümesi için $M_K$, bütün $g \in K$ ve $A \subseteq G$ için $\mu(gA) = \mu(A)$ olan, $G$ üzerindeki sonlu toplamsal $\mu$ ölçülerinin kümesi olsun. Bu küme, son ispattaki kompakt çarpımda kapalıdır. Boş değildir: $\nu$, $K$'nin ürettiği $H$ alt grubu üzerinde değişmez bir ölçü olsun ve $\mu(A) = \nu(A \cap H)$ tanımlayalım. $g \in H$ için $gA \cap H = g(A \cap H)$ olur, dolayısıyla $\mu \in M_K$'dir. Sonlu sayıda $M_{K_1}, \dots, M_{K_r}$ kümesinin ortak bir noktası vardır, çünkü $K = K_1 \cup \dots \cup K_r$ için $M_K$ bunların hepsinin içindedir. Kompaktlık gereğince bütün $M_K$ kümelerinin ortak bir noktası vardır ve bu, $G$ üzerinde değişmez bir ölçüdür.
:::

::: check chk:amen-measures
1. $\mathbb{Z}$ içinde $3$'ün katlarının kümesinin ölçüsü kaçtır? Pozitif sayıların kümesi ile negatif sayıların kümesinin birlikte ölçüsü kaçtır?
2. Sonlu bir grubun kaç tane değişmez sonlu toplamsal ölçüsü vardır?
3. $B(n)$ yuvarlarıyla başlarsak @thm:amen-measure için verilen ispat $F_2$ için nerede başarısız olur?
:::
