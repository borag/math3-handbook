---
title: Sayılabilir ordinaller
source: content/F3-set-theory/03-well-orders-ordinals/07-wo-countable.md
source_hash: "1ba080b4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:wo-opening içindeki ordinallerin hepsi sayılabilirdir: her biri, sayılabilir bir küme üzerindeki bir iyi sıralamanın tipidir. Hepsi aynı zamanda rasyonel sayıların $[0, 1]$ aralığı içine çizilmiştir. Bu bir rastlantı değildir. Bu kısım, her sayılabilir ordinalin rasyonel sayılardan oluşan iyi sıralı bir kümenin tipi olduğunu gösterir, bazı büyük sayılabilir ordinaller için böyle kümeler verir ve sayılabilir olmayan ilk ordinali adlandırır.

Bir ordinal, F1 anlamında sayılabilir bir küme ise (F1, Kısım 10.3) bu ordinale *sayılabilir* denir: sonludur ya da $\mathbb{N}$ ile eşgüçlüdür. $n$, $\omega$, $\omega + 1$, $\omega \cdot 2$ ve $\omega^2$ ordinalleri sayılabilirdir. Sonuncusu $\mathbb{N} \times \mathbb{N}$ kümesinin tipidir ve bu küme F1 gereğince sayılabilirdir (@prop:card-product-countable).

## Rasyonel sayıların içindeki sayılabilir sıralamalar

::: theorem thm:wo-countable-in-q (Sayılabilir sıralamalar ℚ içine gömülür)
$(A, <)$ sayılabilir bir doğrusal sıralama olsun. O zaman artan bir $f : A \to \mathbb{Q}$ dönüşümü vardır. Bu dönüşümün görüntüsü, $A$ ile izomorf olan bir $\mathbb{Q}$ alt kümesidir. Özellikle her sayılabilir ordinal, $\mathbb{Q}$ içindeki iyi sıralı bir alt kümenin, hatta $\mathbb{Q} \cap (0, 1)$ içindeki iyi sıralı bir alt kümenin sıra tipidir.
:::

::: proof
$A$'nın elemanlarını tekrarsız olarak $a_0, a_1, a_2, \dots$ diye listeleyin ($A$ sonluysa sonlu bir liste). $f(a_n)$ değerini $n$ üzerinde özyinelemeyle, her adımda $f$ dönüşümü $\{a_0, \dots, a_n\}$ üzerinde artan olacak biçimde tanımlarız. $f(a_0) = 0$ alın. $f(a_0), \dots, f(a_{n-1})$ değerlerinin tanımlı olduğunu varsayın. $L$, $i < n$ ve $a_i < a_n$ olan $f(a_i)$ değerlerinin kümesi, $U$ da $i < n$ ve $a_i > a_n$ olan $f(a_i)$ değerlerinin kümesi olsun. $f$ şimdiye kadar artan olduğu için $L$'nin her elemanı $U$'nun her elemanının altındadır. Şunu alın:
$$ f(a_n) = \begin{cases} (\max L + \min U)/2 & \text{hem } L \text{ hem } U \text{ boş değilse,} \\ \max L + 1 & \text{yalnızca } L \text{ boş değilse,} \\ \min U - 1 & \text{yalnızca } U \text{ boş değilse,} \\ 0 & \text{şu durumda: } n = 0 . \end{cases} $$
O zaman $f(a_n)$, $L$'nin her elemanının üstünde ve $U$'nun her elemanının altındadır, dolayısıyla $f$ dönüşümü $\{a_0, \dots, a_n\}$ üzerinde artandır. Yani $f$ dönüşümü $A$ üzerinde artandır. $(0, 1)$ aralığına düşmek için $f$'nin ardından, $\mathbb{Q}$'yu $\mathbb{Q} \cap (0, 1)$ içine götüren artan $x \mapsto \tfrac{1}{2} + \tfrac{x}{2(1 + |x|)}$ dönüşümünü uygulayın.
:::

::: lean thm:wo-countable-in-q
:::

İspat, $\mathbb{Q}$'nun yalnızca tek bir özelliğini kullanır: iki rasyonel sayının arasında bir üçüncü vardır ve en küçük ya da en büyük rasyonel sayı yoktur. $A$'nın listesi dışında hiçbir seçim yapmaz, çünkü her değer bir formülle verilir. Bu, Cantor'un ileri geri yönteminin yarısıdır. Bu yöntem, boş olmayan ve uç noktası bulunmayan her sayılabilir yoğun doğrusal sıralamanın $\mathbb{Q}$ ile izomorf olduğunu gösterir (@exr:wo-embed-in-q).

Karşıt yön kendiliğinden doğrudur: $\mathbb{Q}$ sayılabilir olduğu için onun her alt kümesi de sayılabilirdir. Yani sayılabilir ordinaller, tam olarak $\mathbb{Q}$'nun iyi sıralı alt kümelerinin tipleridir. $\mathbb{Q}$ yerine $\mathbb{R}$ alınınca da aynısı geçerlidir: $\mathbb{R}$ sayılabilir olmadığı hâlde, $\mathbb{R}$'nin iyi sıralı her alt kümesi sayılabilirdir (@exr:wo-real-countable).

## Büyük sayılabilir ordinaller, çizilmiş olarak

@thm:wo-countable-in-q ispatı rasyonel sayılardan oluşan bir küme verir ama bir resim vermez. @fig:wo-opening içindeki ordinaller için daha iyisini yapabilir ve noktaları bir kurala göre yerleştirebiliriz.

*$\omega$ ordinali.* $n$ sayısını $1 - 2^{-n}$ noktasına koyun. $0, \tfrac{1}{2}, \tfrac{3}{4}, \tfrac{7}{8}, \dots$ noktaları 1'e doğru tırmanır ve ona hiç ulaşmaz.

*$\omega^2$ ordinali.* $[0, 1)$ aralığını $j = 0, 1, 2, \dots$ için $I_j = [1 - 2^{-j}, 1 - 2^{-(j+1)})$ parçalarına bölün. Her parça, uzunluğu $2^{-(j+1)}$ olan yarı açık bir aralıktır. Her $I_j$ içine, yukarıdaki gibi küçültülmüş bir $\omega$ kopyası koyun. $I_j$ içindeki kopya, $I_{j+1}$ içindeki kopyadan önce gelir; böylece sıralama, $\omega^2$ tipinde olan $\mathbb{N} \times \mathbb{N}$ üzerindeki sözlük sıralamasıdır. @fig:wo-omega-squared-q içindeki resim ilk kopyaları gösterir.

::: figure fig:wo-omega-squared-q {fig=f3-wo-omega-squared-q width=0.95}
Rasyonel sayılardan oluşan bir küme olarak $\omega^2$ ordinali. Küçültülmüş bir $\omega$ kopyası $[0, \tfrac{1}{2})$ parçasını doldurur ve $\tfrac{1}{2}$'ye doğru yığılır, sonraki kopya $[\tfrac{1}{2}, \tfrac{3}{4})$ parçasını doldurur ve böyle sürer. Kopyalar, kümede olmayan 1'e doğru yığılır.
:::

*$\omega^n$ ordinalleri.* Aynı adım yeniden uygulanınca $\omega^3$ elde edilir: her $I_j$ parçasının içine $\omega^2$ için olan kümenin bir kopyasını koyun. $n$ üzerinde tümevarımla, tipi $\omega^n$ olan, rasyonel sayılardan oluşan bir $Q_n \subseteq [0, 1)$ kümesi vardır. Burada $\omega^n$, $\mathbb{N}^n$ kümesinin sözlük sıralamasındaki tipini adlandırır.

*$\omega^\omega$ ordinali.* Her $j$ için $I_j$ parçasının içine $Q_j$'nin küçültülmüş bir kopyasını koyun. Sonuçta önce $\omega^0 = 1$ kopyası, sonra $\omega^1$ kopyası, sonra $\omega^2$ kopyası ve böyle devam eden, art arda dizilmiş kopyalar vardır. Bunun tipine $\omega^\omega$ denir. Bu, Bölüm 5'in gösterdiği gibi, bütün $\omega^n$ ordinallerinin üstündeki en küçük ordinaldir.

*$\varepsilon_0$ ordinali.* Bölüm 5, her $\alpha$ ordinali için $\omega^\alpha$ ordinalini tanımlar. Art arda dizilmiş $\omega$ tane $\omega^\alpha$ kopyasının tipi, yukarıdaki gibi, $\omega^{\alpha + 1}$'dir. Bir limit adımı ise, $\omega^\omega$ için olduğu gibi, blokları birbiri ardına dizer. Bu, $\omega^{\omega^\omega}$ ordinalini, sonra $\omega^{\omega^{\omega^\omega}}$ ordinalini verir ve böyle sürer. Hepsinin üstündeki en küçük ordinale $\varepsilon_0$ denir. Bölüm 5, onun $\omega^\varepsilon = \varepsilon$ olan en küçük $\varepsilon$ ordinali olduğunu ve sayılabilir olduğunu gösterir. Dolayısıyla @thm:wo-countable-in-q gereğince o da rasyonel sayılardan oluşan bir kümenin tipidir. Bu, Bölüm 5'teki Goodstein teoreminin arkasındaki ordinaldir.

Bu kümelerin her biri basit bir kurala sahip rasyonel sayılar kümesidir ve her biri iyi sıralıdır. Sıra tipleri hızla büyür ama hepsi sayılabilirdir ve hepsi $[0, 1)$ aralığına sığar.

## Sayılabilir olmayan ilk ordinal

Bütün ordinaller sayılabilir mi? Hayır. Sayılabilir bir ordinal, $\mathbb{N}$'nin bir alt kümesi üzerindeki bir iyi sıralamanın tipidir ve $\mathbb{N}$'nin alt kümeleri üzerindeki iyi sıralamalar, $\mathcal{P}(\mathbb{N} \times \mathbb{N})$ kümesinin bir alt kümesi olan bir $\mathcal{W}$ kümesi oluşturur. Değiştirme gereğince $\mathcal{W}$'nin elemanlarının sıra tipleri bir küme oluşturur:
$$ \omega_1 = \{\operatorname{type}(R) : R \in \mathcal{W}\} , $$
yani bütün sayılabilir ordinallerin kümesi. Bu küme geçişkendir, çünkü sayılabilir bir ordinalin bir elemanı onun bir alt kümesidir ve dolayısıyla sayılabilirdir. @prop:wo-sup gereğince bu bir ordinaldir. $\omega_1$ sayılabilir olsaydı $\omega_1 \in \omega_1$ olurdu, ki bu yanlıştır. Demek ki $\omega_1$, sayılabilir olmayan en küçük ordinaldir: ondan küçük her ordinal onun bir elemanıdır ve dolayısıyla sayılabilirdir.

Bu akıl yürütme hiçbir seçim kullanmaz. Bölüm 6, onu $\mathbb{N}$ yerine herhangi bir küme için Hartogs teoremi olarak yürütür ve orada $\omega_1$ ordinalini sayılabilir olmayan ilk kardinal olarak kullanır.

::: pitfall
@exr:wo-real-countable alıştırmasında gösterildiği gibi $\omega_1$ ordinali, $\mathbb{Q}$'nun ya da $\mathbb{R}$'nin hiçbir alt kümesinin tipi değildir. Bu yüzden bu kısmın ordinalleri $[0, 1)$ içinde nokta dizileri olarak çizen yöntemi $\omega_1$'de durur. $\omega_1$'in bir doğru olarak resmi, sayılabilir olmayan bir nokta kümesinden oluşmalıdır ve her noktanın solunda yalnızca sayılabilir sayıda nokta bulunmalıdır.
:::

::: check chk:wo-countable
1. elemanları $3, 0, 1, 4, 2$ olarak listelenen $\mathbb{N}$ sıralaması için @thm:wo-countable-in-q ispatındaki ilk beş değeri $f(a_0), \dots, f(a_4)$ verin.
2. $\omega^2$ için olan kümede $(2, 1)$ noktasını hangi rasyonel sayı temsil eder?
3. $\omega + 5$, $\omega_1$'in bir elemanı mıdır? $\omega_1$, $\omega_1 + 1$'in bir elemanı mıdır?
:::
