---
title: Çözümler
source: content/F13-proof-theory/09-bounded-arithmetic/solutions.md
source_hash: "36a018e9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:barm-opening

1. En çok 15. $x \cdot x + x = x \cdot (x + 1)$ sayısı en çok $99\,999 \cdot 100\,000$'dir, dolayısıyla en çok on basamağı vardır ve son çarpanın beş basamağı vardır.
2. İddia büyük $x$'ler hakkındadır. $x = 5$ için üsler 9 ve 5'tir. $x \ge 37$ ise $|x| \cdot |x|$, $x$'ten küçüktür ve büyük olan sayı $2^x$'tir.
3. En çok $x + 1$ adım atar ve bu, $x$'in bir polinomudur. $x$'in $n$ ikili basamağı varsa $\sqrt{x}$ en az $2^{(n - 1) / 2}$'dir. Bu, $n$'nin her polinomundan daha hızlı büyür.
:::

::: answer chk:barm-parikh

1. $\varphi(x)$'ten $\varphi(S(x))$'e adımı yalnızca $I$'daki $x$'ler için biliyoruz. $M$'nin $I$'nın dışındaki elemanları için hiçbir şey bilmiyoruz. Önüne $x \le a$ konunca adım onlar için basit bir nedenle doğrudur: $S(x) \le a$ öncülü yanlıştır.
2. $x$ terimi, çünkü $y \le y \cdot y \le x$'tir.
3. Evet. $x$ üzerinde tümevarımla, ikinin $x < y \le 2x + 1$ olan bir $y$ kuvvetinin var olduğu gösterilir: $y = S(x)$ ise $S(x)$ için $2y$'yi alın, değilse $y$'yi olduğu gibi bırakın. Teorem gereğince hiçbir ispat, ikinin $x$'in her polinomundan büyük bir kuvvetini vermez.
:::

::: answer chk:barm-smash

1. $|12| = 4$ ve $|16| = 5$'tir, dolayısıyla $12 \mathbin{\#} 16 = 2^{20} = 1\,048\,576$'dır.
2. Hayır. Birinci sayının üssü $(|x| \cdot |y| + 1) \cdot |z|$, ikincininki $|x| \cdot (|y| \cdot |z| + 1)$'dir. $|x| \ne |z|$ için bunlar farklıdır. $x = 1$, $y = 0$, $z = 0$ için $2^0 = 1$ ve $1 \mathbin{\#} 1 = 2$ elde ederiz.
3. Hayır. Bir ispat, $2^x \le t(x)$ olan bir $t$ terimi verirdi. @prop:barm-growth gereğince $t(x)$'in uzunluğu en çok $|x|$'in bir polinomu kadardır, oysa $2^x$'in uzunluğu $x + 1$'dir.
:::

::: answer chk:barm-cobham

1. İkili tabanda $6 = 110$ ve $7 = 111$'dir. Toplamlar 0, sonra $0 + 1 + 1 = 2$, sonra $4 + 1 + 1 = 6$, sonra $12 + 0 + 1 = 13$'tür.
2. $f(z) = 2^{|z|}$'dir, dolayısıyla uzunluğu $|z| + 1$'dir. Bir sınır $z \mathbin{\#} 1$'dir ve burada $f(z)$'ye eşittir.
3. Özyinelemede. $k$ olmadan $v$'nin uzunluğu, @ex:barm-unbounded içindeki gibi, her turda iki katına çıkabilir. O zaman son turların süresini hiçbir polinom sınırlamaz.
:::

::: answer chk:barm-formulas

1. İki niceleyicisi vardır ve $\exists$ ile başlar, dolayısıyla $\Sigma^b_2$'dedir. Değillemesi olan $\forall y \le x \, \exists z \le y \; \mathrm{rem}(x, z + \bar{2}) = 0$, $\Pi^b_2$'dedir.
2. Bir sayının önünde sıfır yoktur, ama $v$ kelimesinin önünde olabilir. 1 olmasaydı 1, 01 ve 001 kelimeleri aynı sayı olurdu.
3. $\exists y \le x \; \bigl( y \cdot y \le x \wedge z \cdot z = x \mathbin{\dot{-}} y \cdot y \bigr)$; burada $z$, “$x \mathbin{\dot{-}} y \cdot y$'nin tam sayı karekökü” teriminin yerine geçer.
:::

::: answer chk:barm-theories

1. $0, 1, 3, 6, 12, 25, 50, 100$. Bunlar yedi adımdır.
2. Adım, $\lfloor x / 4 \rfloor$'ün kökünü gerektirir ve polinom tümevarımı yalnızca $\lfloor x / 2 \rfloor$ hakkında bildiklerimizi verir. $B$'nin ikinci parçası eski kökü birlikte taşır.
3. İkinci atlama $x$'ten değil $x + e$'den başlar. Bu yüzden $C(e)$ bu başlangıç için de bilinmelidir.
:::

::: answer chk:barm-witnessing

1. $h$'nin @eq:barm-witness-recursion içindeki tanımında. $s(y)$ sınırı onu gösterim üzerinde sınırlı bir özyineleme yapar. İspat onu, kırpmanın hiçbir şey yapmadığını gösterdiği yerde yeniden kullanır: $E$ için bir tanık en çok $s(t_{u + 1})$'dir.
2. $\mathsf{FP}$'de, $x$'ten büyük bir asal sayı bulan bir fonksiyon olurdu. Bunun için, her durumda $x$'in uzunluğuna göre yalnızca polinom zaman gerektiren hiçbir algoritma bilmiyoruz.
3. Sayılar $0, 1, 2, 4, 9, 18, 37$, ikililer de $(0, 0)$, $(1, 0)$, $(1, 1)$, $(2, 1)$, $(3, 2)$, $(4, 3)$, $(6, 4)$'tür. Son adımda $b = 3$ ve $7^2 > 37$'dir.
:::

::: answer chk:barm-complexity

1. Birincisi. $\forall x \, \exists w \, (\dots)$ cümlesi o zaman doğrudur, ama onun $\mathsf{S}^1_2$'de bir ispatı elimizde yoktur. Bu yüzden tanık teoremi bir fonksiyon vermez.
2. @thm:barm-collapse teoreminin 1. maddesi gereğince her $i \ge 1$ için $\mathsf{T}^i_2 \subseteq \mathsf{S}^{i + 1}_2$ kapsaması. $\mathsf{S}^i_2 \subseteq \mathsf{T}^i_2$ kapsamaları için hiçbir şey öğrenmeyiz.
3. Bu bilinmiyor. $\mathrm{P} = \mathrm{NP}$ doğruysa $\Sigma^b_1$ formülleri yalnızca P'deki kümeleri tanımlar. Ama $\mathsf{S}^1_2$, bunların açık formüllere denk olduğunu ispatlayamıyor olabilir.
:::

::: answer chk:barm-computing

1. 1000 tur gerektirir. $2^{1000} - 1$'in kökü $2^{500} - 1$'dir, dolayısıyla arama $2^{500}$ test gerektirir.
2. İki parçada $s = 1$, $p = 2$ ve $s = 2$, $p = 1$'dir. Büyük olan sayılar $s = p = 2$'dir.
3. 2. satırda. $v$'nin uzunluğu her turda iki katına çıkar, dolayısıyla $v$'yi okumak ve yazmak $j$ numaralı turda yaklaşık $2^j$ adım alır.
:::

## Alıştırmalar

::: solution exr:barm-five-lengths
Uzunluklar $0, 1, 5, 5, 10$'dur. $x \mathbin{\#} 1 = 2^{|x|}$ olduğundan yalnızca 17 ve 31'in değeri aynıdır: 32.
:::

::: solution exr:barm-seven
$|7| = 3$'tür, dolayısıyla $7 \mathbin{\#} 7 = 2^9 = 512$'dir ve bu 10 basamaklı bir sayıdır. Yalnızca $y$'nin uzunluğu önemlidir, dolayısıyla $y$; 4, 5, 6 ya da 7 olabilir.
:::

::: solution exr:barm-four-growths

1. Fonksiyonun kendisi bir terimdir: $S(x) \cdot S(x) \cdot S(x) \cdot S(x) \cdot S(x)$.
2. $n = |x|$ ile $x \mathbin{\#} (x \mathbin{\#} x)$, $2^{n \cdot (n^2 + 1)}$'dir ve bu en az $2^{n^3}$'tür.
3. $x < 2^{|x|}$, $x^{|x|} \le 2^{|x| \cdot |x|} = x \mathbin{\#} x$ verir.
4. Hiçbir terim yoktur. $x$'in $n \ge 1$ basamağı varsa $y \ge 2^{(n - 1) / 2} - 1$'dir. Dolayısıyla $2^y$'nin uzunluğu $n$'nin her polinomunu aşar ve @prop:barm-growth bunu bir terim için yasaklar.
:::

::: solution exr:barm-thousand
$0, 1, 3, 7, 15, 31, 62, 125, 250, 500, 1000$. Bunlar on adımdır, yani $|1000|$ kadar. 1000, ikili tabanda 1111101000'dır. 1, 3, 7, 15, 31 ve 125'e giden adımlar bir ekler, çünkü bir 1 basamağı okurlar.
:::

::: solution exr:barm-smash-digit
Bütün $y$'ler için $|2y + 1| = |y| + 1$'dir. Dolayısıyla $x \mathbin{\#} (2y + 1)$'in üssü $|x| \cdot |y| + |x|$'tir ve $x \mathbin{\#} 1 = 2^{|x|}$'tir. $2y$ için $y > 0$ ise uzunluk $|y| + 1$'dir ve eşitlik geçerlidir. $y = 0$ için sol yan $x \mathbin{\#} 0 = 1$, sağ yan $2^{|x|}$'tir. Bunlar yalnızca $x = 0$ için eşittir.
:::

::: solution exr:barm-multiplication
$m(x, 0) = 0$ ve $m(x, z) = 2 \cdot m(x, \lfloor z / 2 \rfloor) + c(z \bmod 2, 0, x)$ olsun. Bu doğrudur, çünkü $z = 2 \lfloor z / 2 \rfloor + (z \bmod 2)$'dir. Toplam, @ex:barm-addition içindeki fonksiyondur. Sınır olarak $k(x, z) = (2x + 1) \mathbin{\#} (2z + 1)$ alın. Adım $x \cdot z$'yi verir ve
$$ x \cdot z < 2^{|x| + |z|} \le 2^{(|x| + 1) \cdot (|z| + 1)} = k(x, z) . $$
Demek ki $z$'nin basamakları üzerinde tümevarımla, kırpma hiç devreye girmez. $z = 5$ için $0, 1, 2, 5$'ten geçeriz. Değerler $0$, $0 + 6 = 6$, $12 + 0 = 12$ ve $24 + 6 = 30$'dur.
:::

::: solution exr:barm-no-smash

1. @prop:barm-growth önermesinin ispatındaki eşitsizliklerle terim üzerinde tümevarım kullanırız. $0$ ve $x$ için $c = 1$ alın. $c$, $t$'ye, $d$ de $s$'ye aitse $|S(t)| \le |t| + 1$ için $c + 1$, $t + s$ ve $t \cdot s$ için $c + d + 1$ iş görür.
2. $|x \mathbin{\#} x| = |x|^2 + 1$'dir. $|x| \ge 2c$ ise, $|x| \ge 1$ için $c |x| + c \le 2c |x| \le |x|^2$'dir. Dolayısıyla $t(x)$'in basamağı $x \mathbin{\#} x$'inkinden azdır.
3. Hayır. @thm:barm-parikh gereğince $+$ ve $\cdot$ ile yapılan ve bütün $x$'ler için $x \mathbin{\#} x \le t(x)$ olan bir $t$ terimi olurdu. Bu, 2. maddeye aykırıdır.
:::

::: solution exr:barm-mod-three
Şu formül için tümevarım kullanırız:
$$ \exists q \le x \; \bigl( x = 3q \; \vee \; x = 3q + 1 \; \vee \; x = 3q + 2 \bigr) . $$
$x = 0$ için $q = 0$ alın. Adımda $x = 3q$ ya da $x = 3q + 1$ ise aynı $q$, $S(x)$ için iş görür. $x = 3q + 2$ ise $S(x) = 3 (q + 1)$ ve $q + 1 \le S(x)$'tir.

Şimdi $r, r' \le 2$ olmak üzere $3q + r = 3q' + r'$ olsun. $q < q'$ ise $q + 1 \le q'$ ve $3q + r < 3q + 3 \le 3q' + r'$ olur. Bu bir çelişkidir. Aynı biçimde $q' < q$ de olanaksızdır. Demek ki $q = q'$ ve dolayısıyla $r = r'$'dür.
:::

::: solution exr:barm-two-variables
@thm:barm-parikh gereğince, $\exists y \le t(x_1, x_2) \, \theta$ ispatlanabilir ve dolayısıyla bütün sayılar için doğru olacak biçimde bir $t(x_1, x_2)$ terimi vardır. Terim üzerinde tümevarımla $t(a, b) \le (a + b + 2)^k$ olan bir $k$ vardır. $0$, $x_1$ ve $x_2$ için $k = 1$ alın. $k$ ve $l$, $t$ ve $s$'ye aitse çarpım için $k + l$ iş görür. $S(t)$ için $k + 1$, $t + s$ için de $k + l + 1$ iş görür, çünkü $u \ge 2$ için $u^k + u^l \le 2 u^{k + l} \le u^{k + l + 1}$'dir.

Yalnızca $a$'ya bağlı bir sınır her zaman olanaklı değildir. $\theta$ olarak $y = x_2$'yi alın.
:::

::: solution exr:barm-prime

1. $\forall y \le x \; \bigl( \bar{1} < x \wedge (y \le \bar{1} \vee y = x \vee \mathrm{rem}(x, y) \ne 0) \bigr)$. $x = 0$ ve $x = 1$ için $\bar{1} < x$ parçası yanlıştır. $x = 2$ için her $y \le 2$ parantezi sağlar.
2. $P(x)$, 1. maddenin formülü olsun. $\mathrm{div}$ bölüm için sembol olmak üzere $\exists u \le x \; \bigl( \mathrm{rem}(x, u) = 0 \wedge P(u) \wedge P(\mathrm{div}(x, u)) \bigr)$'yu alın. Parantez içindeki parça @lem:barm-closure gereğince $\Pi^b_1$'dedir, dolayısıyla formül $\Sigma^b_2$'dedir. Asallık testi bir fonksiyon sembolüyse parantez içindeki parça açıktır ve formül $\Sigma^b_1$'dedir.
:::

::: solution exr:barm-one-quantifier
Bir $w = \langle u, v \rangle$ sayısı iki tanığı birlikte tutar.

1. $\exists w \le \langle x, y \rangle \; \bigl( \ell(w) \cdot \ell(w) = x \wedge r(w) \cdot r(w) \cdot r(w) = y \bigr)$. Tanık $\langle 6, 3 \rangle = 9^2 + 6 = 87$, sınır $\langle 36, 27 \rangle = 63^2 + 36 = 4005$'tir.
2. $\vee$ ile aynı formül. Şimdi $\langle 0, 3 \rangle = 9$ bir tanıktır ve sınır $\langle 35, 27 \rangle = 62^2 + 35 = 3879$'dur. $w \cdot w = x$ ya da $w \cdot w \cdot w = y$ olan bir $w \le x + y$ istemek de yeterdi ve o zaman 3 bir tanıktır.
3. $u^3$, $u \cdot u \cdot u$'nun kısaltması olmak üzere $\exists w \le \langle x, x \rangle \; \bigl( r(w) \le \ell(w) \wedge \ell(w)^3 + r(w)^3 = x \bigr)$. $35 = 27 + 8$ olduğundan tanık $\langle 3, 2 \rangle = 5^2 + 3 = 28$'dir. Sınır $70^2 + 35 = 4935$'tir.
:::

::: solution exr:barm-other-proofs

1. $D(y)$, $\forall x \le y \, A(x)$ olsun. $D(0)$, $A(0)$'dır. $D(y)$'nin sağlandığını varsayalım. O zaman $A(x)$ bütün $x \le y$'ler için, özellikle en çok $y$ olan $\lfloor S(y) / 2 \rfloor$ için sağlanır. Demek ki $A(S(y))$, onunla birlikte $D(S(y))$ sağlanır. $D$ formülü $\Pi^b_{i + 1}$'dedir. Onun için olağan tümevarım, $D$'nin yanlış olduğu bir yerden aşağı inerek, $\Sigma^b_{i + 1}$ için olağan tümevarımdan çıkar. Demek ki bu, $\mathsf{T}^{i + 1}_2$'de bir ispattır; @prop:barm-s-in-t ise yalnızca $\mathsf{T}^i_2$'yi gerektirir.
2. $C(0)$ sağlansın, bütün $x$'ler için $C(\lfloor x / 2 \rfloor)$, $C(x)$'i gerektirsin ve $C(a)$'nın yanlış olduğunu varsayalım. $D(u)$, $\neg C(\mathrm{top}(a, |a| \mathbin{\dot{-}} u))$ olsun. Bu, $\Sigma^b_i$'dedir. $D(0)$ sağlanır, çünkü $\mathrm{top}(a, |a|) = a$'dır. $D(u)$'nun sağlandığını varsayalım. $u < |a|$ ise $\mathrm{top}(a, |a| \mathbin{\dot{-}} S(u))$, $\mathrm{top}(a, |a| \mathbin{\dot{-}} u)$'nun yarısıdır. $C$ bir sayı için yanlışsa yarısı için de yanlıştır, dolayısıyla $D(S(u))$ sağlanır. $u \ge |a|$ ise iki sayı da 0'dır. Tümevarım gereğince $D(|a|)$ sağlanır ve bu, $C(0)$'ın yanlış olduğunu söyler. Bu bir çelişkidir.
:::

::: solution exr:barm-needs-smash

1. $f$'nin tanımı üzerinde tümevarım kullanırız. Temel fonksiyonlar için doğrudur: $|x + y| \le |x| + |y| + 1$ ve $|x \cdot y| \le |x| + |y|$'dir, öbürleri en çok bir basamak ekler. Bir bileşke için içteki fonksiyonların eşitsizliklerini dıştaki fonksiyonunkinde yerine koyun. Sonuç yine sabit çarpı $|x_1| + \dots + |x_k|$ artı bir sabittir. Bir özyinelemenin bir değeri, ya $g$'nin bir değeridir ya da en çok $k$'nin bir değeri kadardır. Demek ki iki sabitin büyüğü iş görür.
2. $x \mathbin{\#} x$ fonksiyonu $\mathsf{FP}$'dedir ve $|x|^2 + 1$ uzunluğu büyük $x$'ler için $c |x| + c$'nin altında değildir. Özyineleme için $k$ sınırını kullandık. O olmadan @ex:barm-unbounded yalnızca $\cdot$ gerektirir ve $2^{|z|}$ basamaklı değerler verir.
3. 1. madde değerlerin uzunluğu hakkında bir önermedir. 0 ve 1 değerlerinin uzunluğu en çok 1'dir, dolayısıyla onu her durumda sağlarlar. Böyle bir fonksiyonun $\mathcal{C}_0$'da olmadığını göstermek için, değere giden yol hakkında bir akıl yürütme gerekirdi.
:::

::: solution exr:barm-parikh-cuts

1. Temel aksiyomların ve tümevarım kuralının esas formülleri sınırlıdır, dolayısıyla $\Phi$'dedirler. $\Phi$ kümesi literalleri içerir ve değilleme, parça alma ve yerine koyma altında kapalıdır. @thm:frag-free-cut teoreminin 1. maddesi gereğince bütün kesme formülleri $\Phi$'de olan bir türetim vardır. İçindeki her formül, son sekuentin ya da bir kesme formülünün bir parçasıdır veya bir aksiyoma ya da bir tümevarıma aittir. Demek ki sınırlıdır ya da $\exists y \, \theta(\vec{x}, y)$'dir.
2. Yükseklik üzerinde tümevarım kullanırız. Bütün terimler argümanlarıyla birlikte büyür, dolayısıyla her zaman daha büyük bir terim alabiliriz.
   - *Aksiyom.* $t = 0$ alın. Esas formüller sınırlıdır ve sekuentte kalır.
   - *Esas formülü $\exists y \, \theta$ olan $\exists$ kuralı.* Öncül, bir $t$ terimiyle $\Delta, \theta(\vec{x}, s), \exists y \, \theta$'dır. O zaman $t + s$ iş görür.
   - *Öbür $\exists$ kuralları ile $\wedge$ ve $\vee$ kuralları.* Öncülün terimini ya da iki öncülün terimlerinin toplamını alın. Sınırlı bir formül üzerinde kesme aynı biçimde ele alınır. Bir değişken sonuçta geçmiyorsa onun yerine 0 koyun.
   - *$\forall$ kuralı.* Esas formül $\forall u \, (u \le s \rightarrow B(u))$'dur ve öncülün bir $t(u)$ terimi vardır. $t(s)$'yi alın. Esas formül yanlışsa $\neg B(u)$'yu sağlayan bir $u \le s$ vardır. Bu $u$ için öncül, $\Delta$'nın doğru bir formülünü ya da $\theta$'yı sağlayan bir $y \le t(u) \le t(s)$ verir.
   - *Tümevarım.* Öncül, bir $t(z)$ terimiyle $\Delta, \neg A(z), A(S(z)), \exists y \, \theta$'dır ve sonuçta $\neg A(0), A(r)$ vardır. $t(r)$'yi alın. $\Delta$'nın hiçbir formülünün doğru olmadığını ve hiçbir $y \le t(r)$'nin $\theta$'yı sağlamadığını varsayalım. $z < r$ için $t(z) \le t(r)$'dir, dolayısıyla öncül $A(z)$'nin $A(S(z))$'yi gerektirdiğini söyler. Sınırlı $z \le r \rightarrow A(z)$ formülü için tümevarım gereğince $A(0)$, $A(r)$'yi gerektirir.

   Sonunda $\Delta$ boştur ve $\exists y \le t \, \theta(\vec{x}, y)$ ispatlanabilir.
:::

::: solution exr:barm-shortest-witness
$D(w)$, $\exists y \le t \; \bigl( B(y) \wedge |y| \le |t| \mathbin{\dot{-}} |w| \bigr)$ olsun. Bu bir $\Sigma^b_1$ formülüdür. $D(0)$ sağlanır, çünkü bir $y \le t$ tanığı vardır ve o zaman $|y| \le |t|$'dir.

$D(t)$ sağlanıyorsa $|y| \le 0$ olan bir tanık vardır. Bu $y = 0$'dır ve hiçbir uzunluk daha küçük değildir. Şimdi $D(t)$ yanlış olsun. O zaman polinom tümevarımının adımı bir yerde yürümez: $w' = \lfloor w / 2 \rfloor$ için $D(w')$ sağlanacak ve $D(w)$ yanlış olacak biçimde bir $w$ vardır. Burada $w > 0$'dır, dolayısıyla $|w| = |w'| + 1$'dir. $y$, $|y| \le |t| \mathbin{\dot{-}} |w'|$ olan bir tanık olsun. $B(z)$'yi sağlayan her $z \le t$ için, $D(w)$ yanlış olduğundan $|z| > |t| \mathbin{\dot{-}} |w|$'dir. Dolayısıyla $|z| \ge |t| \mathbin{\dot{-}} |w'| \ge |y|$'dir.

Tümevarım olanaklı uzunluklardan geçer ve bunlar yalnızca $|t| + 1$ tanedir. En küçük $y$'yi aynı biçimde bulmak için $t$'ye kadar bütün değerlerden geçerdik ve bu, olağan bir tümevarımdır. $\mathsf{T}^1_2$'de yürür.
:::

::: solution exr:barm-linear-memory

1. Her niceleyicinin, $x$'te ve daha dıştaki değişkenlerde bir terim olan bir $s$ sınırı vardır. Bütün terimlerde, içten dışa doğru, her değişkenin yerine sınırını koyun. Bu, yalnızca $x$ değişkeni olan ve bütün değerlerin üstünde kalan sonlu sayıda terim verir. @cor:barm-no-exponential sonucunun ispatındaki gibi bunların her biri bir $k$ için en çok $(x + 2)^k$'dir ve en büyük $k$'yi alırız. $x + 2 \le 2^{|x| + 1} = 2^n$ olduğundan değerler en çok $2^{kn}$'dir ve en çok $k n + 1$ basamakları vardır.
2. Bir toplam ve bir karşılaştırma için makine iki sayıyı ve bir eldeyi tutar. $a$ ile $b$'nin çarpımı için $b$'nin basamaklarını dolaşır, kısmi sonucu iki katına çıkarır ve basamak 1 ise $a$'yı ekler. $a$, $b$, en çok $2m$ basamaklı bir sayı ve $b$'deki yer için bir işaret gerekir.
3. Atomik bir formül için terimleri birer işlem yaparak hesaplayın ve karşılaştırın. $\neg$, $\wedge$ ve $\vee$ için parçaların doğruluk değerlerini aynı bellekte birbiri ardına bulun ve sonuç için bir basamak tutun. $\exists y \le s \, \psi$ için $s$'nin değerini hesaplayın. Sonra $y$'yi 0'dan bu değere kadar dolaştırın ve her seferinde, yine aynı bellekte, $\psi$'nin doğruluk değerini bulun. $\forall$ için aynısını yapın. Makine her an, bulunulan yeri saran her niceleyici için bir değer ve bir sınır, ayrıca sabit sayıda kısmi sonuç tutar. Bu sayı yalnızca $\varphi$'ye bağlıdır. Demek ki $O(n)$ hücre yeter.
4. Bir niceleyicinin en çok $2^{kn} + 1$ turu vardır. Birbirinin içinde en çok $q$ niceleyici varsa, atomik bir formül en çok $r \cdot (2^{kn} + 1)^q$ kez test edilir. Burada $r$ atomik formüllerin sayısıdır. Her test polinom sayıda adım alır. Bunların tamamı bir $d$ için en çok $2^{dn}$'dir.
5. 1. maddede değerlerin uzunlukları şimdi, @prop:barm-growth gereğince, en çok $n$'nin bir polinomu kadardır. 3. maddenin makinesi aynıdır, ama polinom büyüklükte bir bellek gerektirir ve süre, bir $p$ polinomu için $2^{p(n)}$ olabilir.
:::

::: solution exr:barm-gcd-steps

1. İkililer, bölümler $2, 1, 2, 12$ olmak üzere $(99, 37)$, $(37, 25)$, $(25, 12)$, $(12, 1)$, $(1, 0)$'dır. Demek ki $g = 1$'dir. Adım $(p, q)$'nun yerine $(p k + q, p)$'yi koyar. $(1, 0)$'dan $(2, 1)$, $(3, 2)$, $(8, 3)$, $(99, 8)$'i, $(p', q')$ için de $(0, 1)$'den $(1, 0)$, $(1, 1)$, $(3, 1)$, $(37, 3)$ ikililerini elde ederiz. Eşitlik $3 \cdot 99 = 8 \cdot 37 + 1$'dir.
2. `GCD` ve bir sayaçla şu tabloyu elde ederiz. Son bölmeden sonraki turlar yalnızca sayıları olduğu gibi tutar. Demek ki 12 sınırının karşısında 4 bölme, 24'ün karşısında 17 bölme vardır.

| $a, b$ | Tur | Bölme | Adım |
| --- | --- | --- | --- |
| 99, 37 | 12 | 4 | 3693 |
| 4181, 2584 | 24 | 17 | 13 484 |

İkinci ikili, Fibonacci dizisinin iki komşusundan oluşur. Sonuncusu dışında bütün bölümler 1'dir, bu yüzden sayılar olabildiğince yavaş azalır.
:::

::: solution exr:barm-lean-binary
`a / 2 ^ (a - u)` sayıları, `a < 2 ^ a` olduğundan, `u = 0` için 0 ile başlar. `u < a` olduğu sürece her biri bir sonrakinin yarısıdır ve sonuncusu `a`'dır. Metindeki ispat yalnızca $|a|$ adım gerektirir, bu ise `a` adım alır. Lean'de bir ispat için bu fark etmez.

```lean
theorem binary_induction (A : ℕ → Prop) (zero : A 0)
    (step : ∀ x, A (x / 2) → A x) (a : ℕ) : A a := by
  have climb : ∀ u, u ≤ a → A (a / 2 ^ (a - u)) := by
    intro u
    induction u with
    | zero =>
      intro _
      rw [Nat.sub_zero, Nat.div_eq_of_lt Nat.lt_two_pow_self]
      exact zero
    | succ u ih =>
      intro hu
      apply step
      rw [Nat.div_div_eq_div_mul, ← pow_succ]
      have h : a - (u + 1) + 1 = a - u := by omega
      rw [h]
      exact ih (by omega)
  simpa using climb a le_rfl
```
:::
