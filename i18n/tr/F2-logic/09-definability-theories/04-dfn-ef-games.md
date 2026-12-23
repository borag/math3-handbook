---
title: Ehrenfeucht-Fraïssé oyunları
source: content/F2-logic/09-definability-theories/04-dfn-ef-games.md
source_hash: "2ed960f3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Elemanter denklik, iki yapının aynı cümleleri sağlayıp sağlamadığını sorar. Sonsuz sayıda cümle vardır, bu yüzden onları tek tek kontrol edemeyiz. Bu kısım cümlelerin yerine iki oyuncu arasında bir oyun koyar ve bir cümlenin niceleyicilerini oyunun turlarıyla sayar. Bu kısımda $\mathcal{L}$ dilinde yalnızca bağıntı sembolleri vardır, bu yüzden terimleri değişkenlerdir.

## Niceleyici derecesi

::: definition def:dfn-quantifier-rank (Niceleyici derecesi)
Bir $\varphi$ formülünün **niceleyici derecesi** (quantifier rank), Bölüm 5'teki niceleyici derinliği $\operatorname{qd}(\varphi)$ olarak tanımlanır: iç içe niceleyicilerin en büyük sayısı. $\mathfrak{A}$ ve $\mathfrak{B}$ niceleyici derecesi en çok $n$ olan aynı cümleleri sağlıyorsa $\mathfrak{A} \equiv_n \mathfrak{B}$ yazarız.
:::

Yani ancak ve ancak her $n$ için $\mathfrak{A} \equiv_n \mathfrak{B}$ ise $\mathfrak{A} \equiv \mathfrak{B}$ olur. $\forall x \, \forall y \, (x < y \to \exists z \, (x < z \wedge z < y))$ cümlesinin derecesi $3$'tür. $(\exists x \, P(x) \wedge \exists y \, \neg P(y))$ cümlesinin derecesi $1$'dir, çünkü niceleyicileri iç içe değil, yan yanadır.

::: lemma lem:dfn-finitely-many (Her derecede sonlu sayıda formül)
$\mathcal{L}$ sonlu ve yalnızca bağıntı sembollerinden oluşan bir dil olsun, $k, n \geq 0$ olsun. Mantıksal denklik farkıyla, serbest değişkenleri $x_1, \dots, x_k$ arasında olan ve derecesi en çok $n$ olan formüller sonlu sayıdadır.
:::

::: proof
$n$ üzerinde tümevarımla. $n = 0$ için $x_1, \dots, x_k$ değişkenlerinde atomik formüller sonlu sayıdadır, çünkü $\mathcal{L}$ sonludur ve her terim bir değişkendir. Bunların sayısı $m$ olsun. Niceleyicisiz bir formül bu atomik formüllerin önerme bileşimidir ve doğruluk değeri yalnızca $m$ atomun doğruluk değerlerine bağlıdır. Bu yüzden @thm:bool-normal-form ispatındaki argümanla, denklik farkıyla en çok $2^{2^m}$ böyle formül vardır.

$n + 1$ için, derecesi en çok $n + 1$ olan bir formül; atomik formüllerin ve derecesi en çok $n$ olan $\psi$ için $\exists y \, \psi$ ile $\forall y \, \psi$ formüllerinin önerme bileşimidir. @prop:fol-renaming gereğince $y = x_{k + 1}$ alabiliriz. Tümevarım gereğince, $x_1, \dots, x_{k + 1}$ değişkenlerinde böyle $\psi$ formülleri denklik farkıyla sonlu sayıdadır. Dolayısıyla $\exists x_{k + 1} \, \psi$ ve $\forall x_{k + 1} \, \psi$ formülleri de sonlu sayıdadır. Bunların önerme bileşimleri de denklik farkıyla yine sonlu sayıdadır.
:::

## Oyun

$\mathfrak{A}$ ve $\mathfrak{B}$ iki $\mathcal{L}$-yapısı olsun ve $n \geq 0$ olsun. $n$ turluk oyunun iki oyuncusu vardır: *Bozan* ve *Kopyalayan*. Her turda Bozan yapılardan birini ve onun bir elemanını seçer, Kopyalayan da öbür yapının bir elemanıyla karşılık verir. $n$ turdan sonra $a_1, \dots, a_n \in A$ ve $b_1, \dots, b_n \in B$ elemanları vardır. Burada $a_i$ ve $b_i$, $i$. turda seçilmiştir. Bozan yapılar arasında bir fark göstermeye çalışır, Kopyalayan ise bu farkı gizlemeye çalışır.

$\{a_1, \dots, a_k\} \subseteq A$ sonlu kümesinden $B$'ye giden ve $p(a_i) = b_i$ olan bir $p$ dönüşümü, iki koşul sağlandığında *kısmi izomorfizma*dır. Birincisi, ancak ve ancak $b_i = b_j$ ise $a_i = a_j$ olur. İkincisi, argüman sayısı $r$ olan her $R$ bağıntı sembolü ve bütün indisler için, ancak ve ancak $\mathfrak{B} \models R[b_{i_1}, \dots, b_{i_r}]$ ise $\mathfrak{A} \models R[a_{i_1}, \dots, a_{i_r}]$ olur. Başka bir deyişle, $a_1, \dots, a_k$ ve $b_1, \dots, b_k$ elemanları $x_1, \dots, x_k$ değişkenlerindeki aynı atomik formülleri sağlar.

::: definition def:dfn-ef-game (Ehrenfeucht-Fraïssé oyunu)
$\mathfrak{A}$ ve $\mathfrak{B}$ üzerindeki $n$ turluk **Ehrenfeucht-Fraïssé oyunu**nda (Ehrenfeucht-Fraïssé game), sonunda $a_i \mapsto b_i$ bir kısmi izomorfizma ise Kopyalayan oyunu kazanır. $a \in A^k$ ve $b \in B^k$ için şu iki koşul sağlanıyorsa Kopyalayan $(a, b)$ konumundan $n$ *tur kalmışken kazanır*:

1. $a_i \mapsto b_i$ dönüşümü bir kısmi izomorfizmadır; ve
2. $n > 0$ ise, her $a' \in A$ için bir $b' \in B$ ve her $b' \in B$ için bir $a' \in A$, Kopyalayan $(a a', b b')$ konumundan $n - 1$ tur kalmışken kazanacak biçimde vardır.

Burada $a a'$, $a$ demetinin ardından $a'$ gelen demettir. Kopyalayan boş konumdan $n$ tur kalmışken kazanıyorsa $n$ turluk *oyunu kazanır* ve bunu $\mathfrak{A} \sim_n \mathfrak{B}$ ile yazarız.
:::

İkinci madde Kopyalayan için kazanan bir stratejinin ne olduğunu söyler: Bozan'ın her hamlesine, kazanılmış bir konumu koruyan bir karşılık. Bir kısmi izomorfizmanın kısıtlaması da kısmi izomorfizmadır. Bu yüzden 1. maddenin her turda kontrolü, sondaki kontrolün ötesinde bir şey eklemez.

::: theorem thm:dfn-ef (Ehrenfeucht-Fraïssé teoremi)
$\mathfrak{A}$ ve $\mathfrak{B}$, yalnızca bağıntı sembollerinden oluşan bir dil için yapılar olsun, $a \in A^k$, $b \in B^k$ ve $n \geq 0$ olsun.

1. Kopyalayan $(a, b)$ konumundan $n$ tur kalmışken kazanıyorsa, derecesi en çok $n$ olan her $\varphi(x_1, \dots, x_k)$ formülü için ancak ve ancak $\mathfrak{B} \models \varphi[b]$ ise $\mathfrak{A} \models \varphi[a]$ olur.
2. $\mathcal{L}$ sonluysa karşıtı da doğrudur.

Özel olarak $\mathfrak{A} \sim_n \mathfrak{B}$ ise $\mathfrak{A} \equiv_n \mathfrak{B}$ olur ve sonlu bir bağıntı dili için ikisi denktir.
:::

::: proof
İki madde de $n$ üzerinde tümevarımla gider. $n = 0$ için derecesi $0$ olan formüller atomik formüllerin önerme bileşimleridir ve kısmi izomorfizma koşulu, $a$ ile $b$'nin aynı atomik formülleri sağladığını söyler.

Madde 1, $n + 1$'e adım. Kopyalayan $(a, b)$ konumundan $n + 1$ tur kalmışken kazansın. $a$ ile $b$'nin üzerinde uzlaştığı $\varphi$ formülleri bağlaçlar altında kapalıdır. Bu yüzden 1. maddenin ele aldığı atomik formülleri ve derecesi en çok $n$ olan $\psi$ için $\exists y \, \psi$ ile $\forall y \, \psi$ formüllerini incelemek yeter. @prop:fol-renaming gereğince $y = x_{k + 1}$ alabiliriz. $\mathfrak{A} \models \exists x_{k + 1} \, \psi [a]$ olsun ve bir tanık $a'$ olsun. Bozan $a'$ elemanını oynasın ve $b'$ kazandıran karşılık olsun. Tümevarımla $\mathfrak{B} \models \psi[b b']$ olur, dolayısıyla $\mathfrak{B} \models \exists x_{k + 1} \, \psi [b]$. $\mathfrak{B}$'den $\mathfrak{A}$'ya yön, yapıların yerleri değiştirilerek aynı biçimde gösterilir ve $\forall x_{k + 1} \, \psi$ formülü $\neg \exists x_{k + 1} \, \neg \psi$ formülüne denktir.

Madde 2, $n + 1$'e adım. $a$ ve $b$ derecesi en çok $n + 1$ olan aynı formülleri sağlasın. 1. madde, derece $0$ durumundan gelir. Bozan $a' \in A$ elemanını oynasın. @lem:dfn-finitely-many gereğince, $x_1, \dots, x_{k + 1}$ değişkenlerinde derecesi en çok $n$ olan her formülün kendilerinden birine denk olduğu sonlu sayıda $\varphi_1, \dots, \varphi_r$ formülü seçin. $\theta$, $\mathfrak{A} \models \varphi_i[a a']$ olan $\varphi_i$ formüllerinin ve $\mathfrak{A} \not\models \varphi_i[a a']$ olan $\neg \varphi_i$ formüllerinin tümel evetlemesi olsun. O zaman $\theta$'nın derecesi en çok $n$'dir ve $\mathfrak{A} \models \exists x_{k + 1} \, \theta [a]$ olur. Bu formülün derecesi en çok $n + 1$'dir, dolayısıyla $\mathfrak{B} \models \exists x_{k + 1} \, \theta [b]$ olur ve bir tanık $b'$ vardır. O zaman $a a'$ ve $b b'$ aynı $\varphi_i$ formüllerini sağlar, yani derecesi en çok $n$ olan aynı formülleri sağlar. Tümevarımla Kopyalayan $(a a', b b')$ konumundan $n$ tur kalmışken kazanır. Bozan'ın $\mathfrak{B}$ içindeki bir hamlesi de aynı biçimde ele alınır.
:::

Madde 1 sonluluk gerektirmez, bu yüzden sonsuz dillere ve sonsuz yapılara da uygulanır. İki yapının elemanter denk olduğunu göstermek için, her $n$ değeri için Kopyalayan'a kazanan bir strateji vermek yeter.

## Sonlu doğrusal sıralamalar

$m \geq 1$ için $L_m$, $(\{1, \dots, m\}, <)$ doğrusal sıralaması olsun. Sıradaki sonuç, büyük sonlu sıralamaların küçük dereceli cümlelerle birbirinden ayırt edilemeyeceğini söyler.

::: proposition prop:dfn-linear-orders-rank (Büyük sonlu sıralamalar birbirine benzer)
$n \geq 0$ olsun ve $m, k \geq 2^n - 1$ olsun. O zaman $L_m \equiv_n L_k$.
:::

::: proof
@thm:dfn-ef gereğince Kopyalayan'a $n$ tur için kazanan bir strateji vermek yeter. $L_m$'ye $0$ ve $m + 1$ olmak üzere iki ek nokta, $L_k$'ye de $0$ ve $k + 1$ noktalarını ekleyin ve bunları oyundan önce seçilmiş sayın: $0$ noktası $0$ ile, $m + 1$ noktası $k + 1$ ile eşleşsin. $d(u, v) = |u - v|$ olsun. Kopyalayan $i$. turdan sonra, $L_m$'nin seçilmiş herhangi iki $u, v$ noktası ve onların $u', v'$ eşleri için şu özelliği korur:
$$
u < v \iff u' < v' , \qquad \text{ve} \qquad d(u, v) = d(u', v') \ \text{ ya da ikisi de en az } 2^{n - i} .
$$
1\. turdan önce özellik geçerlidir, çünkü $d(0, m + 1) = m + 1 \geq 2^n$ ve $d(0, k + 1) \geq 2^n$.

Özellik $i$. turdan sonra geçerli olsun ve Bozan $i + 1$. turda $L_m$ içinde $x$ noktasını seçsin. $L_k$ durumu simetriktir. $e = 2^{n - i - 1}$ olsun. $x$ daha önce seçilmişse Kopyalayan onun eşiyle karşılık verir. Değilse $x$'in her iki yanındaki en yakın seçilmiş noktalar $u < x < v$ olsun ve eşleri $u' < v'$ olsun.

- $d(u, v) = d(u', v')$ ise $x' = u' + (x - u)$ ile karşılık verin.
- Değilse ikisi de en az $2e$'dir. $d(u, x) < e$ ise $x' = u' + d(u, x)$ ile karşılık verin. $d(x, v) < e$ ise $x' = v' - d(x, v)$ ile karşılık verin. İkisi de en az $e$ ise $x' = u' + e$ ile karşılık verin.

Her durumda $u' < x' < v'$ olur ve $x'$ noktasının $u'$ ve $v'$ noktalarına uzaklıkları, $x$ noktasının $u$ ve $v$ noktalarına uzaklıklarına eşittir ya da en az $e$'dir. Örneğin ikinci durumda $d(x', v') = d(u', v') - d(u, x) \geq 2e - e$. $x'$ noktası, $x$ noktasının en yakın komşularının eşleri arasında yer alır, bu yüzden bütün seçilmiş noktalara göre $x$ ile aynı konuma sahiptir. $v$'den büyük ve eşi $w'$ olan seçilmiş bir $w$ noktası için $d(x, w) = d(x, v) + d(v, w)$ ve $d(x', w') = d(x', v') + d(v', w')$ olur. Her toplanan çiftinde iki üye eşittir ya da ikisi de en az $e$'dir, dolayısıyla toplamlar eşittir ya da ikisi de en az $e$'dir. $u$'nun altındaki noktalar da aynı biçimde ele alınır. Böylece özellik $i + 1$. turdan sonra da geçerlidir. $n$. turdan sonra sınır $2^0 = 1$'dir. Uzaklığı en az $1$ olan iki nokta farklıdır, yani seçilmiş noktalar ancak ve ancak eşleri eşitse eşittir ve sıra korunur. Dolayısıyla dönüşüm bir kısmi izomorfizmadır.
:::

$2^n - 1$ sınırı keskindir. $m < 2^n - 1$ ve $m \neq k$ ise Bozan, $L_m$ ve $L_k$ üzerindeki $n$ turluk oyunu aralıkları yarıya bölerek kazanır (@exr:dfn-linear-orders-sharp). @fig:dfn-ef-game, $L_8$ ve $L_9$ üzerinde üç turluk bir oyunu gösteriyor.

::: figure fig:dfn-ef-game {fig=f2-dfn-ef-game width=0.95}
$L_8$ (üstte) ve $L_9$ (altta) üzerinde üç turluk bir oyun. Kopyalayan @prop:dfn-linear-orders-rank içindeki stratejiyi oynuyor. $0$ ve $m + 1$ uç noktaları içi boş çizilmiştir. 1. tur: Bozan $L_8$ içinde $4$'ü oynar, Kopyalayan $4$ ile karşılık verir. 2. tur: Bozan $L_9$ içinde, iki komşusuna da uzaklığı en az $2$ olan $7$'yi oynar, Kopyalayan $4 + 2 = 6$ ile karşılık verir. 3. tur: Bozan $L_8$ içinde $5$'i oynar, Kopyalayan $5$ ile karşılık verir. Eşleşen çiftlerin sırası aynıdır, bu yüzden Kopyalayan kazanır.
:::

::: proposition prop:dfn-even-not-definable (Çift olma birinci mertebeden değildir)
$\{<\}$ dilinde, bütün $m \geq 1$ değerlerinde birden “$L_m \models \sigma$ ancak ve ancak $m$ çift ise geçerlidir” koşulunu sağlayan bir $\sigma$ cümlesi yoktur.
:::

::: proof
$\sigma$'nın derecesi $n$ olsun. @prop:dfn-linear-orders-rank gereğince $L_{2^n}$ ve $L_{2^n + 1}$ derecesi en çok $n$ olan aynı cümleleri sağlar, dolayısıyla $\sigma$ ya ikisinde de doğrudur ya da ikisinde de yanlıştır. Oysa iki büyüklükten biri çift, öbürü tektir.
:::

Kompaktlık bunu ispatlayamazdı, çünkü kompaktlık tek başına sonlu yapılar sınıfı hakkında bir şey söylemez. Oyun ise her sıralama çiftinin gereksindiği tur sayısını kesin olarak verir.

## Oyunu arayarak karara bağlamak

Sonlu yapılar için kazanılmış konumun tanımı bir özyinelemedir ve bir program onu izleyebilir. Konum sayısı $n$ ile hızla artar, ama birçok konumla defalarca karşılaşılır, bu yüzden program her cevabı bir tabloda saklar.

::: algorithm alg:dfn-ef-game (Oyunun kazananı)
Girdi: sonlu bir bağıntı dili için sonlu $\mathfrak{A}$ ve $\mathfrak{B}$ yapıları, $a \in A^k$ ve $b \in B^k$ demetleri ve $n \geq 0$. Çıktı: Kopyalayan'ın $(a, b)$ konumundan $n$ tur kalmışken kazanıp kazanmadığı.

1. $a_i \mapsto b_i$ bir kısmi izomorfizma değilse “hayır” döndürün
2. $n = 0$ ise “evet” döndürün
3. tabloda $(a, b, n)$ için bir cevap varsa onu döndürün
4. her $a' \in A$ için: hiçbir $b' \in B$, $(a a', b b', n - 1)$ için “evet” vermiyorsa “hayır” cevabını saklayın ve döndürün
5. her $b' \in B$ için: hiçbir $a' \in A$, $(a a', b b', n - 1)$ için “evet” vermiyorsa “hayır” cevabını saklayın ve döndürün
6. “evet” cevabını saklayın ve döndürün
:::

examples/F2/efgame içindeki `Duplicator` yöntemi algoritmayı uygular:

```go file=examples/F2/efgame/efgame.go region=search
if !Partial(g.Lang, g.A, g.B, a, b) {
    return false
}
if n == 0 {
    return true
}
key := fmt.Sprint(a, b, n)
if w, ok := g.memo[key]; ok {
    return w
}
win := true
// Spoiler chooses x in A, and Duplicator needs an answer y in B; then the same with the sides exchanged.
for x := 0; x < g.A.N && win; x++ {
    win = slices.ContainsFunc(seq(g.B.N), func(y int) bool {
        return g.Duplicator(append(slices.Clone(a), x), append(slices.Clone(b), y), n-1)
    })
}
for y := 0; y < g.B.N && win; y++ {
    win = slices.ContainsFunc(seq(g.A.N), func(x int) bool {
        return g.Duplicator(append(slices.Clone(a), x), append(slices.Clone(b), y), n-1)
    })
}
g.memo[key] = win
return win
```

Testler programı $n \leq 3$ ve $1 \leq m, k \leq 9$ için $L_m$ ve $L_k$ üzerinde çalıştırır. Testler @prop:dfn-linear-orders-rank sonucunu doğrular. Ayrıca $m \neq k$ ve $\min(m, k) < 2^n - 1$ olan her durumda Bozan'ın kazandığını gösterir, yani sınır bu aralıkta keskindir.

::: check chk:dfn-ef-games
1. $\forall x \, (\exists y \, (x < y) \wedge \exists y \, \exists z \, (y < z \wedge z < x))$ formülünün niceleyici derecesi kaçtır?
2. $L_2$ ve $L_3$ üzerindeki $2$ turluk oyunu kim kazanır? Kazanan bir strateji tarif edin.
3. Herhangi iki doğrusal sıralama üzerindeki $1$ turluk oyunu Kopyalayan'ın kazandığını gösterin.
:::
