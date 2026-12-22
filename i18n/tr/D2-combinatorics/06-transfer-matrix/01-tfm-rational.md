---
title: Rasyonel üreteç fonksiyonlar
source: content/D2-combinatorics/06-transfer-matrix/01-tfm-rational.md
source_hash: "c9e76238"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir üreteç fonksiyon, $Q(0) \ne 0$ olan iki polinomun $P(x)/Q(x)$ oranı olduğunda rasyoneldir. D1, bir üreteç fonksiyonun ancak ve ancak belli bir noktadan sonra sabit katsayılı bir doğrusal indirgeme bağıntısını sağlayan bir dizinin üreteç fonksiyonu ise rasyonel olduğunu ispatladı. Bu kısım sonucu hatırlatır ve $Q$'nun köklerinin birim kök olduğu durumu inceler. O zaman katsayılar, bir tutarın madenî paralarla ödenme yollarının sayısında olduğu gibi, $n$'nin kalan sınıfına göre değişen $n$ polinomlarıdır.

## İndirgeme bağıntıları ve kesirler

@thm:gf-rational gereğince, bir $(a_n)$ dizisi $n \ge k$ için $a_n = c_1 a_{n-1} + \dots + c_k a_{n-k}$ bağıntısını ancak ve ancak üreteç fonksiyonu $Q(x) = 1 - c_1 x - \dots - c_k x^k$ ve $\deg P < k$ olmak üzere $P(x)/Q(x)$ ise sağlar. Kural yalnızca $n \ge k + d$ için geçerliyse, aynı ispat $\deg P < k + d$ verir. D1, basit kesirlerle (@rem:gf-partial-fractions) $a_n$'yi, $Q$'nun her $1/r_i$ kökü için bir tane olmak üzere $q_i(n) r_i^n$ terimlerinin toplamı olarak yazdı. Burada $q_i$, derecesi kökün katlılığından küçük bir polinomdur.

Buradan iki sonuç çıkar ve bunları bölüm boyunca kullanırız. $Q(x)$ paydası indirgeme bağıntısını verir, bu yüzden $Q$'yu ve ilk birkaç terimi bilmek yeter. Ayrıca $|r_i|$ değeri en büyük olan terim, $a_n$'nin büyümesini belirler. Bölümün geri kalanı, indirgeme bağıntısını önce yazmadan $Q$'yu bir determinant olarak bulur.

## Yarı polinomlar

Bazı sayımlar, $n$'nin kalan sınıfına bağlı olan $n$ polinomlarıdır. $n$'nin en çok iki parçalı bölüntülerinin sayısı $\lfloor n/2 \rfloor + 1$'dir. Bu, çift $n$ için $n/2 + 1$, tek $n$ için $n/2 + 1/2$ olur.

::: definition def:tfm-quasipolynomial (Yarı polinom)
$n \ge 0$ tam sayılarından karmaşık sayılara giden bir $f$ fonksiyonu, bir $N \ge 1$ tam sayısı ve $n \equiv i \pmod N$ olduğunda $f(n) = f_i(n)$ olacak şekilde $f_0, \dots, f_{N-1}$ polinomları varsa **yarı polinom** (quasipolynomial) olarak adlandırılır. $N$ sayısı $f$'nin bir periyodudur ve $f_i$ polinomlarının en büyük derecesi $f$'nin derecesidir.
:::

::: lean def:tfm-quasipolynomial
:::

$(-1)^n$ ya da bir $\zeta$ birim kökü için $\zeta^n$ gibi periyodik bir fonksiyon, derecesi 0 olan bir yarı polinomdur. Bunların polinomlarla çarpımları, örneğin $n (-1)^n$, ve bu tür çarpımların toplamları da öyledir. Sonraki teorem, bir rasyonel fonksiyonun verebileceği bütün örneklerin bunlar olduğunu söyler.

::: theorem thm:tfm-quasipolynomial (Yarı polinomlar ve birim kökler) {lean="none: partial fractions over roots of unity, long"}
$A(x) = \sum_n a_n x^n = P(x)/Q(x)$ olsun. Burada $\deg P < \deg Q$ ve $Q$'nun her kökü bir birim köktür. O zaman $a_n$ bir yarı polinomdur. $Q$'nun her $\zeta$ kökü için $\zeta^N = 1$ ise $N$ bir periyottur. Derece, $Q$'nun bir kökünün en büyük katlılığından küçüktür.
:::

::: proof
$Q(0) \ne 0$ olduğundan $Q$'nun her kökü bir $1/r$ sayısıdır ve $1/r$ ancak ve ancak $r$ birim kök ise birim köktür. @rem:gf-partial-fractions gereğince $P/Q$, $j$ sayısı $1/r$ kökünün katlılığını aşmayan $b/(1 - r x)^j$ terimlerinin toplamıdır. @eq:gf-negative-powers eşitliğinden
$$ [x^n] \frac{b}{(1 - r x)^j} = b \binom{n + j - 1}{j - 1} r^n . $$
Burada $\binom{n + j - 1}{j - 1}$, $n$'nin $j - 1$ dereceli bir polinomudur ve $r^N = 1$ olduğundan $r^n$ yalnızca $n$'nin $N$ modülündeki kalanına bağlıdır. Böylece her terim ve dolayısıyla $a_n$, periyodu $N$ ve derecesi en büyük $j$'den küçük olan bir yarı polinomdur.
:::

Karşıtı da doğrudur: periyodu $N$ ve derecesi $d$ olan bir yarı polinomun üreteç fonksiyonu, $\deg P < N(d + 1)$ olmak üzere $P(x)/(1 - x^N)^{d+1}$ biçimindedir. İspat @exr:tfm-converse alıştırmasındadır.

## Madenî paralarla ödeme

@prop:gf-change gereğince, $v_1, \dots, v_s$ değerli madenî paralarla $n$ tutarının ödenme yollarının sayısı şudur:
$$ c(n) = [x^n] \frac{1}{(1 - x^{v_1}) (1 - x^{v_2}) \cdots (1 - x^{v_s})} . $$ {#eq:tfm-coins}
Her $1 - x^{v}$ çarpanının kökleri $\zeta^v = 1$ olan $\zeta$ sayılarıdır. Yani paydanın kökleri birim köklerdir ve @thm:tfm-quasipolynomial gereğince $N = \operatorname{lcm}(v_1, \dots, v_s)$ bir periyottur. 1 sayısı her çarpanın köküdür, bu yüzden katlılığı $s$'dir ve başka hiçbir kökün katlılığı bundan büyük değildir.

::: proposition prop:tfm-coin-problem (Madenî para problemi) {lean="none: rests on the quasipolynomial theorem"}
$v_1, \dots, v_s$ değerli madenî paralarla $n$ tutarının ödenme yollarının sayısı olan $c(n)$, $n$ cinsinden periyodu $\operatorname{lcm}(v_1, \dots, v_s)$ ve derecesi en çok $s - 1$ olan bir yarı polinomdur. Değerlerin en büyük ortak böleni 1 ise
$$ c(n) = \frac{n^{s-1}}{(s - 1)! \, v_1 v_2 \cdots v_s} + (\text{derecesi en çok şu olan bir yarı polinom: } s - 2) . $$ {#eq:tfm-coin-leading}
:::

::: proof
İlk iddia, @thm:tfm-quasipolynomial teoreminin @eq:tfm-coins için söylediğidir. Değerlerin en büyük ortak böleni 1 olsun ve $\zeta \ne 1$ paydanın bir kökü olsun. Her $i$ için $\zeta^{v_i} = 1$ ise, $g = \gcd(v_1, \dots, v_s) = 1$ sayısı $v_i$'lerin tam sayı katlarının toplamı olduğundan $\zeta^g = 1$ olur ve $\zeta = 1$ çıkar. Demek ki bir çarpan $\zeta$'da sıfır olmaz ve $\zeta$'nın katlılığı en çok $s - 1$'dir. Bu kökün basit kesirlerdeki terimlerinin $n$ cinsinden derecesi en çok $s - 2$'dir. 1 kökü, $j \le s$ için $b_j/(1 - x)^j$ terimlerini verir. Basit kesirleri $(1 - x)^s$ ile çarpıp $x = 1$ koyun: $b_s$ dışındaki bütün terimler sıfır olur. $1 - x^v = (1 - x)(1 + x + \dots + x^{v-1})$ olduğundan
$$ b_s = \prod_{i=1}^{s} \frac{1}{1 + x + \dots + x^{v_i - 1}} \bigg|_{x = 1} = \frac{1}{v_1 \cdots v_s} , $$
ve $[x^n] (1 - x)^{-s} = \binom{n + s - 1}{s - 1} = n^{s-1}/(s - 1)! + (n \text{'nin daha düşük kuvvetleri})$ olur.
:::

1, 2 ve 5 değerli madenî paralarda baş terim $n^2/20$'dir. @fig:tfm-coins içindeki resim, 10 tutarının 10 ödeme yolunu düzlemin noktaları olarak çiziyor. Bir ödeme yolu, 2'lik ve 5'lik madenî para sayıları $e_2$ ve $e_5$ ile belirlenir, $2e_2 + 5e_5 \le n$ olur ve kalan tutar 1'lik madenî paralarla ödenir. Böylece $c(n)$, alanı $n^2/20$ olan bir üçgendeki tam sayı kafesinin noktalarını sayar. Aslında $c(n)$, her $n \ge 0$ için $(n + 4)^2/20$'ye en yakın tam sayıdır.

::: figure fig:tfm-coins {fig=d2-tfm-coins width=0.85}
10 tutarının 1, 2 ve 5 değerli madenî paralarla ödenme yolları, $2e_2 + 5e_5 \le 10$ olan $(e_2, e_5)$ noktaları olarak. 10 nokta, geriye bıraktıkları 1'lik madenî para sayısına göre renklendirilmiştir ve $2e_2 + 5e_5 = 10$ doğrusu, alanı $10^2/20 = 5$ olan üçgeni sınırlar.
:::

Madenî paraların $g > 1$ olan bir ortak böleni varsa yalnızca $g$'nin katları ödenebilir ve öbürleri için $c(n)$ sıfırdır. $\gcd = 1$ olduğunda @eq:tfm-coin-leading, bütün büyük $n$ için $c(n) > 0$ olduğunu gösterir. Ödenemeyen en büyük tutar, madenî paraların Frobenius sayısıdır. $\gcd(a, b) = 1$ olan iki $a$ ve $b$ madenî parası için bu sayı $ab - a - b$'dir. Yani 3'lük ve 5'lik madenî paralarla 8'den başlayarak her tutar ödenebilir, 7 ödenemez. İspat @exr:tfm-frobenius alıştırmasındadır.

## En çok üç parçalı bölüntüler

Eşlenik bölüntüye geçilerek görüldüğü gibi, $n$'nin en çok üç parçalı bölüntüleri, $n$'nin parçaları 1, 2 ve 3 arasından seçilen bölüntüleri kadardır, yani bu üç madenî parayla $n$ tutarının ödenme yolları kadardır. Bunların sayısına $p_3(n)$ deyin. $(1 - x)(1 - x^2)(1 - x^3)$ paydasının 1 kökü üç kez, $-1$ kökü bir kez, 1'den farklı iki küp birim kökü $\omega, \omega^2$ de birer kez bulunur. Basit kesirler şunu verir:
$$ p_3(n) = \frac{6n^2 + 36n + 47}{72} + \frac{(-1)^n}{8} + \frac{2}{9} \cos \frac{2\pi n}{3} . $$ {#eq:tfm-three-parts}
Bu, periyodu 6 ve derecesi 2 olan, baş terimi @eq:tfm-coin-leading içindeki $n^2/12$ olan bir yarı polinomdur. İlk terim $(n + 3)^2/12 - 7/72$'dir ve $7/72 + 1/8 + 2/9 = 32/72 < 1/2$ olur. Böylece $p_3(n)$, $(n + 3)^2/12$'ye en yakın tam sayıdır. $n = 6$ için bu $81/12 = 6.75$ eder ve 7'ye yuvarlanır: bölüntüler $6$, $5 + 1$, $4 + 2$, $3 + 3$, $4 + 1 + 1$, $3 + 2 + 1$ ve $2 + 2 + 2$'dir.

::: check chk:tfm-rational
1. $n^2 (-1)^n$, $2^n$ ve $\lfloor n/3 \rfloor$ ifadelerinden hangileri yarı polinomdur? Yarı polinom olanların her biri için bir periyot verin.
2. 12 tutarını 1, 2 ve 5 değerli madenî paralarla kaç yolla ödeyebilirsiniz? Sonucu $(12 + 4)^2/20$'ye en yakın tam sayıyla karşılaştırın.
3. $p_3(9)$ değerini @eq:tfm-three-parts ile bulun ve bölüntüleri listeleyin.
:::
