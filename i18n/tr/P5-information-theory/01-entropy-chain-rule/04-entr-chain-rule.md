---
title: Zincir kuralı
source: content/P5-information-theory/01-entropy-chain-rule/04-entr-chain-rule.md
source_hash: "a3df1789"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Size bir $(X, Y)$ harf çifti söyleniyor. Onu tek adımda öğrenebilirsiniz ya da önce $X$'i, sonra $Y$'yi öğrenebilirsiniz. Sürpriz iki yolda da aynıdır, çünkü $p(x, y) = p(x) \, p(y \mid x)$ olur ve logaritma çarpımı toplama çevirir. Bu denklemin ortalaması, kitabın en çok kullanılan formülüdür.

::: definition def:entr-conditional (Ortak ve koşullu entropi) {lean="none: planned, with a joint law on a finite product"}
$X$ ve $Y$, değerleri sonlu alfabelerde olan değişkenler olsun. $(X, Y)$ çiftinin entropisine **ortak entropi** (joint entropy) denir ve $H(X, Y)$ ile gösterilir. $p(x) > 0$ olan $x$ için
$$ H(Y \mid X = x) = \sum_{y : p(y \mid x) > 0} p(y \mid x) \log \frac1{p(y \mid x)} , $$
olsun; bu, $X = x$ verildiğinde $Y$'nin koşullu dağılımının entropisidir. $X$ verildiğinde $Y$ için **rastgele değişkenin koşullu entropisi** (conditional entropy of a random variable) şu ortalamadır:
$$ H(Y \mid X) = \sum_{x : p(x) > 0} p(x) \, H(Y \mid X = x) . $$
:::

Burada iki şeyin adları benzerdir. $H(Y \mid X = x)$, bir gözlemden sonra $Y$ hakkındaki belirsizliktir. $H(Y \mid X)$ ise tek bir sayıdır, bütün gözlemler üzerinden ortalamadır. Tanımda $p(x) p(y \mid x) = p(x, y)$ yazın:
$$ H(Y \mid X) = \sum_{(x, y) : p(x, y) > 0} p(x, y) \log \frac1{p(y \mid x)} . $$ {#eq:entr-conditional}

$X$ ve $Y$ bağımsızsa $p(y \mid x) = p(y)$ ve $H(Y \mid X) = H(Y)$ olur. $Y = f(X)$ ise her koşullu dağılım kesin bir dağılımdır ve $H(Y \mid X) = 0$ olur.

Koşuldaki bir değişken bir çift ya da daha uzun bir kelime olabilir. Buna göre $H(Y \mid X, Z)$, $Y$'nin $(X, Z)$ çifti verildiğindeki koşullu entropisidir. Soldaki değişken de $H(X, Y \mid Z)$ ifadesindeki gibi bir çift olabilir.

::: theorem thm:entr-chain-rule (Zincir kuralı) {lean="none: planned"}
Bütün değişkenlerin değerleri sonlu alfabelerde olsun.

1. $H(X, Y) = H(X) + H(Y \mid X) = H(Y) + H(X \mid Y)$.
2. $H(X_1, \ldots, X_n) = \displaystyle\sum_{i=1}^{n} H(X_i \mid X^{i-1})$; burada ilk terim $H(X_1)$'dir.
3. $H(X_1, \ldots, X_n \mid Z) = \displaystyle\sum_{i=1}^{n} H(X_i \mid X^{i-1}, Z)$; burada ilk terim $H(X_1 \mid Z)$'dir. İki değişken için bu, $H(X, Y \mid Z) = H(X \mid Z) + H(Y \mid X, Z)$ demektir.
:::

Buna **entropi için zincir kuralı** (chain rule for entropy) denir.

::: proof
*Madde 1.* $p(x, y) > 0$ olsun. O zaman $p(x) > 0$ olur ve $p(x, y) = p(x) \, p(y \mid x)$ eşitliğinin logaritması şunu verir:
$$ \log \frac1{p(x, y)} = \log \frac1{p(x)} + \log \frac1{p(y \mid x)} . $$
$p(x, y)$ ile çarpın ve $p(x, y) > 0$ olan bütün çiftler üzerinden toplayın. Sol taraf $H(X, Y)$ olur. Son terim, @eq:entr-conditional gereğince $H(Y \mid X)$ olur. Ortadaki terimde $p(x, y)$'nin $y$ üzerinden toplamı $p(x)$'tir, bu yüzden bu terim $\sum_x p(x) \log(1/p(x)) = H(X)$ olur. İkinci eşitlik için $X$ ile $Y$'nin yerlerini değiştirin.

*Madde 2.* $n = 1$ için bu, $H(X_1) = H(X_1)$ demektir. $n \ge 2$ olsun ve formül $n - 1$ değişken için geçerli olsun. $X^{n-1}$ ile $X_n$ çiftine uygulanan madde 1, $H(X^n) = H(X^{n-1}) + H(X_n \mid X^{n-1})$ verir. $n - 1$ değişken için formül ispatı bitirir.

*Madde 3.* $p(z) > 0$ olsun ve madde 2'yi $Z = z$ verildiğindeki koşullu dağılım altında kullanın. $p(w \mid z) > 0$ olan bir $w$ kelimesi için, $X_i$'nin $X^{i-1} = w$ verildiğindeki dağılımı bu durumda $X^{i-1} = w$ ve $Z = z$ verildiğindeki dağılımdır. Böylece
$$ H(X^n \mid Z = z) = \sum_{i=1}^n \sum_{w : p(w \mid z) > 0} p(w \mid z) \, H(X_i \mid X^{i-1} = w, Z = z) . $$
$p(z)$ ile çarpın ve $p(z) > 0$ olan bütün $z$'ler üzerinden toplayın. Sol taraf $H(X^n \mid Z)$ olur. $p(z) \, p(w \mid z) = p(w, z)$ olduğundan, indisi $i$ olan terim $H(X_i \mid X^{i-1}, Z)$ olur.
:::

@fig:entr-chain, madde 1'i iki biçimde kesilen bir şerit olarak gösteriyor.

::: figure fig:entr-chain {fig=p5-entr-chain width=0.9}
@ex:entr-table içindeki tablo için zincir kuralı. Şeridin uzunluğu $H(X, Y) = 2.366$'dır. Üstteki kesim $H(X) + H(Y \mid X) = 1 + 1.366$, alttaki kesim $H(Y) + H(X \mid Y) = 1.581 + 0.785$'tir.
:::

::: example ex:entr-table-chain (Yine tablo)
@ex:entr-table içindeki tablo için altı olasılık $H(X, Y) = 2.366$ verir. Satırların olasılıkları $\frac12$ ve $\frac12$'dir, bu yüzden $H(X) = 1$ olur. Sütunların olasılıkları 0.35, 0.35 ve 0.3'tür, bu yüzden $H(Y) = 1.581$ olur. Zincir kuralı şunu verir:
$$ H(Y \mid X) = 2.366 - 1 = 1.366 , \qquad H(X \mid Y) = 2.366 - 1.581 = 0.785 . $$

Son sayıyı tanımla kontrol edelim. $X$ harfinin dağılımı $Y = 1$ verildiğinde $(\frac67, \frac17)$, $Y = 2$ verildiğinde $(\frac27, \frac57)$, $Y = 3$ verildiğinde $(\frac13, \frac23)$ olur. Entropiler 0.592, 0.863 ve 0.918'dir. Ortalamaları $0.35 \cdot 0.592 + 0.35 \cdot 0.863 + 0.3 \cdot 0.918 = 0.785$ olur. @fig:entr-table bu üç sayıyı gösteriyor.

$H(Y \mid X)$ ile $H(X \mid Y)$'nin farklı olduğuna dikkat edin. $X$ ile $Y$'nin paylaştığı ise iki taraftan da aynıdır: $H(X) - H(X \mid Y) = 0.215 = H(Y) - H(Y \mid X)$. Bölüm 2 bu sayıya bir ad verir.
:::

::: figure fig:entr-table {fig=p5-entr-table width=0.8}
@ex:entr-table içindeki ortak dağılım, $Y$'nin her değeri için bir sütunla. Bir sütunun genişliği $p(y)$'dir ve iki parçası $X$'in koşullu dağılımını gösterir. Her sütunun üstünde $H(X \mid Y = y)$ yazar. Bu üç sayının, genişlikler ağırlık alınarak bulunan ortalaması $H(X \mid Y) = 0.785$'tir.
:::

## Uzun zincirler

Karmaşık bir nesnenin entropisini bulmak için onu adım adım kurun ve her adımın belirsizliğini ekleyin.

::: example ex:entr-deck (Karıştırılmış bir deste)
52 kartlık bir deste iyice karıştırılıyor, bu yüzden $52!$ sıralamanın her birinin olasılığı aynıdır. O zaman entropi $\log 52! = 225.58$ bittir. Zincir kuralı aynı sayıyı kart kart verir. İlk kart 52 değer üzerinde düzgün dağılır. İlk $i - 1$ kart verildiğinde, $i$ numaralı kart geriye kalan $53 - i$ kart üzerinde düzgün dağılır. Böylece
$$ H(X_1, \ldots, X_{52}) = \sum_{i=1}^{52} \log (53 - i) = \log 52! . $$
Kartlar bağımsız olmaktan çok uzaktır. Son kart $\log 1 = 0$ ekler: 51 kartı gördüğünüzde onu bilirsiniz.
:::

::: example ex:entr-switch (Hatırlayan bir lamba)
Bir lamba ya açık ya kapalıdır ve 1. günde her birinin olasılığı $\frac12$'dir. Lamba her gece, önceki her şeyden bağımsız olarak, 0.1 olasılıkla durumunu değiştirir. $X_i$, lambanın $i$ numaralı gündeki durumu olsun. O zaman $H(X_1) = 1$ olur. Geçmiş $x^{i-1}$ verildiğinde $X_i$ durumu $x_{i-1}$'den 0.1 olasılıkla farklıdır, bu yüzden $H(X_i \mid X^{i-1}) = h(0.1)$ eşitliği $i \ge 2$ için geçerlidir. Dolayısıyla
$$ H(X^n) = 1 + (n - 1) \, h(0.1) = 1 + 0.469 \, (n - 1) . $$
Her $X_i$, ötekiler olmadan bakıldığında, bir bitlik hilesiz bir para atışıdır. Ama 1000 günlük bir kayıtta 1000 değil, yalnızca 469.5 bit vardır. Bölüm 4 böyle kaynakları inceler.
:::

$\infty$ değerine izin verirsek tanım ve üç maddenin hepsi sayılabilir alfabeler için de geçerlidir. İspattaki bütün terimler en az 0'dır, bu yüzden toplamlar gruplar hâlinde ve her sırada alınabilir. Sol taraf ancak ve ancak sağdaki bir terim $\infty$ ise $\infty$ olur. Bir terimi yalnızca sonluysa çıkarın.

::: check chk:entr-chain-rule
1. $X$ hilesiz bir zarın sonucu olsun, $Y$ de sonucun çift olup olmadığını söylesin. $H(X, Y)$, $H(Y \mid X)$ ve $H(X \mid Y)$ değerlerini hesaplayın.
2. $H(X, Y) \ge H(X)$ her zaman doğru mudur? Teoremin hangi maddesi bunu söyler?
3. @ex:entr-switch içinde lamba her gece kesin olarak durumunu değiştirirse $H(X^n)$ kaçtır?
:::
