---
title: "İşaretlerle hesap yapmak"
source: content/F8-model-theory/06-real-closed-fields/09-rcfm-computing.md
source_hash: "e7243499"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:rcfm-tarski ispatı niceleyicisiz bir formülün var olduğunu gösterir, ama onun nasıl bulunacağını söylemez. Bu kısmın yöntemi Cohen'e dayanır [@cohen1969] ve yalnızca katsayıları kullanır. Bir polinomlar listesinin doğrunun tamamındaki işaretlerinin bir tablosunu yapar ve köklerin sayısal değerlerini gerektirmez.

## İşaret tabloları

::: definition def:rcfm-sign-table
$R$ gerçek kapalı ve $p_1, \dots, p_m \in R[x]$ olsun. $r_1 < \dots < r_k$, sabit olmayan $p_i$'lerin $R$ içindeki kökleri olsun. *Hücreler*, $r_1, \dots, r_k$ noktaları ile $(-\infty, r_1)$, $(r_1, r_2)$, $\dots$, $(r_k, \infty)$ açık aralıklarıdır; $k = 0$ ise $R$ doğrusudur. @cor:rcfm-intermediate sonucunun 3. maddesi gereğince her $p_i$'nin her hücrede tek bir işareti vardır. Listenin *işaret tablosu*, soldan sağa hücrelerin dizisidir; her hücre, $p_1, \dots, p_m$'nin onun üzerindeki $-1$, $0$ ya da $1$ işaretlerini taşır.
:::

Tablo $r_j$ sayılarını içermez. Sonlu bir kelimedir, dolayısıyla bir program onu yazabilir ve iki gerçek kapalı cismin tablosu aynı olabilir.

::: example ex:rcfm-table (Üç polinom)
$x$, $x - 1$ ve $x^2 - x$ için kökler $0$ ve $1$'dir. Tablo aşağıdadır.

| | $(-\infty, 0)$ | $0$ | $(0, 1)$ | $1$ | $(1, \infty)$ |
| --- | --- | --- | --- | --- | --- |
| $x$ | $-$ | $0$ | $+$ | $+$ | $+$ |
| $x - 1$ | $-$ | $-$ | $-$ | $0$ | $+$ |
| $x^2 - x$ | $+$ | $0$ | $-$ | $0$ | $+$ |
:::

@fig:rcfm-table üç grafiği ve beş hücreyi gösterir.

::: figure fig:rcfm-table {fig=f8-rcfm-table width=0.85}
@ex:rcfm-table örneğindeki üç polinomun $[-0.6, 1.6]$ üzerindeki grafikleri. Beş hücre eksenin altında işaretlenmiştir ve her hücrede $x^2 - x$'in işareti yazılıdır.
:::

Analizden bir olgu, gerçek kapalı cisimlere uygun bir biçimde gerekir. @exr:rcfm-rolle alıştırmasındaki ortalama değer teoremi gereğince, $(a, b)$ üzerinde $p' > 0$ ise $a \leq u < v \leq b$ için $p(u) < p(v)$ olur, çünkü bir $t \in (u, v)$ için $p(v) - p(u) = p'(t)(v - u)$'dur. Alıştırmanın çözümü bunu, limit kullanmadan @cor:rcfm-intermediate sonucundan ispatlar.

## Algoritma

$\operatorname{sgn} a$, $a$'nın $-1$, $0$ ya da $1$ işareti olsun.

::: algorithm alg:rcfm-cohen-hormander (Cohen ve Hörmander'in işaret tablosu)
Girdi: $R[x]$ içindeki polinomların bir $L$ listesi. Çıktı: $L$'nin işaret tablosu.

1. $L$'nin her üyesi sabitse, sabitlerin işaretleriyle birlikte tek bir hücreyi, yani doğruyu döndürün.
2. $p$, $L$'nin derecesi en büyük olan bir üyesi, $d \geq 1$ de bu derece olsun. $L'$, $L$'nin öteki üyelerinin ve $p'$'nün listesi olsun. $p$'nin, bu polinomların sabit olmayan her birine bölümünden kalanı $L'$'ye ekleyin.
3. $L'$'nin işaret tablosunu bu algoritmayla hesaplayın.
4. $L$'nin sabit olmayan başka bir $q$ üyesi ya da sabit olmayan $q = p'$, bu tablonun bir noktasında sıfır oluyorsa o noktaya *bilinen* nokta deyin. Bilinen bir noktada, $r$ kalanı $L'$ içinde olmak üzere $p = sq + r$'dir, dolayısıyla orada $\operatorname{sgn} p = \operatorname{sgn} r$ olur ve bu işaret tablodadır.
5. $-\infty$'da $p$'nin işareti, $c$ baş katsayı olmak üzere $(-1)^d \operatorname{sgn} c$'dir, $\infty$'da ise $\operatorname{sgn} c$'dir. $-\infty$, bilinen noktalar ve $\infty$ listesindeki iki komşu arasına, $p$'nin iki uçtaki işaretleri zıtsa ve $0$ değilse yeni bir nokta koyun. O zaman $p$'nin işareti yeni noktadan önce sol ucun işareti, yeni noktada $0$, ondan sonra sağ ucun işaretidir. Yeni nokta yoksa $p$'nin aralıktaki işareti, $0$ olmadığı bir uçtaki işaretidir.
6. $L'$'nin tablosunun, $L$'nin sabit olmayan bir üyesinin kökü olmayan noktalarını atın ve çevrelerindeki aralıkları birleştirin. $L$'nin öteki üyelerinin işaretlerini $L'$'nin tablosundan okuyun ve sonucu döndürün.
:::

::: theorem thm:rcfm-cohen-hormander
Algoritma durur ve $L$'nin işaret tablosunu döndürür. Her adım yalnızca katsayılar üzerinde cisim işlemlerini ve sonuçların işaretlerini kullanır.
:::

::: proof
*Durur.* Bir $L$ listesi için $n_j$, derecesi $j$ olan üyelerinin sayısı olsun. En az en büyük derece kadar olan bir $D$ sabitleyin ve $(n_D, \dots, n_1)$ kelimelerini sözlük sırasında karşılaştırın. 2. adımda, derecesi $d$ olan $p$ üyesinin yerine $p'$ ve kalanlar geçer. Her kalanın derecesi, bölenin en çok $d$ olan derecesinden küçüktür. Demek ki $n_d$, $1$ azalır ve yalnızca $j < d$ olan $n_j$'ler değişir. Böyle kelimelerin sonsuz bir azalan dizisi yoktur, çünkü $n_D$ yalnızca sonlu kez azalabilir, sonra $n_{D-1}$ ve böyle devam eder.

*Doğrudur.* Aynı sıra boyunca tümevarım kullanırız. $L'$'nin sabit olmayan üyelerinin bütün kökleri, onun tablosunun noktalarıdır. Bilinen noktalar $p'$'nün ve $L$'nin sabit olmayan öteki üyelerinin bütün köklerini içerir. $a < b$ komşu bilinen noktalar olsun; $a$, $-\infty$ olabilir, $b$ de $\infty$ olabilir. O zaman $p'$'nün $(a, b)$ içinde kökü yoktur. Demek ki @cor:rcfm-intermediate sonucunun 3. maddesi gereğince orada tek bir işareti vardır. Ortalama değer teoremi gereğince $p$, $(a, b)$ üzerinde, $a$ ve $b$ nokta ise $[a, b]$ üzerinde de kesin monotondur. Demek ki $p$'nin $(a, b)$ içinde en çok bir kökü vardır; $a$'da ya da $b$'de $0$ ise hiç kökü yoktur. İki uçta birden $0$ olamaz. @lem:rcfm-root-bound gereğince $\infty$'da $p(x)$'in işareti bütün büyük $x$'ler için $c$'nin işaretidir, $-\infty$'da ise $(-1)^d \operatorname{sgn} c$'dir. İki uçtaki işaretler zıtsa ve $0$ değilse @cor:rcfm-intermediate sonucunun 2. maddesi gereğince $p$'nin bir kökü vardır. Öyle değilse $p$'nin orada kökü yoktur. $L$'nin öteki üyelerinin $(a, b)$ içinde kökü yoktur, dolayısıyla işaretleri, $L'$'nin tablosunun $a$'dan sonraki ilk aralıkta verdiği işarettir. Demek ki 5. ve 6. adımlar, $L$'nin üyelerinin bütün köklerini sıralarıyla ve bütün işaretlerle verir. Her adımda yalnızca, $0$ olmayan baş katsayılara böleriz.
:::

İspat daha fazlasını verir. Sonuç yalnızca, $L$'nin katsayılarının sonlu sayıda rasyonel ifadesinin işaretlerine bağlıdır. Algoritmanın katsayıları $\mathbb{Q}$ içinde olan bir liste için döndürdüğü tablo, @cor:rcfm-sturm-line sonucunun tek bir polinom için söylediği gibi, her gerçek kapalı cisimde aynıdır.

Go'da $L$'den $L'$'ye giden adım kısadır.

```go file=examples/F8/rcf/rcfm_cohen.go region=step
// The new list: the other members, p', and the remainders of p after
// division by each of these that is not constant.
var others []int
var list []Poly
for i, q := range ps {
    if i != top {
        others = append(others, i)
        list = append(list, q)
    }
}
list = append(list, p.Deriv())
k := len(list)
rem := make([]int, k)
for j := 0; j < k; j++ {
    rem[j] = -1
    if list[j].Deg() >= 1 {
        rem[j] = len(list)
        list = append(list, p.Rem(list[j]))
    }
}
sub := SignTable(list)
```

`rcf` paketinde Sturm zinciri, bir aralıktaki köklerin sayısı ve kökleri ayıran aralıklar da vardır. Testleri $x^3 - 3x + 1$'in üç kökünü, @ex:rcfm-quartic örneğindeki koşulu $425$ tane $(a, b)$ çiftinden oluşan bir ızgarada ve $\lvert b \rvert, \lvert c \rvert \leq 6$ için $x^2 + bx + c$'nin kök sayısını kontrol eder.

## Parametreler

Şimdi katsayılar, $\mathbb{Q}$ üzerinde $y = (y_1, \dots, y_n)$'nin polinomları olsun. Algoritma her üyenin derecesini ve 4. ile 5. adımlardaki ifadelerin işaretlerini gerektirir. Her bölmeden önce, $y$'nin bir polinomu olan baş katsayının işaretine göre durumlara ayırın. Bu $0$ ise o terimi atın ve daha küçük bir dereceyle devam edin. Durumlar sonlu bir ağaç oluşturur: her dal algoritmanın bir çalıştırmasıdır ve durur. Her ifade, paydası o dalda $0$ olmayan baş katsayıların bir çarpımı olan bir kesirdir. Paydanın karesiyle çarpın; böylece her test, $y$'nin bir polinomunun işaretidir.

Demek ki bir dal, işaret koşullarının bir $\beta(y)$ tümel evetlemesidir ve onun üzerinde tablo sabittir. O zaman $\varphi$ niceleyicisiz olmak üzere $\exists x \, \varphi(x, y)$, her gerçek kapalı cisimde, tablosunda $\varphi$'yi sağlayan bir hücre bulunan $\beta$'ların tikel evetlemesine denktir. Bu, @thm:rcfm-tarski teoreminin yeni bir ispatı ve bir algoritmadır. İç içe niceleyiciler için en içteki niceleyiciden başlayın ve $\forall$ yerine $\neg \exists \neg$ yazın. `rcf` paketinde yalnızca parametresiz durum vardır.

## Ne kadar sürer

Durumların ağacı hızla büyür. Daha iyi bir yöntem olan, Collins'in silindirik cebirsel ayrışımı [@collins1975], Bölüm 13'ün konusudur. Yine de en kötü durumda hiçbir yöntem hızlı olamaz.

::: theorem thm:rcfm-doubly-exponential (Davenport ve Heintz, yalnızca ifade)
$\mathcal{L}_{\mathrm{or}}$ formüllerinin şu özelliği taşıyan bir dizisi vardır: bunlara denk olan niceleyicisiz formüllerin her dizisinde büyüklük çift üstel olarak büyür.
:::

Bu, [@basu2014, Kısım 2.1.3] derlemesinin betimlediği biçimiyle [@davenportheintz1988] makalesinin sonucudur. Bu formüllerde niceleyici değişimlerinin sayısı değişken sayısına göre doğrusaldır. Formüller, büyüklük ölçüsü ve sabitler makalededir.

::: check chk:rcfm-computing

1. $x^2 - 2$ ve $x - 1$'in işaret tablosunu elle ya da algoritmayla yapın.
2. 2\. adımda $L'$ içine yalnızca $p'$'yü koymak neden yetmez?
3. Yalnızca sabitlerden oluşan bir listenin tablosu neye benzer ve bir niceleyicili hangi formüle karar verir?
:::
