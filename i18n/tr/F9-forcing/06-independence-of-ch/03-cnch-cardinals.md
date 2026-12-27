---
title: Hiçbir kardinal kaybolmaz
source: content/F9-forcing/06-independence-of-ch/03-cnch-cardinals.md
source_hash: "a8a4440f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$G$, $M$ üzerinde $\operatorname{Fn}(\omega \times \omega, 2)$ için jenerik olsun ve satırları $g_0, g_1, \dots$ olsun. Her $n$ için $f(n)$, $n$ numaralı satırdaki ilk $1$'in sütunu olsun. $M$'deki bir kişi $f: \omega \to \omega$ fonksiyonunu bilemez. Ama bu kişi $f(3)$ hakkında ne söyleyebilir? $p = \{((3, 0), 0), ((3, 1), 0), ((3, 4), 1)\}$ koşulu $G$'nin içindeyse $f(3)$ ya $2$ ya $3$ ya da $4$'tür. Bunlar, $p$'nin altındaki koşulların izin verdiği değerlerdir. Demek ki $M$'de $f(3)$ için bir *olası değerler kümesi* vardır ve her $n$ için böyle bir küme vardır. $f$ fonksiyonu $M$'de olmadığı hâlde, bu kümelerin bütün listesi $M$'dedir.

## Az sayıda olası değer

Şimdi $f$, $M[G]$'de bulunan ve $M$'nin kümeleri arasında tanımlı herhangi bir fonksiyon olsun. Kısmi sıralı küme $M$'de ccc'yi sağlıyorsa, olası değerler kümelerinin her biri sayılabilirdir. Bir sonraki lemmanın içeriği budur ve @fig:cnch-approximation bunu gösterir.

::: figure fig:cnch-approximation {fig=f9-cnch-approximation width=0.9}
Yeni bir $f$ fonksiyonu ve onun $M$'deki yaklaşımı. Her $a$ noktasının üzerinde, olası değerlerin sayılabilir kümesi $F(a)$ durur. $F$ fonksiyonu $M$'dedir. $f$'nin grafiği her kümeden bir eleman alır ve bunun hangisi olduğunu yalnızca $M[G]$ bilir.
:::

::: lemma lem:cnch-approximation (Sayılabilir yaklaşım)
$\mathbb{P} \in M$, $M$'de ccc'yi sağlasın ve $G$, $M$ üzerinde $\mathbb{P}$ için jenerik olsun. $A, B \in M$ olsun ve $f \in M[G]$, $A$'dan $B$'ye bir fonksiyon olsun. O zaman tanım kümesi $A$ olan öyle bir $F \in M$ fonksiyonu vardır ki her $a \in A$ için şunlar sağlanır:

1. $f(a) \in F(a) \subseteq B$ ve
2. $F(a)$, $M$'de sayılabilirdir.
:::

::: proof
$\dot{f} \in M^{\mathbb{P}}$, $\dot{f}_G = f$ eşitliğini sağlayan bir ad olsun. @thm:fnam-truth gereğince, “$\dot{f}$, $\check{A}$'dan $\check{B}$'ye bir fonksiyondur” önermesini zorlayan bir $p \in G$ vardır. $a \in A$ için şöyle tanımlayalım:
$$ F(a) = \{b \in B : \text{bir } q \le p \text{ koşulu şunu zorlar: } \dot{f}(\check{a}) = \check{b}\} . $$ {#eq:cnch-possible}
@thm:fnam-definability gereğince bu, $M$'de bir tanımdır. Demek ki $F \in M$.

*Doğru değer oradadır.* $b = f(a)$ olsun. Bir $r \in G$, $\dot{f}(\check{a}) = \check{b}$ eşitliğini zorlar. $q \in G$, $p$ ile $r$'nin ortak bir genişlemesi olsun. O zaman $q \le p$ olur ve $q$, $\dot{f}(\check{a}) = \check{b}$ eşitliğini zorlar. Demek ki $b \in F(a)$.

*Değerler az sayıdadır.* $M$'de çalışıyoruz. $a \in A$ elemanını sabit tutalım ve her $b \in F(a)$ için $\dot{f}(\check{a}) = \check{b}$ eşitliğini zorlayan bir $q_b \le p$ koşulu seçelim. $b \ne b'$ olsun. $q_b$ ile $q_{b'}$ koşullarının ortak bir genişlemesi, $\dot{f}$ fonksiyonunun $\check{a}$'da iki farklı değeri olmasını zorlardı. Demek ki $q_b \perp q_{b'}$. Dolayısıyla $q_b$ koşulları ikişer ikişer farklıdır ve $\{q_b : b \in F(a)\}$ bir antizincirdir. Bu antizincir ccc gereğince sayılabilirdir. Demek ki $F(a)$ sayılabilirdir.
:::

$G$ filtresi yalnızca $p$'nin seçiminde ortaya çıkar. Ondan sonra her şey $M$'de olur.

::: example ex:cnch-approximation (ccc varken ve yokken)
Bu kısmın başındaki $f$ fonksiyonu için boş koşul, $\dot{f}$'nin bir fonksiyon olduğunu zorlar ve her $n$ için $F(n) = \omega$ bırakır. Lemmanın söylediği gibi bu, sayılabilir bir kümedir.

Şimdi $g$, $\operatorname{Fn}(\omega, \omega_1^M)$ ile verilen, $\omega$'dan $\omega_1^M$ üzerine örten dönüşüm olsun. Her $p$ koşulu sonludur, bu yüzden sonlu sayıda $n$ dışında bütün $n$'ler için $g(n)$ değerini açık bırakır. Bu $n$'ler için olası değerler kümesi $\omega_1^M$'nin tamamıdır. Lemmadaki gibi bir $F$ olsaydı, $\omega_1^M$, $F(n)$ kümelerinin birleşimi olurdu. Bu, $M$'de sayılabilir kümelerin sayılabilir bir birleşimidir ve bu olanaksızdır. Demek ki lemma bu kısmi sıralı küme için yanlıştır. @prop:cnch-ccc içindeki madde 2 gereğince bu küme ccc'yi sağlamaz.
:::

## Kardinaller ve kofinaliteler aynı kalır

$M[G]$'de $\omega$'dan $\omega_1^M$ üzerine örten bir dönüşüm olduğunu varsayalım. Lemmaya göre $\omega_1^M$, her biri $M$'de sayılabilir olan sayılabilir çoklukta $F(n)$ kümesinin birleşimi olurdu ve bu kümelerin ailesi $M$'de olurdu. Bu olanaksızdır, çünkü $M$, sayılabilir kümelerin sayılabilir bir birleşiminin sayılabilir olduğunu bilir. Teoremin ispatı, bu akıl yürütmenin bütün düzenli kardinaller için yapılmış hâlidir.

::: theorem thm:cnch-ccc-cardinals (ccc'yi sağlayan kısmi sıralı kümeler kardinalleri korur)
$\mathbb{P} \in M$, $M$'de ccc'yi sağlasın ve $G$, $M$ üzerinde $\mathbb{P}$ için jenerik olsun.

1. Her $\lambda \in M$ limit ordinali için $\lambda$'nın kofinalitesi $M$'de ve $M[G]$'de aynıdır.
2. $M$ ile $M[G]$ aynı kardinallere sahiptir ve her $\alpha \in M$ ordinali için $\omega_\alpha^{M[G]} = \omega_\alpha^M$ olur.
:::

::: proof
*Adım 1: $M$'nin düzenli ve sayılamaz bir $\kappa$ kardinali $M[G]$'de düzenlidir.* $\delta < \kappa$ olsun ve $f \in M[G]$, $\delta$'dan $\kappa$'ya bir fonksiyon olsun. $f$'nin $\kappa$'da sınırlı olduğunu gösterelim. $A = \delta$ ve $B = \kappa$ alarak @lem:cnch-approximation içindeki gibi bir $F \in M$ alalım. $M$'de çalışıyoruz. Her $a < \delta$ için $F(a)$ kümesi $\kappa$'nın sayılabilir bir alt kümesidir. $\operatorname{cf} \kappa = \kappa > \omega$ olduğundan bu küme @lem:cof-bounded gereğince sınırlıdır. $h(a) < \kappa$, bu kümenin bütün elemanlarının üstünde kalan en küçük ordinal olsun. $\{h(a) : a < \delta\}$ kümesinin eleman sayısı $\kappa$'dan küçüktür, bu yüzden o da sınırlıdır; sınırı $\beta < \kappa$ olsun. Şimdi $f(a) \in F(a)$ olması, her $a < \delta$ için $f(a) < \beta$ verir.

Demek ki $M[G]$'de, bir $\delta < \kappa$ ordinalinden $\kappa$'ya giden hiçbir fonksiyon kofinal değildir. Dolayısıyla $M[G]$'de $\operatorname{cf} \kappa = \kappa$ olur. Bir kofinalite bir kardinaldir (@prop:cof-cof-cof), bu yüzden $\kappa$, $M[G]$'de düzenli bir kardinaldir.

*Adım 2: madde 1.* $\lambda \in M$ bir limit ordinal olsun ve $M$'de $\kappa = \operatorname{cf} \lambda$ olsun. $M$'de kesin artan ve kofinal bir $h: \kappa \to \lambda$ fonksiyonu vardır. Bu, $M[G]$'de de yine böyle bir fonksiyondur. $\lambda$ ile $\kappa$'nın $M[G]$'deki kofinalitelerini @lem:cof-any-map ile karşılaştıralım. $c: \delta \to \kappa$, $\kappa$'da kofinal ise $h \circ c$, $\lambda$'da kofinaldir. $c: \delta \to \lambda$, $\lambda$'da kofinal ise $a$'yı $h(\xi) \ge c(a)$ koşulunu sağlayan en küçük $\xi$'ye gönderen dönüşüm $\kappa$'da kofinaldir. Demek ki iki kofinalite $M[G]$'de eşittir. $M$'de $\kappa$ ya $\omega$'dır ya da düzenli ve sayılamaz bir kardinaldir. Her iki durumda da $M[G]$'de $\operatorname{cf} \kappa = \kappa$ olur: $\omega$ için bunun nedeni her geçişken modelde $\omega$ olmasıdır, öbür durumda ise neden adım 1'dir.

*Adım 3: madde 2.* $\kappa$, $M$'de bir kardinal değilse $M$'deki bir dönüşüm bunu gösterir ve bu dönüşüm $M[G]$'dedir. Demek ki $M[G]$'nin her kardinali $M$'nin bir kardinalidir. Karşıtı için $\kappa$, $M$'nin bir kardinali olsun. $\kappa \le \omega$ ise $\kappa$ her geçişken modelde bir kardinaldir. $\kappa$, $M$'de sayılamaz bir ardıl kardinal ise $M$'de düzenlidir (@thm:cof-successor-regular). Adım 1 gereğince $M[G]$'de bir kardinaldir. $\kappa$, $M$'de sayılamaz bir limit kardinal ise $M$'nin onun altındaki ardıl kardinallerinin en küçük üst sınırıdır. Bunlar $M[G]$'de kardinaldir ve kardinallerin en küçük üst sınırı bir kardinaldir.

Demek ki $M$ ile $M[G]$'nin sonsuz kardinalleri aynı sıradaki aynı ordinallerdir. Sonsuz bir $\omega_\alpha$ kardinalinin $\alpha$ numarası, onun bu sıradaki yeridir. Demek ki $\omega_\alpha^{M[G]} = \omega_\alpha^M$.
:::

$M$'de ccc'yi sağlayan bir kısmi sıralı küme için $\omega_1$ ve $\omega_2$'yi modeli belirtmeden yazabiliriz; $\aleph_\alpha$ için de aynısı geçerlidir.

::: example ex:cnch-preserved (Ne aynı kalır, ne kalmaz)
$M[G]$, $\operatorname{Fn}(\omega_2^M \times \omega, 2)$ ile elde edilsin. $\omega_1^M$ ve $\omega_2^M$ ordinalleri onun ilk iki sayılamaz kardinalidir ve $\omega_\omega^M$'nin kofinalitesi her iki modelde de $\omega$'dır. Ama *kuvvet kümelerinin büyüklükleri* değişebilir. $M$'de $\mathcal{P}(\omega) \cap M$ ile bir kardinal arasında birebir örten bir fonksiyon vardır ve bu fonksiyon $M[G]$'de de vardır. Yalnız, $\mathcal{P}(\omega) \cap M$ artık $\omega$'nın bütün alt kümelerinin kümesi değildir.
:::

::: pitfall
Teorem yalnızca bir yönde geçerlidir. $M$'de ccc'yi sağlamayan bir kısmi sıralı küme yine de bütün kardinalleri koruyabilir. Kısım 6.6'da ccc'yi sağlamayan ama $\omega_1$'i koruyan bir kısmi sıralı kümeyle karşılaşacağız. Sonraki bölümlerde de kardinallerin aynı kalmasının başka nedenlerini bulacağız.
:::

::: check chk:cnch-cardinals
1. Bu kısmın başındaki $f$ fonksiyonu için $p = \{((2, 0), 0), ((2, 1), 1), ((5, 3), 1)\}$ olsun. @eq:cnch-possible tanımının bu $p$ için verdiği $F(2)$ ve $F(5)$ kümelerini bulun.
2. @lem:cnch-approximation ispatında $M$'deki seçim aksiyomunu nerede kullanıyoruz?
3. $\mathbb{P}$'nin $M$'deki her antizincirinin orada en çok $\aleph_1$ elemanı olduğunu varsayın. $F(a)$ için hangi büyüklükler olasıdır? Teoremin 1. adımı $\kappa = \omega_1^M$ için ve $\kappa = \omega_2^M$ için yine işler mi?
4. $\mathbb{P}$, $M$'de ccc'yi sağlasın. $M[G]$, $M$'nin ordinallerinden oluşan ve $M$'nin $M$'de sayılabilir olan hiçbir kümesinin alt kümesi olmayan sayılabilir bir $X$ kümesi içerebilir mi?
:::
