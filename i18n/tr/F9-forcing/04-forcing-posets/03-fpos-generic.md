---
title: Jenerik filtreler
source: content/F9-forcing/04-forcing-posets/03-fpos-generic.md
source_hash: "5f149582"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Aynı $b$ kümesi birçok koşul dizisinden elde edilebilir. Bu kısım, dizinin yerine $b$ için doğru olan *bütün* koşulların kümesini koyar.

## Kümeden filtreye

$b = \{0, 2, 3\}$ kümesini ve onun $g: \omega \to 2$ fonksiyonunu alalım; burada ancak ve ancak $k \in b$ ise $g(k) = 1$ olur. $\operatorname{Fn}(\omega, 2)$ kümesinin $b$ için doğru olan koşulları $G_b = \{p : p \subseteq g\}$ kümesini oluşturur. Örneğin $\{(0, 1), (1, 0)\} \in G_b$ ve $\{(1, 1)\} \notin G_b$ olur. $G_b$ kümesinin üç özelliği vardır. Hiçbir şey söylemeyen koşul doğrudur. $p$, $b$ için doğruysa, daha zayıf olan her koşul da $b$ için doğrudur. Ayrıca $p$ ve $q$, $b$ için doğruysa, $p \cup q$ da $b$ için doğrudur.

::: definition def:fpos-generic (Filtreler ve jenerik filtreler)
$\mathbb{P}$ bir zorlama kısmi sıralı kümesi olsun. $\mathbb{P}$ üzerinde bir *filtre*, şu koşulları sağlayan bir $G \subseteq \mathbb{P}$ kümesidir:

1. $\mathbb{1} \in G$;
2. $p \in G$ ve $p \le q$ ise $q \in G$ olur;
3. $p, q \in G$ ise $r \le p$ ve $r \le q$ olacak şekilde bir $r \in G$ vardır.

$\mathcal{D}$, $\mathbb{P}$'nin yoğun alt kümelerinden oluşan bir küme olsun. Her $D \in \mathcal{D}$ için $G \cap D \ne \emptyset$ ise $G$ filtresine *$\mathcal{D}$-jenerik* denir.

$M$, ZFC'nin $\mathbb{P} \in M$ olan bir geçişken modeli olsun. $\mathbb{P}$'nin $D \in M$ olan her yoğun $D$ alt kümesi için $G \cap D \ne \emptyset$ koşulunu sağlayan, $\mathbb{P}$ üzerindeki bir $G$ filtresine $\mathbb{P}$ üzerinde, $M$ üzerine bir **jenerik filtre** (generic filter) denir. $G$, $M$ üzerine $\mathbb{P}$-jeneriktir de deriz.
:::

@fig:fpos-filter ikinci ve üçüncü özelliği gösteriyor. Ortak genişleme $r$'nin $G$'nin *içinde* olması gerektiğine dikkat edin. Bu yüzden bir filtrenin herhangi iki elemanı bağdaşır ve bir filtrenin her antizincirle en çok bir ortak elemanı vardır.

::: figure fig:fpos-filter {fig=f9-fpos-filter width=0.8}
Renkli gösterilen bir filtre. $p$ ve $q$ ile birlikte bir ortak genişleme $r$'yi, $r$ ile birlikte de $r$'nin üstündeki her şeyi içerir. $s$ ve $t$ koşulları filtrede değildir: $s$, $r$ ile bağdaşmaz; $t$ ise $r$'den daha güçlüdür ama hiçbir şey onu gerektirmez.
:::

Filtre sözcüğünü F3'ten biliyorsunuz. Bir $S$ kümesi üzerindeki [[set-filter]] (@def:club-filter), $S$'nin boş olmayan alt kümelerinin kapsama ile sıralanan ve en büyük elemanı $S$ olan kısmi sıralı kümesi üzerindeki bir filtreyle aynı şeydir.

## Modelin görebildikleri

Bu bölümün geri kalanında $M$, ZFC için bir [[countable-transitive-model]] olarak alınır. Kısım 1.7'de olduğu gibi bu, aksiyomların, akıl yürütme için yeterince uzun olan sonlu bir listesinin modeli demektir (@rem:absm-finite-list). $\mathbb{P}$ kısmi sıralı kümesi ve sıralaması $M$'nin elemanlarıdır.

“$D$ yoğundur” sözü iki biçimde okunabilir: $\mathbf{V}$'de doğru olabilir ya da $M$'de doğru olabilir. $D \in M$ için ikisi aynıdır. Gerçekten, “$D$, $\mathbb{P}$'de yoğundur” sözü $\forall p \in \mathbb{P}\ \exists d \in D\ (d \le p)$ formülüdür; burada $d \le p$, $(d, p)$ ikilisinin bağıntının bir elemanı olduğunu söyler. Bütün niceleyicilerin bir sınırı vardır, bu yüzden bu bir $\Delta_0$ formülüdür ve @thm:absm-delta-zero ile @prop:absm-basic-notions gereğince $M$ için mutlaktır. Aynı şekilde “zorlama kısmi sıralı kümesi”, “bağdaşan”, “antizincir”, “maksimal antizincir” (@lem:fpos-maximal-antichain içindeki 2 numaralı maddeyi kullanın), “ön yoğun”, “açık” ve “filtre” kavramları da mutlaktır. Ama yoğun kümelerin *topluluğu* mutlak değildir. Modelde $\mathbb{P}$'nin yalnızca sayılabilir çoklukta yoğun alt kümesi vardır ve $\mathbf{V}$'de daha fazlası olabilir.

$\operatorname{Fn}(I, J)$, $M$'de midir? $I, J \in M$ olsun. $I \times J$'nin her sonlu alt kümesi $M$'dedir, çünkü $M$ ikililer altında ve iki kümenin birleşimi altında kapalıdır. Bu yüzden $M$ ile $\mathbf{V}$'nin sonlu kısmi fonksiyonları aynıdır ve $\operatorname{Fn}(I, J)^M = \operatorname{Fn}(I, J)$ olur. $\kappa > \omega$ için bu genel olarak doğru değildir: $\operatorname{Fn}(I, J, \kappa)^M$, küçük kısmi fonksiyonlardan yalnızca $M$'nin elemanı olanları içerir.

## Varlık

::: lemma lem:fpos-rasiowa-sikorski (Rasiowa ve Sikorski)
$\mathbb{P}$ bir zorlama kısmi sıralı kümesi, $p \in \mathbb{P}$ ve $D_0, D_1, D_2, \dots$ kümeleri $\mathbb{P}$'nin yoğun alt kümeleri olsun. O zaman $\mathbb{P}$ üzerinde öyle bir $G$ filtresi vardır ki $p \in G$ olur ve her $n$ için $G \cap D_n \ne \emptyset$ olur.
:::

Buna **Rasiowa-Sikorski lemması** (Rasiowa-Sikorski lemma) denir. İspat, Kısım 4.1'deki inşadır.

::: proof
$p_0 = p$ olsun. $p_n$ seçilmişse, $p_{n + 1} \le p_n$ olacak şekilde bir $p_{n + 1} \in D_n$ seçin. Bu mümkündür, çünkü $D_n$ yoğundur. Art arda sonsuz sayıda seçim, bağımlı seçim ilkesini gerektirir (@def:cho-dependent-choice). $\mathbb{P}$ sayılabilirse, $\mathbb{P}$'nin sabit bir listesindeki ilk uygun koşulu alın; o zaman hiçbir seçim gerekmez. $p = p_0 \ge p_1 \ge p_2 \ge \cdots$ elde ederiz. $G = \{q \in \mathbb{P} : p_n \le q \text{, en az bir sayı için: } n\}$ olsun. O zaman $p \in G$ ve $p_{n + 1} \in G \cap D_n$ olur. $G$ kümesi $\mathbb{1}$'i içerir ve $\le$ geçişken olduğu için yukarı doğru kapalıdır. $m \le n$ olmak üzere $p_m \le q$ ve $p_n \le q'$ ise $p_n \le p_m \le q$ olur. Bu yüzden $p_n$, $q$ ile $q'$'nün $G$ içindeki bir ortak genişlemesidir.
:::

::: corollary cor:fpos-generic-exists (Jenerik filtreler vardır)
$M$, ZFC'nin bir sayılabilir geçişken modeli, $\mathbb{P} \in M$ bir zorlama kısmi sıralı kümesi ve $p \in \mathbb{P}$ olsun. O zaman $\mathbb{P}$ üzerinde, $M$ üzerine jenerik olan ve $p \in G$ koşulunu sağlayan bir $G$ filtresi vardır.
:::

::: proof
$\mathbb{P}$'nin $M$'nin elemanı olan yoğun alt kümelerinin kümesi $M$'nin bir alt kümesidir, bu yüzden sayılabilirdir. Bu kümeyi $D_0, D_1, \dots$ diye listeleyin ve @lem:fpos-rasiowa-sikorski sonucunu kullanın.
:::

$D_0, D_1, \dots$ listesi $\mathbf{V}$'de vardır, genel olarak $M$'de yoktur. Bu yüzden ispat, $G$'nin $M$'de olduğunu söylemez ve $G$ genellikle $M$'de değildir.

::: example ex:fpos-run (Beş istek)
$\operatorname{Fn}(\omega, 2)$ içinde şu beş yoğun $D_1, \dots, D_5$ kümesiyle çalışıyoruz:

1. 3 sayısı tanım kümesindedir.
2. 1 değeri $\ge 5$ olan bir yerde bulunur.
3. 1, 1, 0 değerleri art arda üç yerde bulunur.
4. Koşul, çift sayılar kümesinin fonksiyonunun bir parçası değildir.
5. 0 değeri, 1 değeri kadar sık bulunur.

Bir koşulu, değeri olmayan her yere bir nokta koyarak bir işaretler dizisi olarak yazarız. Bu süreç @fig:fpos-run ile gösterilmiştir.

| $n$ | $p_n$ | Neden |
|---|---|---|
| 0 | $\emptyset$ | başlangıç |
| 1 | ${\cdot}{\cdot}{\cdot}0$ | 3 tanım kümesindedir |
| 2 | ${\cdot}{\cdot}{\cdot}0{\cdot}1$ | 5'teki değer 1'dir |
| 3 | $1100{\cdot}1$ | 1, 1, 0 bloğu 0 yerinde başlar |
| 4 | $1100{\cdot}1$ | yapacak bir şey yok: 1'deki değer 1'dir ve 1 çift değildir |
| 5 | $110001$ | üç kez 0 ve üç kez 1 |

$D_5$ kümesi açık değildir, bu yüzden sonraki bir adım dengeyi bozabilir. Bunun önemi yoktur: filtre yine de $p_5$'i içerir.
:::

::: figure fig:fpos-run {fig=f9-fpos-run width=0.95}
Beş yoğun kümeye giren azalan bir koşul dizisi. $D_k$ satırındaki çubuklar $D_k$'de olan koşulları kaplar ve halka $p_k$'yi işaretler. İlk dört küme açıktır, bu yüzden dizi onların içinde kalır. $D_5$ kümesi açık değildir: $p_2$ onun içindedir, $p_3$ değildir.
:::

::: example ex:fpos-misses-one (Üç yoğun küme ve bir dördüncüsü)
$r = \{(0, 1), (1, 0), (2, 1)\}$ ve $G = \{p : p \subseteq r\}$ olsun. Bu, $\operatorname{Fn}(\omega, 2)$ üzerinde 8 elemanlı bir filtredir. $D_n = \{p : n \in \operatorname{dom}(p)\}$ yoğun kümeleriyle $n = 0, 1, 2$ için kesişir, $D_3$ ile kesişmez. Bu yüzden $\{D_0, D_1, D_2\}$-jeneriktir ama $\{D_0, D_1, D_2, D_3\}$-jenerik değildir.

Şimdi $a$, çift sayılar kümesinin fonksiyonu ve $G_a = \{p : p \subseteq a\}$ olsun. Bu filtre her $D_n$ ile kesişir. Ama $a$'dan en az bir yerde farklı olan koşulların yoğun kümesiyle kesişmez. $a \in M$ olduğu için bu yoğun küme $M$'dedir ve $G_a$, $M$ üzerine jenerik değildir.
:::

## Jenerik filtre modelin içinde midir?

::: example ex:fpos-three-conditions (İki kez karar verecek bir şeyi olmayan bir kısmi sıralı küme)
$a \perp b$ olmak üzere $\mathbb{P} = \{\mathbb{1}, a, b\}$ olsun. Yoğun bir küme $a$ ve $b$'yi içermek zorundadır, çünkü $a$'nın yalnız bir genişlemesi vardır, o da $a$'dır. Bu yüzden yoğun kümeler $\{a, b\}$ ve $\mathbb{P}$'dir. Üç filtre vardır: $\{\mathbb{1}\}$, $\{\mathbb{1}, a\}$ ve $\{\mathbb{1}, b\}$. Birincisi yoğun $\{a, b\}$ kümesiyle kesişmez. Öbür ikisi $M$ üzerine jeneriktir ve her ikisi de $M$'nin elemanıdır. Böyle bir kısmi sıralı küme $M$'ye hiçbir şey eklemez.
:::

Her zaman karar verilecek bir şey kalıyorsa sonuç farklıdır.

::: proposition prop:fpos-not-in-model (Jenerik filtre yenidir)
$\mathbb{P} \in M$, her koşulun bağdaşmayan iki genişlemesinin olduğu bir zorlama kısmi sıralı kümesi olsun ve $G$, $\mathbb{P}$ üzerinde, $M$ üzerine jenerik olsun. O zaman $G \notin M$ olur.
:::

::: proof
$G \in M$ olduğunu varsayalım. O zaman $D = \mathbb{P} \setminus G$ kümesi $M$'dedir. Bu küme yoğundur: $p \in \mathbb{P}$ olsun ve $q, r$, $p$'nin bağdaşmayan genişlemeleri olsun. Bir filtrenin iki elemanı her zaman bağdaşır, bu yüzden $q$ ile $r$'nin ikisi birden $G$'de olamaz. Dolayısıyla $q \in D$ veya $r \in D$ olur. Şimdi $G$, $M$ üzerine jeneriktir, bu yüzden $G \cap D \ne \emptyset$ olur. Ama $G$ ile $\mathbb{P} \setminus G$'nin ortak elemanı yoktur. Bu bir çelişkidir.
:::

$D$ isteği, Kısım 4.1'deki gibi “$G$'den farklı ol” der. İspat ayrıca, böyle bir kısmi sıralı küme üzerindeki hiçbir filtrenin $\mathbf{V}$'deki yoğun alt kümelerin *hepsiyle* kesişmediğini de gösterir: $M$'nin yerine $\mathbf{V}$'yi alın.

Varsayım gereklidir. $p \in \mathbb{P}$ koşulunun bağdaşmayan iki genişlemesi yoksa, $p$ ile bağdaşan koşullar, $M$'de olan ve bütün yoğun kümelerle kesişen bir filtre oluşturur (@exr:fpos-minimal).

::: pitfall
“$G$ bütün yoğun kümelerle kesişir” sözü tanım değildir. Atomsuz bir kısmi sıralı küme için hiçbir filtre bunu yapmaz. $M$ üzerine jenerik bir filtre, *$M$'nin elemanı olan* yoğun kümelerle kesişir. Bu yüzden önce yoğun kümenizin $M$'de olduğunu kontrol edin. Bunun için onu $M$'de, $M$'nin elemanlarından tanımlamak yeterlidir.
:::

::: check chk:fpos-generic
1. $\operatorname{Fn}(2, 2)$ üzerinde kaç filtre vardır ve bunların kaçı $M$ üzerine jeneriktir?
2. $G$, $\operatorname{Fn}(\omega, 2)$ üzerinde, $M$ üzerine jenerik olsun. Tam olarak 1000 elemanlı bir $p \in G$ var mıdır? 1 değerinin art arda 1000 yerde bulunduğu bir $p \in G$ var mıdır?
3. $D \in M$ yoğun ve açık olsun ve $G$, $M$ üzerine jenerik olsun. $\mathbb{P}$ atomsuz ise $G \cap D$'nin sonsuz sayıda elemanı olduğunu gösterin.
:::
