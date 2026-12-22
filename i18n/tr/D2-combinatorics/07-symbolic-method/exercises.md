---
title: Alıştırmalar
source: content/D2-combinatorics/07-symbolic-method/exercises.md
source_hash: "fa2703fd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:smb-words-compositions {level=1}
1. $n$ tam sayısının, bütün parçaları en az 3 olan bileşimlerinin serisinin $(1 - x)/(1 - x - x^3)$ olduğunu gösterin ve bunları $n \le 10$ için sayın.
2. 10'un tam 4 parçası olan kaç bileşimi vardır?
3. $\{a, b, c\}$ üzerindeki, $a$ ile başlamayan kelimeleri yapılarla betimleyin ve serilerini bulun.
:::

::: exercise exr:smb-motzkin-first {level=1}
1. Uzunluğu 3 olan dört Motzkin yolunu çizin.
2. $M_6$ değerini @eq:smb-motzkin içindeki toplamla hesaplayın.
3. 4 köşeli tekli-ikili ağaçları çizin ve bunlardan $M_3$ tane olduğunu kontrol edin.
:::

::: exercise exr:smb-parts-one-two {level=1 lean=true}
$a_{n,k}$, $n$ tam sayısının, parçaları $\{1, 2\}$ kümesinden olan ve tam olarak $k$ parçası 2 olan bileşimlerinin sayısı olsun.

1. $\sum_{n,k} a_{n,k} x^n u^k = 1/(1 - x - u x^2)$ olduğunu gösterin.
2. $a_{n,k} = \binom{n-k}{k}$ olduğunu gösterin ve $F_{n+1} = \sum_{k} \binom{n-k}{k}$ sonucunu çıkarın.
:::

::: lean exr:smb-parts-one-two
:::

::: exercise exr:smb-odd-parts {level=2 lean=true}
1. $(1 - x^2)/(1 - x - x^2)$ serisinin katsayılarının $n \ge 1$ için $F_n$ Fibonacci sayıları olduğunu gösterin. Böylece $n$ sayısının, parçaları tek sayı olan $F_n$ bileşimi olduğunu görün.
2. 5'in parçaları tek sayı olan bileşimlerini listeleyin.
3. $n \ge 1$ için, $n$ sayısının parçaları tek sayı olan bileşimleri ile $n - 1$ sayısının parçaları 1 ve 2 olan bileşimleri arasında bir eşleme bulun.
:::

::: exercise exr:smb-degree-023 {level=2 compute=true}
$t_n$, her köşesinin 0, 2 ya da 3 çocuğu olan $n$ köşeli düzlem ağaçlarının sayısı olsun.

1. $T(x) = x \bigl( 1 + T(x)^2 + T(x)^3 \bigr)$ olduğunu gösterin.
2. Katsayıları karşılaştırarak $t_n$ değerini $n \le 9$ için hesaplayın.
3. 6 köşeli ağaçları çizin.
:::

::: exercise exr:smb-narayana-bgf {level=2}
1. Köşeler için $x$, yapraklar için $u$ kullanarak düzlem ağaçları için @eq:smb-narayana-bgf denklemini ispatlayın.
2. Denklemi yineleyerek $P(x, u)$ serisinin $x^4$ ve $x^5$ katsayılarını hesaplayın ve @eq:smb-narayana ile karşılaştırın.
:::

::: exercise exr:smb-mean-leaves {level=2}
1. @eq:smb-narayana denkleminin simetrisini kullanarak $n \ge 1$ ayrıtlı rastgele bir düzlem ağacının ortalama $(n + 1)/2$ yaprağı olduğunu gösterin.
2. Aynısını @thm:smb-mean-variance ile ispatlayın. @eq:smb-narayana-bgf denkleminin $u$'ya göre türevini $u = 1$ noktasında alın ve $P = x/(1 - P)$ ile $P = (1 - \sqrt{1 - 4x})/2$ eşitliklerini kullanın.
:::

::: exercise exr:smb-distinct-pset {level=2 compute=true}
1. $n$ sayısının, parçaları birbirinden farklı tek sayılar olan bölüntülerini kuvvet kümesi yapısıyla betimleyin ve serilerini yazın.
2. Bunları $n \le 15$ için sayın.
3. @exr:ptid-self-conjugate alıştırmasındaki kendine eşlenik bölüntülerle karşılaştırın.
:::

::: exercise exr:smb-necklace-prime {level=2 lean=true}
$p$ bir asal sayı ve $q \ge 1$ olsun.

1. @eq:smb-cycle denklemini kullanarak $q$ renkli boncuklarla yapılmış, uzunluğu $p$ olan $(q^p - q)/p + q$ kolye olduğunu gösterin.
2. Fermat'nın küçük teoremi $q^p \equiv q \pmod p$ sonucunu çıkarın.
3. Madde 1'deki sayımı seri kullanmadan ispatlayın. Uzunluğu $p$ olan hangi kelimeler, diğer dönmelerinden birine eşittir?
:::

::: exercise exr:smb-cyclic-compositions {level=2 compute=true}
Bir tam sayının devirli bileşimi, parçalarının dönmesi farkıyla belirlenen bir bileşimdir, öyle ki $2 + 1 + 1$, $1 + 2 + 1$ ve $1 + 1 + 2$ aynıdır.

1. $n \ge 1$ için devirli bileşimlerin sayısının $\frac{1}{n} \sum_{d \mid n} \varphi(d) \bigl( 2^{n/d} - 1 \bigr)$ olduğunu gösterin.
2. 4 ve 5'in devirli bileşimlerini listeleyin ve $n \le 10$ için sayıyı hesaplayın.
:::

::: exercise exr:smb-powerset-proof {level=3}
@thm:smb-powerset teoremini @thm:smb-multiset teoremiyle aynı biçimde ispatlayın. @lem:smb-exp-log sonucundan çıkan $\log(1 + y) = \sum_{k \ge 1} (-1)^{k-1} y^k/k$ eşitliğini kullanın.
:::

::: exercise exr:smb-parts-variance {level=3}
1. @eq:smb-composition-bgf ve @thm:smb-mean-variance sonuçlarını kullanarak $n \ge 2$ sayısının rastgele bir bileşiminin parça sayısının varyansının $(n - 1)/4$ olduğunu gösterin.
2. Ortalamayı ve varyansı seri kullanmadan, @fig:smb-compositions içindeki $n - 1$ boşlukla açıklayın.
:::

::: exercise exr:smb-schroeder-paths {level=3 compute=true}
1. $(0, 0)$ noktasından $(n, n)$ noktasına giden, $(1, 0)$, $(0, 1)$ ve $(1, 1)$ adımlarını kullanan ve $y = x$ doğrusunun üstüne hiç çıkmayan kafes yollarının sayısının $r_n$ olduğunu gösterin.
2. $r_n = \sum_{k=0}^{n} \binom{n+k}{2k} C_k$ olduğunu gösterin. Burada $k$, büyük bir Schröder yolunun yukarı adımlarının sayısıdır. @fig:smb-schroeder içindeki sayıları kontrol edin.
3. $r_n$ değerini $n \le 8$ için @sec:smb-recursive kısmındaki indirgeme bağıntısıyla ve madde 2 ile hesaplayın.
:::

::: exercise exr:smb-otter-small {level=3 compute=true}
1. $h_1, \dots, h_7$ ile @eq:smb-otter denklemini kullanarak $f_6$ ve $f_7$ değerlerini hesaplayın.
2. 6 köşeli altı serbest ağacı çizin.
3. `examples/D2/symbolic` içindeki `FreeTrees` programını $n = 20$'ye kadar çalıştırın ve @fig:smb-alkanes içindeki alkanlarla karşılaştırın: alkanlar neden serbest ağaçlardan daha azdır?
:::

::: exercise exr:smb-motzkin-paper {level=4 source=motzkin1948}
[@motzkin1948] kaynağını okuyun ve içindeki sayma problemlerini listeleyin. $M_n$ sayısı, bir çember üzerindeki $n$ noktanın bazılarını, her nokta en çok bir kirişin ucu olacak biçimde, kesişmeyen kirişlerle birleştirme yollarını da sayar. Bunu bir ilk kiriş ayrışımıyla gösterin ve uzunluğu $n$ olan Motzkin yollarıyla bir eşleme verin.
:::

::: exercise exr:smb-cayley-trees {level=4 source=cayley1857}
[@cayley1857] kaynağını okuyun. Cayley ağaçları dallarının, yani ayrıtlarının sayısına göre sayar. Onun çarpımını @thm:smb-rooted-trees içindeki gösterimle yazın, indisteki kaymayı açıklayın ve değerlerini @sec:smb-trees kısmındaki değerlerle karşılaştırın.
:::

::: exercise exr:smb-otter {level=4 source=otter1948}
[@otter1948] kaynağını okuyun. Bir ağacın köşe türlerini, ayrıt türlerini ve simetrik ayrıtlarını ilişkilendiren benzemezlik karakteristiği teoremini ifade edin. Teoremi 5 köşeli üç serbest ağaç için kontrol edin. Sonra teoremin bütün serbest ağaçlar üzerindeki toplamının @eq:smb-otter denklemini nasıl verdiğini açıklayın.
:::

::: exercise exr:smb-flajolet {level=4 source=flajolet2009}
[@flajolet2009] kaynağında Bölüm I'i okuyun. Orada bu bölümün yapılarına iki yapı daha eklenir: bir nesnenin bir atomunu işaretleyen işaretleme ve yerine koyma. Her birinin seriler üzerindeki işlemini bulun. İşaretlemeyi kullanarak, bir köşesi işaretli $n$ köşeli düzlem ağaçlarını sayın ve cevabı $n = 3$ için kontrol edin.
:::
