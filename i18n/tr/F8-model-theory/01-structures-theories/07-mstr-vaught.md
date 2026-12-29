---
title: Tek bir büyüklükte tek bir model
source: content/F8-model-theory/01-structures-theories/07-mstr-vaught.md
source_hash: "17b67d5b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonsuz bir modeli olan bir teorinin $\lvert \mathcal{L} \rvert$'den başlayarak her büyüklükte modeli vardır. Demek ki modelini izomorfizma farkıyla hiçbir zaman belirlemez. Umabileceğimizin en iyisi, verilen tek bir büyüklükte tek bir modeldir. Bu kısım bundan ne çıktığını gösterir ve standart örneklerde modelleri sayar.

## Vaught testi

@def:dfn-categorical tanımından hatırlayın: $T$'nin $\kappa$ büyüklüğünde bir modeli varsa ve $\kappa$ büyüklüğündeki bütün modelleri izomorfsa $T$, $\kappa$ büyüklüğünde kategoriktir, ya da *$\kappa$-kategoriktir*. F2 sıradaki teoremi sayılabilir diller için ispatlar. @cor:mstr-each-size ile aynı akıl yürütme bütün diller için işler.

::: theorem thm:mstr-vaught (Vaught testi)
$T$, bir modeli olan ve sonlu modeli olmayan bir $\mathcal{L}$-cümleleri kümesi olsun. $T$'nin bir $\kappa \geq \lvert \mathcal{L} \rvert$ kardinali için $\kappa$-kategorik olduğunu varsayalım. O zaman $T$ tamdır.
:::

::: proof
$T$'nin tam olmadığını varsayalım. O zaman ne $T \models \sigma$ ne de $T \models \neg \sigma$ olan bir $\sigma$ cümlesi vardır. Demek ki $T \cup \{\neg \sigma\}$'nın bir modeli vardır ve $T \cup \{\sigma\}$'nın bir modeli vardır. $T$'nin sonlu modeli olmadığından iki model de sonsuzdur. @cor:mstr-each-size gereğince iki kümenin sırasıyla $\kappa$ büyüklüğünde $\mathfrak{M}$ ve $\mathfrak{N}$ modelleri vardır. Bunlar $T$'nin modelleridir, dolayısıyla izomorftur. Ama $\sigma$, $\mathfrak{M}$ içinde yanlış, $\mathfrak{N}$ içinde doğrudur; bu bir çelişkidir.
:::

Sonlu modellerle ilgili koşul gereklidir (@exr:mstr-finite-models).

## Modelleri saymak

$I(T, \kappa)$, izomorf modeller bir sayılmak üzere, $T$'nin $\kappa$ büyüklüğündeki modellerinin sayısı olsun. Bütün ciltte geri dönecek olan dört örnek için sayarız. Her durumda teorinin yalnızca sonsuz modelleri vardır.

- $T_\infty$, sembolsüz dilde sonsuz kümelerin teorisidir. Aksiyomları her $n$ için en az $n$ eleman olduğunu söyler.
- Bir $K$ cismi için $T_K$, Kısım 1.1'deki $\mathcal{L}_K$ dilinde $K$ üzerindeki sonsuz vektör uzaylarının teorisidir. Sonsuz $K$ için bu, $0$'dan farklı uzaylar demektir. $\lvert \mathcal{L}_K \rvert = \max(\aleph_0, \lvert K \rvert)$ olur.
- $\operatorname{DLO}$, uç noktasız yoğun doğrusal sıralamaların teorisidir.
- $\operatorname{ACF}_p$, $p$ bir asal sayı ya da $0$ olmak üzere, karakteristiği $p$ olan cebirsel kapalı cisimlerin teorisidir.

::: proposition prop:mstr-spectra (Ana örneklerin modelleri)
$\kappa$ sonsuz bir kardinal olsun.

1. Bütün $\kappa$ için $I(T_\infty, \kappa) = 1$.
2. $K$ sonlu bir cisimse bütün $\kappa$ için $I(T_K, \kappa) = 1$.
3. $K$, $\aleph_\alpha$ büyüklüğünde bir cisimse $I(T_K, \kappa)$; $\kappa < \aleph_\alpha$ için $0$, $\kappa = \aleph_\alpha$ için $\aleph_0 + \lvert \alpha \rvert$, $\kappa > \aleph_\alpha$ için de $1$'dir.
4. $I(\operatorname{DLO}, \aleph_0) = 1$ ve $\kappa > \aleph_0$ için $I(\operatorname{DLO}, \kappa) \geq 2$.
5. $I(\operatorname{ACF}_p, \aleph_0) = \aleph_0$ ve $\kappa > \aleph_0$ için $I(\operatorname{ACF}_p, \kappa) = 1$.

Bu teorilerin hepsi tamdır.
:::

::: proof
*Madde 1.* $\kappa$ büyüklüğündeki iki küme arasındaki herhangi bir birebir örten dönüşüm bir izomorfizmadır.

*Madde 2 ve 3.* $K$ üzerindeki bir vektör uzayını, bir tabanının $\delta$ büyüklüğü izomorfizma farkıyla belirler (@thm:fld-basis-exists, @thm:fld-free-on-basis) ve farklı $\delta$'lar izomorf olmayan uzaylar verir (@thm:fld-dimension-invariant). Her $\delta$ kardinali ortaya çıkar. $\delta$ sonluysa uzayın $\lvert K \rvert^\delta$ elemanı vardır. $\delta$ sonsuzsa bir vektör, taban vektörlerinin sonlu bir kümesiyle ve her biri için sıfırdan farklı bir katsayıyla verilir, dolayısıyla uzayın $\max(\lvert K \rvert, \delta)$ elemanı vardır.

$K$ sonlu olsun. Sonsuz bir uzayın $\delta$'sı sonsuzdur ve büyüklüğü $\delta$'dır. Demek ki $\kappa$ büyüklüğünde tek bir uzay vardır: $\delta = \kappa$ olan uzay. $\lvert K \rvert = \aleph_\alpha$ olsun. Sonlu $\delta \geq 1$ için büyüklük $\aleph_\alpha$, sonsuz $\delta$ için ise $\max(\aleph_\alpha, \delta)$'dır. Hiçbir büyüklük $\aleph_\alpha$'nın altında değildir. $\kappa > \aleph_\alpha$ büyüklüğü için $\delta = \kappa$ olmalıdır. $\aleph_\alpha$ büyüklüğüne $\delta = 1, 2, 3, \dots$ ile ve $\beta \leq \alpha$ için $\delta = \aleph_\beta$ ile ulaşılır. Bunlar $\aleph_0 + \lvert \alpha \rvert$ olanaktır.

*Madde 4.* Sayılabilir durum Cantor teoremidir (@thm:dfn-cantor). $\kappa$ sayılamaz olsun. $P = \kappa \times \mathbb{Q}$, sözlük sıralamasıyla alınsın: $\alpha < \beta$ ise ya da $\alpha = \beta$ ve $q < r$ ise $(\alpha, q) < (\beta, r)$. Bu sıralama yoğundur, çünkü her $\{\alpha\} \times \mathbb{Q}$ kümesi yoğundur ve $\alpha < \beta$ için $(\alpha, q) < (\alpha, q + 1) < (\beta, r)$ olur. Uç noktası yoktur, çünkü hiçbir $\{\alpha\} \times \mathbb{Q}$ kümesinin uç noktası yoktur. Büyüklüğü $\kappa \cdot \aleph_0 = \kappa$'dır. $(\alpha, q)$'nun altındaki noktalar $(\alpha + 1) \times \mathbb{Q}$ içindedir. Bu kümenin büyüklüğü en çok $\lvert \alpha \rvert + \aleph_0 < \kappa$'dır. $P^*$, aynı kümenin ters çevrilmiş sıralamayla hâli olsun; bu da bir modeldir. $(\alpha, q)$'nun $P^*$ içinde altındaki noktalar, $P$ içinde üstündeki noktalardır. Bunlar bütün $\beta > \alpha$ için $\{\beta\} \times \mathbb{Q}$ kümelerini içerir, dolayısıyla sayıları $\kappa$'dır. $P$'den $P^*$'a bir izomorfizma, bir noktanın altındaki noktaları görüntüsünün altındaki noktalara götürürdü, oysa bu kümelerin büyüklükleri farklıdır. Demek ki $P$ ile $P^*$ izomorf değildir.

*Madde 5.* $k$ asal cisim, yani $\mathbb{Q}$ ya da $\mathbb{F}_p$ olsun. Karakteristiği $p$ olan cebirsel kapalı bir $F$ cismini, $k$ üzerindeki bir $B$ aşkınlık tabanının $\delta$ büyüklüğü izomorfizma farkıyla belirler (@prop:aclo-closed-isomorphic) ve $\delta$, $B$'ye bağlı değildir (@thm:aclo-degree-invariant). Her $\delta$ kardinali ortaya çıkar: $k$ üzerinde $\delta$ değişkenli bir rasyonel fonksiyonlar cisminin bir cebirsel kapanışını (@thm:aclo-existence) alın. $k(B)$ cisminin büyüklüğü en çok $\aleph_0 + \delta$'dır. Demek ki $k(B)$ üzerinde en çok $\aleph_0 + \delta$ polinom vardır ve $F$'nin her elemanı, bunlardan birinin sonlu sayıda kökünden biridir. $F$ sonsuz olduğundan ve $B$'yi içerdiğinden büyüklüğü $\max(\aleph_0, \delta)$'dır. Demek ki $\aleph_0$ büyüklüğüne $\delta = 0, 1, 2, \dots$ ile ve $\delta = \aleph_0$ ile, sayılamaz bir $\kappa$ büyüklüğüne ise yalnızca $\delta = \kappa$ ile ulaşılır.

*Tamlık.* Teorilerin modelleri vardır ve sonlu modelleri yoktur. @thm:mstr-vaught gereğince, en az dilin büyüklüğü kadar olan ve tek bir modelin bulunduğu bir büyüklük bulmak yeter. $T_\infty$, $K$ sonlu iken $T_K$ ve $\operatorname{DLO}$ için $\aleph_0$'ı alın. $K$ sonsuz iken $T_K$ için $\lvert K \rvert$'den sonraki ilk kardinali, $\operatorname{ACF}_p$ için de $\aleph_1$'i alın.
:::

Demek ki, Kısım 1.1'in öne sürdüğü gibi, $\mathcal{L}_K$'nin bir cümlesi $\mathbb{Q}$ üzerinde bir doğruyu bir düzlemden ayırt edemez.

## Dört örüntü

Sayılabilir bir dil için $\aleph_0$ ve $\aleph_1$ büyüklüklerinin her birinde bir model ya da birçok model olabilir. Yukarıdaki örnekler dört birleşimden üçünü gösterir.

::: example ex:mstr-many-many (İki büyüklükte de birçok model)
$\mathcal{L}$'de bir tekli $P$ yüklemi ve $c_0, c_1, c_2, \dots$ sabitleri bulunsun. $T_P$; $c_n$'lerin birbirinden farklı olduğunu ve $P$ içinde bulunduğunu, $P$'nin dışında da sonsuz sayıda eleman olduğunu söylesin. Bir modeli, $P$ içindeki adsız noktaların $u$ sayısı ve $P$ dışındaki noktaların $w \geq \aleph_0$ sayısı izomorfizma farkıyla verir. Büyüklüğü $\aleph_0 + u + w$'dir.

- Büyüklük $\aleph_0$: $w = \aleph_0$ ve $u \in \{0, 1, 2, \dots, \aleph_0\}$. Bunlar $\aleph_0$ modeldir.
- Büyüklük $\aleph_1$: ya $w = \aleph_1$ ve $u \in \{0, 1, 2, \dots, \aleph_0, \aleph_1\}$ ya da $w = \aleph_0$ ve $u = \aleph_1$. Yine $\aleph_0$ model.

Tek modeli olan hiçbir büyüklük yoktur, bu yüzden Vaught testini $T_P$'nin kendisine uygulayamayız. Ama bir $\sigma$ cümlesi yalnızca sonlu sayıda sabit içerir; bunlar, diyelim, $c_0, \dots, c_{k - 1}$ arasından bazılarıdır. $P$'nin ve bu $k$ sabitin bulunduğu dilde $T_{P,k}$; $k$ sabitin birbirinden farklı olduğunu ve $P$ içinde bulunduğunu, $P$'nin içinde sonsuz sayıda, dışında da sonsuz sayıda eleman olduğunu söylesin. $T_{P,k}$, $T_P$'den çıkar. Sonlu modeli yoktur ve tam olarak bir sayılabilir modeli vardır. Demek ki tamdır ve $\sigma$'ya karar verir. Dolayısıyla $T_P$ tamdır.
:::

::: example ex:mstr-spectra-table (Bir tabloda spektrumlar)
$\kappa \mapsto I(T, \kappa)$ fonksiyonu $T$'nin *spektrumudur*. En küçük iki sonsuz büyüklük için önerme ve son örnek şu tabloyu verir.

| Teori | $\aleph_0$ | $\aleph_1$ | Bir modeli ne belirler |
|---|---|---|---|
| sonsuz kümeler | $1$ | $1$ | büyüklüğü |
| $\mathbb{F}_q$ üzerinde sonsuz vektör uzayları | $1$ | $1$ | boyutu |
| $\mathbb{Q}$ üzerinde vektör uzayları, $0$ hariç | $\aleph_0$ | $1$ | boyutu |
| $\lvert K \rvert = \aleph_1$ olan $K$ üzerinde vektör uzayları, $0$ hariç | $0$ | $\aleph_0$ | boyutu |
| $\operatorname{ACF}_p$ | $\aleph_0$ | $1$ | aşkınlık derecesi |
| $\operatorname{DLO}$ | $1$ | $2^{\aleph_1}$ | bu kadar basit bir değişmez yok |
| $T_P$ | $\aleph_0$ | $\aleph_0$ | $u$ ve $w$ sayıları |

$2^{\aleph_1}$ değeri, sayılabilir bir dil için olabilecek en büyük değerdir (@exr:mstr-many-orders). @fig:mstr-spectra, sayılabilir bir dildeki teorileri iki sütuna göre ayırır.
:::

::: figure fig:mstr-spectra {fig=f8-mstr-spectra width=0.95}
Sayılabilir bir dildeki tam teoriler için dört örüntü. Sütunlar: $\aleph_0$ büyüklüğünde bir ya da birçok model. Satırlar: $\aleph_1$ büyüklüğünde bir ya da birçok model. Her hücrede bir örnek ve iki model sayısı vardır.
:::

## Kilometre taşı

Tabloda, $\aleph_1$ büyüklüğünde tek modeli olan her teorinin daha büyük her büyüklükte de tek modeli vardır. Łoś 1954'te bu türden örnekler verdi. Sayılamaz bir büyüklükte tek modeli olan bir teorinin daha büyük her büyüklükte ve ayrıca daha küçük her sayılamaz büyüklükte de tek modeli olup olmadığını sordu [@los1954]. Morley 1965'te cevap verdi [@morley1965].

*Morley teoremi.* $T$ sayılabilir bir dilde tam bir teori olsun. $T$ bir sayılamaz $\kappa$ için $\kappa$-kategorik ise her sayılamaz $\kappa$ için $\kappa$-kategoriktir.

Bunu Bölüm 11 ispatlar. İspat her modelde yapısız bir küme, bir vektör uzayı ya da bir cisim gibi davranan bir parça bulur: bu parçanın bir boyutu vardır ve modeli bu boyut belirler.

::: check chk:mstr-vaught
1. $T_{\mathbb{Q}}$'nun $\aleph_2$ büyüklüğünde kaç modeli vardır? $\lvert \mathbb{R} \rvert = \aleph_2$ ise $T_{\mathbb{R}}$'nin kaç modeli vardır?
2. Her $x$ için $x + x = 0$ olan sonsuz grupların teorisi tamdır. Bunu @prop:mstr-spectra önermesinin hangi maddesi gösterir?
3. @thm:mstr-vaught neden $\lvert K \rvert = \aleph_1$ iken $T_K$'ye ve $\kappa = \aleph_0$'a uygulanamaz?
:::
