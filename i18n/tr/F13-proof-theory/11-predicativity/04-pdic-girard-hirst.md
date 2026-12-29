---
title: "ω'nın bir kuvvetinin bedeli bir Turing sıçramasıdır"
source: content/F13-proof-theory/11-predicativity/04-pdic-girard-hirst.md
source_hash: "f321b048"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $X$ sıralamasına inandığınızı varsayalım: İçinde hiçbir sonsuz dizi azalmaz. O zaman $\omega^X$'e de inanır mısınız? Bölüm 4'te art arda böyle adımlar $\omega$'dan $\varepsilon_0$'ın altındaki bütün ordinallere götürdü. Şimdi tek bir adımın bedelini soruyoruz. “$X$ bir iyi sıralamaysa $\omega^X$ de öyledir” ifadesinin bir ispatında hangi kümelerin bulunması gerektiğini arıyoruz ve bunu Bölüm 10'un zayıf $\mathsf{RCA}_0$ teorisi üzerinde yapıyoruz.

## İyi sıralamanın iki biçimi

Sayılardan oluşan bir $A$ kümesinin bir sıralaması, ikililerin bir kümesi olarak verilir ve $x <_X y$ yazarız. $A$'nın farklı herhangi iki elemanı karşılaştırılabilirse *doğrusaldır*. @sec:soar-five kısmında, $A$'nın boş olmayan her alt kümesinin bir ilk elemanı varsa bir iyi sıralamadır. Bölüm 3'te ise azalan dizilere baktık. $\mathsf{RCA}_0$'da iki biçim aynı şeyi söyler, ama yönlerden biri biraz özen ister.

::: lemma lem:pdic-well-order-forms (İyi sıralamanın iki biçimi) {lean="none: Mathlib has the theorem itself, but no theories of numbers and sets in two sorts"}
$\mathsf{RCA}_0$, sayılardan oluşan bir $A$ kümesinin her doğrusal $X$ sıralaması için şunu ispatlar: ancak ve ancak bütün $i$ için $g(i + 1) <_X g(i)$ olan hiçbir $g$ fonksiyonu yoksa, boş olmayan her $Z \subseteq A$ kümesinin bir ilk elemanı vardır.
:::

::: proof
$\mathsf{RCA}_0$ içinde. $Z$ boş olmasın ve ilk elemanı bulunmasın. $g(0)$, $Z$'deki en küçük sayı olsun ve $g(i + 1)$, $Z$'de $z <_X g(i)$ olan en küçük $z$ sayısı olsun. Bu fonksiyon @lem:soar-recursion gereğince vardır ve azalır.

Şimdi $g$ azalan bir fonksiyon olsun. $Z$ kümesi olarak onun görüntü kümesini istiyoruz. Ama $\mathsf{RCA}_0$'da birebir bir fonksiyonun görüntü kümesi bulunmayabilir (@ex:soar-range-of-f). Bu yüzden dizinin bir parçasına geçeriz. Dizinin elemanları farklı sayılardır. En çok $b$ olan yalnızca $b + 1$ sayı vardır, dolayısıyla herhangi $b + 2$ eleman arasında, *sayı olarak* $b$'den büyük olan biri vardır. $h(0) = g(0)$ olsun ve $h(n + 1)$, dizinin $h(n)$'den sonra gelen ve sayı olarak $h(n)$'den büyük olan sıradaki elemanı olsun. $h$ fonksiyonu $X$'te yine azalır, ama sayıları büyür, dolayısıyla $h(n) \ge n$ olur. Demek ki $z$, ancak ve ancak $h(n) = z$ olan bir $n \le z$ varsa $h$'nin görüntü kümesindedir. Bu sınırlı bir koşuldur, dolayısıyla görüntü kümesi bir kümedir. İlk elemanı yoktur.
:::

::: definition def:pdic-omega-power ($\omega^X$ sıralaması) {lean="none: Mathlib has no theories of numbers and sets in two sorts"}
$X$, sayılardan oluşan bir kümenin doğrusal bir sıralaması olsun. $\omega^X$'in elemanları, $X$'in $x_1 \ge x_2 \ge \dots \ge x_l$ elemanlarıyla yazılan $\omega^{x_1} + \dots + \omega^{x_l}$ sonlu toplamlarıdır. İki toplamı karşılaştırmak için farklı oldukları ilk yeri alın. Orada üssü daha küçük olan toplam daha küçüktür. Böyle bir yer yoksa daha kısa olan toplam daha küçüktür.
:::

Bu, @def:onot-code içindeki karşılaştırmadır. Bir toplam sonlu bir sayı listesidir, dolayısıyla $\mathsf{RCA}_0$, $\omega^X$ kümesini ve sıralamasını oluşturabilir ve bunun doğrusal olduğunu ispatlar. $n$ eşit terim için $\omega^x \cdot n$ yazarız.

::: example ex:pdic-omega-three (Üç elemanlı bir sıralama)
$X$'in elemanları $a < b < c$ olsun. $\omega^X$'in her elemanı, $i, j, k$ doğal sayılar olmak üzere $\omega^c \cdot i + \omega^b \cdot j + \omega^a \cdot k$'dir ve önce $i$'yi, sonra $j$'yi, sonra $k$'yi karşılaştırırız. Demek ki $\omega^X$'in tipi $\omega^3$'tür. Azalan bir dizi şudur:
$$ \omega^c , \quad \omega^b \cdot 2 + \omega^a , \quad \omega^b \cdot 2 , \quad \omega^b + \omega^a \cdot 1000 , \quad \omega^b + \omega^a \cdot 999 , \quad \dots $$
Bitmesi gerekir, çünkü $X$'in azalan bir dizisi yoktur. Ama birinci üslere bakın. Bunlar $c, b, b, b, \dots$'dir ve yalnızca ara sıra azalırlar. Birinci üs bir kez daha değişecek midir? Bunu hiçbir aşamada o ana kadarki toplamlardan göremezsiniz.
:::

::: theorem thm:pdic-girard-hirst (Bir kuvvet, bir Turing sıçraması) {lean="none: Mathlib has no theories of numbers and sets in two sorts"}
$\mathsf{RCA}_0$ üzerinde aşağıdakiler denktir.

1. $\mathsf{ACA}_0$.
2. Sayılardan oluşan bir kümenin her doğrusal $X$ sıralaması için: $X$ bir iyi sıralamaysa $\omega^X$ bir iyi sıralamadır.
:::

*1'den 2'ye.* Bu, @exr:onot-descent-back alıştırmasıdır. $M_0 > M_1 > M_2 > \dots$, $\omega^X$'te azalan bir dizi olsun. Bir yerdeki üs, ondan önceki bütün üsler sabit dururken tekrar tekrar değişiyorsa bu üsler $X$'te azalan bir dizi verir. Değilse her $p$ yerinde bir $c_p$ son üssü vardır ve $c_1, c_2, \dots$ dizisi sonsuz kez kesin olarak azalır. Bedeli olan adım $(c_p)$ dizisidir. Örnekteki “$p$ yerindeki üs yeniden değişir mi?” sorusu her $p$ için sorulur. Aritmetiksel kavrama bütün bu soruları birden cevaplar ve $\mathsf{ACA}_0$'da ispatın kullandığı tümevarım vardır.

Zor olan öbür yöndür. İlke yalnızca sıralamalar hakkındadır ve ondan kümeler elde etmeliyiz.

## Plan

$\mathsf{RCA}_0$ içinde çalışır ve 2'yi varsayarız. @lem:soar-range gereğince her birebir $f$ fonksiyonunun bir görüntü kümesi olduğunu göstermek yeterlidir. Şu yolu izleriz.

1. $f$'den sayıların doğrusal bir $X$ sıralamasını kurarız.
2. $X$'te azalan her dizi bize $f$'nin görüntü kümesini söylerdi.
3. $X$'te azalan bir dizi görmüyoruz. Ama $\omega^{X'}$'te bir tane yazabiliriz; burada $X'$, $X$'in küçük bir değişikliğidir.
4. İlke gereğince $X'$'te azalan bir dizi vardır ve o da $X$'te bir tane verir.

İspatı taşıyan sözcük şudur. $n \le s$ olsun. $n < k \le s$ olan bütün $k$ için $f(k) > f(n)$ ise $n$'ye *$s$'de doğru* deriz; bütün $s \ge n$'de doğruysa $n$'ye *doğru* deriz. Demek ki sonraki hiçbir değer $f(n)$'den küçük değilse $n$ doğrudur. Her $s$ sayısı $s$'de doğrudur. $n$ doğruysa bir $v \le f(n)$ sayısının $f$'nin bir değeri olup olmadığı sorusunu $f(0), \dots, f(n)$ belirler. Demek ki istediğimiz şey doğru sayılardır. Ama $n$'nin doğru olması *bütün* sonraki aşamalar hakkında bir ifadedir.

::: example ex:pdic-true-numbers (Bölüm 10'un fonksiyonu)
@ex:soar-range-of-f içindeki fonksiyonu alın: $f(0) = 2$, $f(1) = 0$, $f(2) = 5$, $f(3) = 3$ ve $j \ge 4$ için $f(j) = 2j$. 0 sayısı doğru değildir, çünkü $f(1) < f(0)$'dır. 2 sayısı 2'de doğrudur, ama 3'te doğru değildir, çünkü $f(3) < f(2)$'dir. Doğru sayılar $1, 3, 4, 5, \dots$'dir.
:::

*$X$ sıralaması.* $n < m$ için, $n$, $m$'de doğruysa $m <_X n$, değilse $n <_X m$ koyarız. Sayıların tek tek geldiğini düşünün. Yeni $m$ sayısı, $m$'de doğru olan bütün sayıların altına ve öbürlerinin hepsinin üstüne gider. Örnekte bu şunu verir:

$$ 0 <_X 2 <_X \dots <_X 6 <_X 5 <_X 4 <_X 3 <_X 1 . $$ {#eq:pdic-order-example}

Doğru sayılar, en üstten başlayarak azalan bir dizi oluşturur. @fig:pdic-girard-hirst fonksiyonu ve sıralamayı gösterir.

::: figure fig:pdic-girard-hirst {fig=f13-pdic-girard-hirst width=0.95}
Yukarıda, @ex:pdic-true-numbers içindeki $f$'nin değerleri. Dolu bir nokta doğru bir sayıdır: Sağındaki hiçbir nokta ondan aşağıda değildir. Aşağıda, aynı sayılar $X$ sıralamasında küçükten büyüğe. Doğru sayılar sağ uçtan başlayarak azalır, 0 ve 2 sayıları ise solda durur.
:::

## Sıralamalardan kümelere ispat

::: proof {of=thm:pdic-girard-hirst}
2'nin 1'i gerektirdiğini $\mathsf{RCA}_0$ içinde ispatlarız. $f$ birebir olsun.

*Adım 1: $X$ doğrusal bir sıralamadır.* Tanım, $f$ parametreli sınırlı bir formüldür, dolayısıyla $X$ bir kümedir. Farklı iki sayıdan tam olarak biri daha küçüktür. $a <_X b$ ve $b <_X c$ olsun. O zaman $a$, $b$ ve $c$ farklı sayılardır ve $a <_X c$ olduğunu gösteririz. Üç sayının en büyüğüne bakarız.

- *En büyüğü $a$'dır.* O zaman $b$, $a$'da doğrudur. $b < c$ ise $b <_X c$, $b$'nin $c$'de doğru olmadığını söyler. Ama $c < a$'dır, çelişki. Demek ki $c < b$ ve $c$, $b$'de doğrudur. Özellikle $f(c) < f(b)$'dir. $b < k \le a$ olan bütün $f(k)$ değerleri $f(b)$'den büyüktür, dolayısıyla $c$, $a$'da doğrudur ve $a <_X c$ olur.
- *En büyüğü $b$'dir.* O zaman $a$, $b$'de doğru değildir; $c$ ise $b$'de doğrudur. $c < a$ ise $c$, $a$'da doğrudur, dolayısıyla $a <_X c$ olur. $a < c$ ise $a < k \le b$ ve $f(k) < f(a)$ olan bir $k$ alın. $k \le c$ ise $a$, $c$'de doğru değildir. $k > c$ ise $f(c) < f(k) < f(a)$'dır ve yine $a$, $c$'de doğru değildir. Demek ki $a <_X c$ olur.
- *En büyüğü $c$'dir.* O zaman $b$, $c$'de doğru değildir ve $a$'nın $c$'de doğru olmadığını gösteririz. $a < b$ ise $a$, $b$'de doğru değildir, dolayısıyla $c$'de de doğru değildir. $b < a$ ise $b$, $a$'da doğrudur, ama $a < k \le c$ olan bir $k$ için $f(k) < f(b)$'dir. $f(b) < f(a)$ olduğundan $a$ sayısı $c$'de doğru değildir.

*Adım 2: $X$'te azalan bir dizi $f$'nin görüntü kümesini verir.* $x_0 >_X x_1 >_X x_2 >_X \dots$, $X$'te azalan bir fonksiyon olsun.

- Her $x_i$ doğrudur. $n = x_i$'nin doğru olmadığını varsayalım ve $f(k) < f(n)$ olan bir $k > n$ alalım. O zaman $n$ hiçbir $m \ge k$'de doğru değildir, dolayısıyla bütün bu $m$'ler için $n <_X m$ olur. Demek ki $X$'te $n$'den önce yalnızca $k$'nin altındaki sayılar gelir. Ama $x_{i + 1}, \dots, x_{i + k + 1}$ biçimindeki $k + 1$ sayı farklıdır ve hepsi $n$'den önce gelir, çelişki.
- $x_i < x_{i + 1}$'dir. $x_{i + 1} < x_i$ olsaydı, $x_{i + 1} <_X x_i$, $x_{i + 1}$'in $x_i$'de doğru olmadığını söylerdi, ama o doğrudur.
- Demek ki $x_i$ doğru olduğundan $f(x_i) < f(x_{i + 1})$'dir ve bu yüzden $f(x_i) \ge i$'dir.

Şimdi $v$ bir sayı olsun. $k > x_v$ için $f(k) > f(x_v) \ge v$'dir. Demek ki $v$, ancak ve ancak $f(k) = v$ olan bir $k \le x_v$ varsa $f$'nin bir değeridir. Bu, $f$ ve $(x_i)$ parametreli sınırlı bir koşuldur, dolayısıyla $f$'nin görüntü kümesi vardır.

*Adım 3: $\omega^{X'}$'te azalan bir dizi.* $n_1 < n_2 < \dots < n_k = s$, $s$'de doğru olan sayılar olsun. O zaman
$$ n_k <_X \dots <_X n_2 <_X n_1 , \qquad f(n_1) < f(n_2) < \dots < f(n_k) . $$
Demek ki her aşamada $X$'te azalan sonlu bir dizimiz vardır. $s + 1$ gelince bu nasıl değişir? $s$'de doğru olmayan bir sayı dışarıda kalır. Öbürlerinden $f(n_j) < f(s + 1)$ olanlar kalır. Bunlar $n_1, \dots, n_i$ başlangıç parçasıdır; burada $0 \le i \le k$'dir. Sonra $s + 1$, sonuncu olarak katılır. Demek ki liste ya uzar ya da sonundan bazı sayılar kaybedip yeni bir son sayı alır. Listeyi, iki durumda da küçülen bir toplama dönüştürürüz.

$X'$ sıralamasında her $n$ sayısının $(n, 0) < (n, 1)$ olan iki kopyası vardır. Farklı sayıların kopyaları, sayıların $X$'te sıralandığı gibi sıralanır. $X'$'te ayrıca öbürlerinin hepsinin üstünde yeni bir $T$ elemanı vardır. Şöyle tanımlayalım:
$$ a_s = \omega^T \cdot (f(n_1) + 1) + \sum_{j < k} \omega^{(n_j, 0)} \cdot \bigl( f(n_{j + 1}) - f(n_j) \bigr) + \omega^{(s, 1)} . $$ {#eq:pdic-falling-sum}
Üsler azalır ve her katsayı pozitif bir sayıdır, dolayısıyla bu, $\omega^{X'}$'in bir elemanıdır. $a_{s + 1}$ ile $a_s$'yi karşılaştıralım. $v = f(s + 1)$ yazalım. Belirttiğimiz yerden önce iki toplamın terimleri aynıdır.

- *Bütün sayılar kalır, $i = k$.* $a_s$ toplamı $\omega^{(s, 1)}$ ile biter. $a_{s + 1}$'de bu yerde $\omega^{(s, 0)} \cdot (v - f(s)) + \omega^{(s + 1, 1)}$ durur. $(s, 0)$ üssü $(s, 1)$'den küçüktür, dolayısıyla $a_{s + 1} < a_s$ olur.
- *Bazıları kalır, bazıları gider, $0 < i < k$.* İki toplamda da $(n_i, 0)$ üssü vardır; katsayısı $a_s$'de $f(n_{i + 1}) - f(n_i)$, $a_{s + 1}$'de ise $v - f(n_i)$'dir. $n_i$ kalıp $n_{i + 1}$ gittiğinden $f(n_i) < v < f(n_{i + 1})$'dir. Demek ki katsayı küçülür ve $a_{s + 1} < a_s$ olur.
- *Hepsi gider, $i = 0$.* O zaman $v < f(n_1)$'dir ve $\omega^T$'nin katsayısı $f(n_1) + 1$'den $v + 1$'e düşer.

*Adım 4: bitiş.* $(a_s)$ dizisi $f$'den hesaplanır, dolayısıyla vardır ve $\omega^{X'}$ bir iyi sıralama değildir. 2 gereğince $X'$ bir iyi sıralama değildir. @lem:pdic-well-order-forms gereğince $X'$'te azalan bir dizi vardır. Yalnızca ilk eleman olabilecek $T$'yi çıkarın. Her sayının iki kopyası vardır. Demek ki geri kalanın her ikinci elemanını alıp hangi kopya olduğunu unutursak $X$'te azalan bir dizi elde ederiz. Adım 2 gereğince $f$ fonksiyonunun bir görüntü kümesi vardır.
:::

::: example ex:pdic-falling-sums (Bölüm 10'un fonksiyonu için toplamlar)
@ex:pdic-true-numbers içindeki fonksiyon için ilk toplamlar şunlardır:

| $s$ | $s$'de doğru olanlar | $a_s$ |
| --- | --- | --- |
| 0 | 0 | $\omega^T \cdot 3 + \omega^{(0, 1)}$ |
| 1 | 1 | $\omega^T + \omega^{(1, 1)}$ |
| 2 | 1, 2 | $\omega^T + \omega^{(1, 0)} \cdot 5 + \omega^{(2, 1)}$ |
| 3 | 1, 3 | $\omega^T + \omega^{(1, 0)} \cdot 3 + \omega^{(3, 1)}$ |
| 4 | 1, 3, 4 | $\omega^T + \omega^{(1, 0)} \cdot 3 + \omega^{(3, 0)} \cdot 5 + \omega^{(4, 1)}$ |

Üç durum da ortaya çıkar. 0'dan 1'e bütün sayılar gider. 2'den 3'e 2 sayısı gider ve katsayı 5'ten 3'e düşer. 3'ten 4'e liste uzar. Adım 2'nin $x_i$ dizisi $1, 3, 4, 5, \dots$ olabilir. 1, $f$'nin bir değeri midir? $k \le x_1 = 3$ için $f(k)$'ye bakın: hayır. 2 bir değer midir? $k \le x_2 = 4$'e bakın: evet, $f(0) = 2$'dir.
:::

## Daha büyük fonksiyonların bedeli daha büyüktür

Bu kısımdaki ilkenin genel bir biçimi vardır. Bir sıralamadan daha büyük bir sıralama yapan bir $F$ fonksiyonu için, “$X$ bir iyi sıralamaysa $F(X)$ bir iyi sıralamadır” ifadesine $F$ **ordinal fonksiyonu için iyi sıralılığı koruma ilkesi** (well-ordering principle for the ordinal function) denir. $\omega^X$'in bedelinin tam olarak bir kümenin Turing sıçraması olduğunu biliyoruz. Sıradaki Veblen fonksiyonlarının bedeli nedir?

$\varepsilon_X$, toplamların ve $\omega$'nın kuvvetlerinin, $X$'teki her $x$ için bir tane olmak üzere yeni $\varepsilon_x$ işaretlerinden kurduğu ifadelerin sıralaması olsun. $\varphi_X(0)$ da @sec:pdic-codes kısmındaki ifadelerin, indisleri kodlar yerine $X$'ten alınmış olanlarının sıralaması olsun. (Karşılaştırma doğal olandır. Ayrıntıları Marcone ile Montalbán verir.)

::: theorem thm:pdic-well-ordering-principles (ε ve φ için ilkeler) {lean="none: stated without proof"}
$\mathsf{RCA}_0$ üzerinde:

1. “$X$ bir iyi sıralamaysa $\varepsilon_X$ bir iyi sıralamadır” ifadesi, “her $Y$ kümesi için, $n$'nin $Y$'nin $i$ numaralı Turing sıçramasında olduğu bütün $(n, i)$ ikililerinin kümesi vardır” ifadesine denktir;
2. “$X$ bir iyi sıralamaysa $\varphi_X(0)$ bir iyi sıralamadır” ifadesi $\mathsf{ATR}_0$'a denktir.
:::

Bunu burada ispatlamıyoruz. İspatlar A. Marcone ile A. Montalbán'ın makalesindedir [@marcone2011], Teorem 1.7 ve Teorem 1.2. İkinci sonuç H. Friedman'a aittir. Demek ki $\omega$'nın bir kuvvetinin bedeli bir Turing sıçramasıdır, $\varepsilon$ fonksiyonunun bedeli, @ex:soar-all-jumps içindeki gibi, $\omega$ Turing sıçramasıdır, indisi $X$'ten gelen fonksiyonların bedeli ise iyi sıralamalar boyunca yinelenen Turing sıçramalarıdır. $\omega$ Turing sıçramasının nereden geldiğini @exr:pdic-epsilon-descent alıştırmasında görürsünüz.

::: check chk:pdic-girard-hirst

1. $f$'nin $0, \dots, 4$'teki değerleri $4, 1, 6, 3, 9$ olsun ve $j \ge 5$ için $f(j) = 2j$ olsun. $0, \dots, 4$ sayılarını $X$ sıralamasına göre dizin.
2. Aynı $f$ için $a_3$ ve $a_4$'ü yazın.
3. İspatın adım 2'si, azalan bir dizinin bir elemanının doğru olduğunu gösterir. Bu, $\mathsf{RCA}_0$'ın azalan bir dizinin var olduğunu ispatladığını söylemek için neden yeterli değildir?
:::
