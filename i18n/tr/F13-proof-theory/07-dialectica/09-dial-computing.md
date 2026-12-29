---
title: İspatları okuyan bir program
source: content/F13-proof-theory/07-dialectica/09-dial-computing.md
source_hash: "8bc4a563"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:dial-soundness ispatı, her kural için bir satırı olan bir tablodur. Bir program bu tabloyu baştan sona işleyebilir. Ona @sec:dial-opening kısmındaki birinci ispatı veriyoruz. Sonra aynı terimi diziler hakkında bir soru için kullanıyoruz.

## Algoritma

::: algorithm alg:dial-extract (Terimlerin çıkarılması) {lean="none: the program in examples/F13/extract checks it by tests"}
Girdi: $A$'nın $\mathsf{HA}^\omega$ içinde, eşitlik kuralını kullanmayan bir $d$ türetimi. Yaprakları varsayımlar, $\mathsf{T}$'nin ispatladığı niceleyicisiz formüller ve $P$ niceleyicisiz olmak üzere $P \vee \neg P$ formülleridir. Çıktı: $\mathsf{T} \vdash A_D(t, x)$ olan $t$ terimleri. İki yordam birbirini çağırır.

1. $\mathrm{Witnesses}(d)$, $d$'nin son kuralından öncüllerine gider. @thm:dial-soundness ispatındaki gibi, sonucun $t(\vec{u})$ tanığını verir.
2. $\mathrm{Challenges}(d, y)$, $d$'nin sonucuna bir $y$ itirazı alır ve her açık $A_i$ varsayımı için $s_i(\vec{u}, y)$ itirazını verir.
3. İki öncül aynı varsayıma itiraz gönderiyorsa $\mathrm{Challenges}$ bunları @lem:dial-contraction lemmasındaki terimle birleştirir.
4. $\rightarrow$'nin girişi için $\mathrm{Witnesses}$, $X$ terimini $\mathrm{Challenges}$'tan ister. $\rightarrow$'nin elemesi için $\mathrm{Challenges}$, $a$ ve $X$ terimlerini $\mathrm{Witnesses}$'tan ister.
:::

İki yordam da sona erer, çünkü her çağrı daha küçük bir türetime gider ve her satır ispatın bir durumunu tekrarlar. Go'da birinci yordam, kurallar üzerinde bir switch'tir.

```go file=examples/F13/extract/extract.go region=witnesses
// Witnesses gives the witnesses of the conclusion of d. The context has the
// witnesses of the open assumptions.
func Witnesses(d *Deriv, c Context) []*Term {
    switch d.Rule {
    case Hyp:
        return c[d.L].W
    case AndI:
        return slices.Concat(Witnesses(d.P[0], c), Witnesses(d.P[1], c))
    case ImpI: // V = \v. t(v) and X = \v \y. p(v, y)
        wit, _ := Types(d.End.A)
        _, chal := Types(d.End.B)
        v, y := vars("v", wit), vars("y", chal)
        in := c.with(d.L, d.End.A, v)
        p := attack(d.P[0], in, y, d.L)
        return slices.Concat(lams(v, Witnesses(d.P[0], in)), lams(slices.Concat(v, y), p))
    case ImpE: // V a
        wit, _ := Types(d.End)
        return each(Witnesses(d.P[0], c)[:len(wit)], Witnesses(d.P[1], c)...)
    case AllI:
        return lams([]*Term{d.X}, Witnesses(d.P[0], c))
    case AllE:
        return each(Witnesses(d.P[0], c), d.T)
    case Ind: // U(0) = a and U(x + 1) = g(x, U(x))
        in, v := inductionStep(d, c)
        wit, _ := Types(d.End)
        return recursion(wit, Witnesses(d.P[0], c), d.X, v, Witnesses(d.P[1], in), d.T)
    }
    return otherWitnesses(d, c)
}
```

Burada `Types`, bir formülün tanıklarının ve itirazlarının tiplerini verir. `lams` fonksiyonu bir listenin her teriminin önüne $\lambda$ koyar, `each` ise bir listenin her terimini uygular. `recursion` fonksiyonu @lem:dial-lists lemmasının 2. maddesidir. $\vee$, $\exists$ ve $\bot$ kuralları `otherWitnesses` içindedir. İkinci yordamın yalnızca iki itirazı birleştiren adımını gösteriyoruz.

```go file=examples/F13/extract/extract.go region=merge
// merge makes one challenge of two to the same assumption: s if the
// assumption fails at s, and t if not.
func merge(c Context, one, two map[string][]*Term) map[string][]*Term {
    for l, t := range two {
        if s, twice := one[l]; twice {
            _, chal := Types(c[l].F)
            one[l] = nil
            if len(chal) > 0 {
                one[l] = ifs(chal, Chi(Matrix(c[l].F, c[l].W, s)), s, t)
            }
        } else {
            one[l] = t
        }
    }
    return one
}
```

Program bağlaçların, niceleyicilerin ve tümevarımın kurallarını bilir. Eşitlik için bir kuralı yoktur ve @eq:dial-principles içindeki üç ilkeyi bilmez. Bir türetim kuran fonksiyonlar, bir kuralın öncüllerini ve kapattığı varsayımları kuralın gerektirdiği formüllerle karşılaştırır. Demek ki modus ponens'te yanlış bir öncül programı durdurur. Formüller, çevirmeye göre değil, yalnızca bağlı değişkenlerin adları dışında aynı sayılır.

Bir kuralın değişkeni, kuralın üstündeki türetimde yeni bir ad alır. Oradaki açık bir varsayım bu değişkenden söz ediyorsa onun formülü de değişir ve program, daha sonraki bir kural varsayımı kapattığında durur. $\exists$'in elemesi için program ayrıca varlık formülünü ve sonucu hemen kontrol eder. Açık kalan bir varsayım hiçbir zaman karşılaştırılmaz. Demek ki böyle bir varsayım için değişken koşulunu kullanıcı kontrol etmelidir ve iki farklı varsayımın adları farklı olmalıdır. Fonksiyonlar terimlerin tiplerini kontrol etmez. Her yaprağa inanırlar ve onun niceleyici ve $\vee$ içermediğini kontrol etmezler. Testler, dört türetimimizin her yaprağını küçük değerlerin 200 rastgele seçiminde hesaplar. Bu, hataları bulur, ama $\mathsf{T}$ içinde bir ispat değildir.

## Birinci ispat yürüyüşü verir

@sec:dial-opening kısmının birinci ispatında “değerlerin kümesinin bir en küçük elemanı vardır” dedik. $\mathsf{PA}$'da bu, tümevarımla bir ispattır. Negatif çeviriden sonra şöyle okunur.

*Şu $h$'yi varsayalım: her $n$ için $k$'lerin hepsi $f(n) \le f(k)$'yi sağlıyor değildir. $m$ üzerinde tümevarımla, hiçbir $n$'nin $f(n) \le m$'yi sağlamadığını gösteririz. $f(n) \le 0$ ise bütün $k$'ler için $f(n) \le f(k)$ ve bu $h$ ile çelişir. İddianın $m$ için sağlandığını ve $f(n) \le m + 1$ olduğunu varsayalım. Her $k$ için iddia, $f(k) \le m$'nin yanlış olduğunu söyler. Demek ki bütün $k$'ler için $f(n) \le m + 1 \le f(k)$ ve bu $h$ ile çelişir. Bu, iddiayı bütün $m$'ler için ispatlar. Şimdi $n = 0$ ve $m = f(0)$ alın: bir çelişki.*

Hangi terimler çıkar? @eq:dial-double-negation gereğince $h$ için bir tanık, her $n$ için $f(k) < f(n)$ olan bir $k = K n$ yeri söyleyen bir $K$ fonksiyonudur. $h$'ye bir itiraz bir $n$ sayısıdır. $m$ için iddianın tanığı yoktur ve itirazı da $n$'dir. Adımda bir $n$ itirazı iki yere gider. Doğrudan $h$'ye ve $K n$ olarak $m$ için iddiaya gider. @eq:dial-induction-challenge içindeki tümevarım kuralı bunları birleştirir. $f(n) \le f(K n)$ ise $h$, $n$'de başarısız olur ve cevap $n$'dir. Değilse $K n$ itirazı $m$ için iddiaya geçer. Demek ki şunu elde ederiz:
$$ s(0, n) = n , \qquad s(m + 1, n) = \begin{cases} n & \text{eğer } f(n) \le f(K n) , \\ s(m, K n) & \text{aksi hâlde,} \end{cases} \qquad N(K) = s(f(0), 0) . $$ {#eq:dial-walk-term}
Bu, @sec:dial-opening kısmındaki yürüyüştür. 0'da başlayın ve değer düştüğü sürece $n$'den $K n$'ye gidin. $f(0)$ sayısı hamlelerin sayısını sınırlar.

Birinci ispatın geri kalanı, en küçük değerin $n$ yerini alır ve $k = n + 1$ için $f(n) \le f(k)$'yi kullanır. Terimi $K = \lambda n . \, S n$'dir. Modus ponens $K$'yi $N$'ye koyar. $f = 5, 3, 2, 2, \dots$ için $N(K)$ sayısı, $f(1000) = 0$ olsa da, ikinci ispatın cevabı olan 2'dir. Terim hiçbir zaman o kadar uzağa bakmaz.

Program bu terimleri türetimden bulur. Bir test, programın çıktısını ve @eq:dial-walk-term içindeki terimi β-adımlarıyla, η-adımlarıyla ve özyineleyicinin adımlarıyla normal biçime getirir ve ikisi bağlı değişkenlerin adları dışında uyuşur. Başka bir test, 300 rastgele $f$, $K$ ikilisi üzerinde $N(K)$'yi yürüyüş için bir programla karşılaştırır. @eq:dial-even içindeki $E$ cümlesinin olağan tümevarımla ispatı için program üç fonksiyon verir. $x = 7$ için değerleri 1, 0 ve 3'tür: taraf “tek”tir, öbür taraf için tanığın önemi olmayan değeri 0'dır ve $7 = 2 \cdot 3 + 1$'dir.

## Karşı örnek yok

Gödel'in makalesinden yedi yıl önce Kreisel, çok niceleyicili teoremlerin anlamını aradı. Düşüncesi bir tartışmadır. Siz $\exists y \, \forall z \, P(y, z)$'yi iddia edersiniz. İddia yanlış olsaydı her $y$ için bir $z = g(y)$ karşı örneği veren bir $g$ fonksiyonu olurdu. Demek ki her $g$'ye, $g$'nin başarısız olduğu bir $y$ ile cevap verebiliyorsanız kazanırsınız.

::: definition def:dial-ncc (Karşı örneksizlik yorumu) {lean="none: planned in math3-lean on Nat.Partrec.Code"}
$A$, $P$ niceleyicisiz olmak üzere, $\forall x \, \exists y_1 \, \forall z_1 \cdots \exists y_k \, \forall z_k \, P(x, y_1, z_1, \dots, y_k, z_k)$ cümlesi olsun. $A$'nın **karşı örneksizlik yorumu** (no-counterexample interpretation), $x$'in ve $g_1, \dots, g_k$ fonksiyonlarının öyle $Y_1, \dots, Y_k$ fonksiyonellerini ister ki bütün $x$'ler ve bütün $g_i \colon \mathbb{N}^i \to \mathbb{N}$'ler için $y_i = Y_i(x, \vec{g})$ değerleri şunu sağlasın:
$$ P \bigl( x, \, y_1, \, g_1(y_1), \, y_2, \, g_2(y_1, y_2), \, \dots, \, y_k, \, g_k(y_1, \dots, y_k) \bigr) . $$
:::

::: proposition prop:dial-ncc (Peano aritmetiğindeki ispatlardan fonksiyoneller) {lean="none: Mathlib has no System T"}
$\mathsf{PA}$, @def:dial-ncc tanımındaki $A$ cümlesini ispatlıyorsa T sisteminin kapalı terimleri onun karşı örneksizlik yorumunu sağlar.
:::

::: proof
$B(x, \vec{g})$, $\mathsf{HA}^\omega$'nın, serbest değişkenleri $g_i$ olan $\exists y_1 \cdots \exists y_k \, P(x, y_1, g_1 y_1, \dots, y_k, g_k y_1 \cdots y_k)$ formülü olsun. $A$, yalnızca mantıkla, $B$'yi gerektirir: $A$'dan $y_1$'i alın, $z_1$ yerine $g_1 y_1$ koyun, $y_2$'yi alın ve böyle sürdürün. Demek ki RAA eklenmiş $\mathsf{HA}^\omega$, $B$'yi ispatlar. @thm:dial-negative ispatı $\mathsf{HA}^\omega$ için aynı biçimde işler, dolayısıyla $\mathsf{HA}^\omega$, $\neg \neg \exists \vec{y} \, P(\cdots)$'ye denk olan $B^N$'yi ispatlar. @cor:dial-peano sonucunun 2. maddesindeki gibi, @thm:dial-soundness, $y_i = Y_i(x, \vec{g})$ için $\mathsf{T} \vdash P(\cdots)$ olan $Y_i(x, \vec{g})$ terimlerini verir.
:::

$k = 1$ için bu, $Z$ yerine $g$ konmuş @eq:dial-three-quantifiers formülüdür. Daha çok niceleyici için Gödel'in yorumu daha fazlasını söyler, çünkü orada itirazlar bütün fonksiyonellere bağlı olabilir. Buna karşılık Kreisel'in tanımı düzeyi 2'den büyük olan hiçbir tip gerektirmez.

## Durulan bir dizi

$1 \ge a_0 \ge a_1 \ge a_2 \ge \cdots \ge 0$, azalan bir rasyonel sayı dizisi olsun. Böyle bir dizi yakınsar. Azalan bir dizi için bu şu demektir:
$$ \text{her } k \ge 1 \text{ için öyle bir } n \text{ vardır ki } a_n - a_m < \tfrac{1}{k} \text{ olur, şunların hepsi için: } m \ge n . $$ {#eq:dial-cauchy}
$n$'yi $k$'den hesaplayabilir miyiz? Genel olarak hayır. $a_n = 1 - \sum 2^{-e-1}$ alın; burada toplam, $e$ programı $e$ girdisinde en çok $n$ adım sonra duracak biçimdeki $e \le n$ sayıları üzerindendir. Bu dizi hesaplanabilirdir. Bir programın $k = 2^{e+1}$ için $n$'yi bulduğunu varsayalım. Daha büyük bir $n$ de iyidir, bu yüzden $n \ge e$ olsun. $e$ programı $e$ girdisinde $n$'den çok adım sonra duruyorsa $2^{-e-1}$ terimi toplama $n$'den sonra girer ve dizi hâlâ en az $1/k$ kadar düşer. Demek ki ancak ve ancak $n$ adım içinde duruyorsa $e$, $e$ girdisinde durur ve durma problemine karar verebilirdik.

Şimdi soruyu Kreisel gibi sorun. $n$'ye bir karşı örnek, $a_n - a_m \ge 1/k$ olan bir $m \ge n$'dir. Bu yüzden $g$, her $n$ için bakacağımız $m = n + g(n)$ yerini söyleyen bir fonksiyon olsun.

::: proposition prop:dial-metastable (Diziye bağlı olmayan bir sınır) {lean="none: planned in math3-lean"}
$1 \ge a_0 \ge a_1 \ge \cdots \ge 0$ rasyonel sayılar, $k \ge 1$ ve $g \colon \mathbb{N} \to \mathbb{N}$ olsun. $h(n) = n + g(n)$ koyun. O zaman $n = 0, h(0), h(h(0)), \dots, h^k(0)$ sayılarından biri şunu sağlar:
$$ a_i - a_j < \tfrac{1}{k} \quad \text{; bu, şunu sağlayan bütün } i, j \text{ için geçerlidir: } n \le i \le j \le n + g(n) . $$
Özel olarak böyle bir $n \le h^k(0)$ vardır ve bu sınır yalnızca $k$'ye ve $g$'ye bağlıdır.
:::

::: proof
$f(n)$, en çok $k \, a_n$ olan en büyük tam sayı olsun. $f$ ve $K = h$ için @eq:dial-walk-term içindeki yürüyüşü alın. 0'da başlar ve $f$ düştüğü sürece $n$'den $h(n)$'ye gider. $f(0) \le k$ olduğundan en çok $k$ hamle yapar, dolayısıyla verilen sayılardan birinde durur. Orada $f(n) \le f(h(n))$'dir. Dizi azalır, bu yüzden $f(h(n)) \le f(n)$ de geçerlidir. O zaman $k \, a_n$ ve $k \, a_{h(n)}$ aynı $c$ tam sayısı ile, ulaşılmayan $c + 1$ arasındadır ve farkları 1'den küçüktür. Penceredeki bütün $a_i$ ve $a_j$'ler $a_{h(n)}$ ile $a_n$ arasındadır. $0, h(0), h(h(0)), \dots$ sayıları azalmaz ve bu, sınırı verir.
:::

::: example ex:dial-tenths (Kaç kez onda bir düşebilir?)
1'den 0'a düşen bir dizi en çok on kez $1/10$ düşebilir. Demek ki $k = 10$ ve her $g$ için on bir pencereden biri iyidir. On sayısı küçültülemez. $n \le 10$ için $a_n = 1 - n/10$, ondan sonra $a_n = 0$ ve $g(n) = 1$ olsun. $n < 10$ için $n$'den $n + 1$'e pencerelerin her birinde dizi tam olarak $1/10$ düşer. İlk iyi yer $n = 10 = h^{10}(0)$'dır. Şimdi $g(n) = n + 1$ alın (@fig:dial-metastable). $h(n) = 2n + 1$'dir ve yürüyüş $0, 1, 3, 7, 15$'ten geçer. Sonra durur, çünkü $a_{15} = a_{31} = 0$'dır. $h^{10}(0) = 1023$ sınırı bundan çok daha büyüktür. Bütün dizileri kapsaması gerekir.
:::

::: figure fig:dial-metastable {fig=f13-dial-metastable width=0.95}
$n = 10$'a kadar $a_n = 1 - n/10$ dizisi ve $n$'den $2n + 1$'e pencereler. İlk dört pencerede dizi $1/10$ ya da daha çok düşer. 15'ten 31'e pencere sakindir.
:::

T. Tao bu özelliğe *metastabilite* (metastability) adını verdi. Dizi sonsuza kadar durulmuş olmayabilir, ama istediğiniz kadar uzun bir pencerede sakindir.

Planlanan F22 cildi, İspat Madenciliği, buradan başlar. Analizde limitleri ve kompaktlığı kullanan ispatlardan sınırlar okur.

::: check chk:dial-computing

1. Yürüyüş teriminin hangi parçası tümevarım kuralından, hangi parçası @lem:dial-contraction lemmasından, hangi parçası modus ponens'ten gelir?
2. $k = 10$ ve $g(n) = 5$ ile, $n < 20$ için $a_n = 1$ ve $n \ge 20$ için $a_n = 0$ olsun. Yürüyüş hangi $n$'yi bulur? @eq:dial-cauchy bu $n$ için doğru mudur?
3. $\exists y \, \forall z \, (f(y) \le f(z))$'nin karşı örneksizlik yorumunu yazın. Bu, @sec:dial-opening kısmındaki hangi formüldür?
:::
