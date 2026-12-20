---
title: Bölüm halkaları
source: content/A4-rings/02-quotient-rings/01-rquo-quotients.md
source_hash: "14ba4b43"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümde, Bölüm 1'deki gibi, her halkanın bir $1$ elemanı vardır ama halkanın @sec:rquo-prime-maximal kısmına kadar değişmeli olması gerekmez. $I$, bir $R$ [[ring|halkasının]] bir [[ideal|ideali]] olsun. O zaman $I$, $(R, +)$ değişmeli grubunun bir alt grubudur ve değişmeli bir grubun her alt grubu normaldir. Böylece A3, $R/I$ [[quotient-group|bölüm grubunu]] verir. Elemanları
$$ a + I = \{a + x : x \in I\}, $$
yan kümeleridir ve toplamı $(a + I) + (b + I) = (a + b) + I$ olur. $a + I$ ve $b + I$ yan kümeleri ancak ve ancak $a - b \in I$ ise eşittir. İdeal belli olduğunda $a + I$ için $\bar a$ da yazarız ve $a$'ya $\bar a$ sınıfının temsilcisi deriz.

## İki sınıfın çarpımı

$R$ halkasının ikinci bir işlemi vardır ve sınıfların onu devralmasını istiyoruz. Doğal kural şudur:
$$ (a + I)(b + I) = ab + I . $$ {#eq:rquo-product}
Kural temsilcilere bağlı olmamalıdır. İdeal burada devreye girer.

::: proposition prop:rquo-well-defined (Çarpım iyi tanımlıdır)
$I$, $(R, +)$ grubunun bir alt grubu olsun. @eq:rquo-product kuralı, $R$ içindeki bütün $a$ ve $b$ için ancak ve ancak $I$, $R$'nin iki yanlı bir ideali ise iyi tanımlıdır.
:::

::: proof
$I$ bir ideal olsun ve $x$, $y$ elemanları $I$ içinde olmak üzere $a' = a + x$ ve $b' = b + y$ alalım. O zaman
$$ a'b' = ab + ay + xb + xy . $$
$ay$, $xb$ ve $xy$ terimleri $I$ içindedir, çünkü $I$ çarpımları iki yandan da emer. Yani $a'b' - ab \in I$ ve $a'b' + I = ab + I$ olur.

Tersine, kuralın iyi tanımlı olduğunu varsayalım ve $x \in I$, $r \in R$ alalım. O zaman $x + I = 0 + I$ olur. Kural $(x + I)(r + I) = xr + I$ ve ayrıca $(0 + I)(r + I) = 0 + I$ verir, dolayısıyla $xr \in I$ olur. Aynı biçimde $(r + I)(x + I) = (r + I)(0 + I)$ eşitliği $rx \in I$ verir. Yani $I$ bir idealdir.
:::

::: lean prop:rquo-well-defined
:::

Bu ispat, A3'teki @prop:hom-quotient-group ispatıdır; yalnızca grup işleminin yerinde bir çarpım vardır. Orada normallik, yan kümelerin çarpımını iyi tanımlı yapıyordu. Burada @def:rng-ideal içindeki emme özelliği aynı işi görür.

::: definition def:rquo-quotient-ring (Bölüm halkası)
$I$, $R$'nin bir ideali olsun. $a + I$ yan kümelerinin $R/I$ kümesine, $(a + I) + (b + I) = (a + b) + I$ toplamı ve @eq:rquo-product çarpımıyla birlikte $R$'nin $I$ idealine göre **bölüm halkası** (quotient ring) denir ve “$R$ modülo $I$” diye okunur. $\pi : R \to R/I$, $\pi(a) = a + I$ dönüşümüne bölüm dönüşümü denir.
:::

::: lean def:rquo-quotient-ring
:::

Halka aksiyomları $R/I$ içinde geçerlidir, çünkü temsilciler için geçerlidir: örneğin $(\bar a \bar b)\bar c = \overline{(ab)c} = \overline{a(bc)} = \bar a(\bar b \bar c)$. $R/I$'nin sıfırı $\bar 0 = I$, birim elemanı $\bar 1$'dir. $R$ değişmeliyse $R/I$ de değişmelidir. $\pi$ bölüm dönüşümü, işlemlerin tanımı gereği bir halka homomorfizmasıdır ve örtendir. Çekirdeği, $a + I = I$ olan $a$ elemanlarının kümesidir, yani $I$'dır. Böylece her ideal bir halka homomorfizmasının çekirdeğidir. @thm:rng-kernel-ideal ile birlikte bu, aşağıdaki sonucu verir.

::: proposition prop:rquo-ideals-kernels (İdealler çekirdeklerdir)
$R$'nin bir alt kümesi, ancak ve ancak $R$'den çıkan bir [[ring-homomorphism|halka homomorfizmasının]] [[ring-kernel|çekirdeği]] ise bir idealdir.
:::

::: lean prop:rquo-ideals-kernels
:::

$R/R$ bölüm halkası sıfır halkasıdır ve $R/\{0\}$, $R$'nin bir kopyasıdır.

## $n$ modülünde tam sayılar

$R = \mathbb{Z}$ ve $n \geq 1$ için $I = n\mathbb{Z}$ alınırsa sınıflar, ispatlar üzerine eşlik eden ciltteki $n$ modülünde [[residue-class|kalan sınıflarıdır]]. Bunlardan $n$ tane vardır, temsilcileri $0, 1, \dots, n - 1$'dir ve $\mathbb{Z}/n\mathbb{Z}$ işlemleri, A3'teki ve Bölüm 1'deki $\mathbb{Z}/n$ işlemleridir. Yani $\mathbb{Z}/n$ halkası bir bölüm halkasıdır. @fig:rquo-cosets-z, $n = 5$ için beş sınıfı çiziyor.

::: figure fig:rquo-cosets-z {fig=a4-rquo-cosets-z width=0.95}
$-7$ ile $12$ arasındaki tam sayılar, her biri 5 modülündeki sınıfıyla işaretlenmiştir. Alttaki her satır bir $r + 5\mathbb{Z}$ sınıfını içerir. Beş satır üstteki satırı örter ve hiçbir tam sayı iki satırda yer almaz.
:::

## Temsilcilerle hesap

Bir bölüm halkasında hesap yapmak için her sınıftan birer temsilci içeren bir kümeye ve herhangi bir elemanın temsilcisini bulmanın bir yoluna ihtiyacımız var. $\mathbb{Z}/n$ için $n$'ye bölümden kalan ikisini de sağlar. Polinomlar için kalanlı bölme aynı işi görür.

::: example ex:rquo-reals-mod-x2 ($x^2 + 1$ modülünde gerçek polinomlar)
$R = \mathbb{R}[x]$ ve $I = (x^2 + 1)$ olsun; $I$, $x^2 + 1$'in katlarından oluşur. Kalanlı bölmeyle (@prop:minp-division), $\mathbb{R}[x]$ içindeki her $f$, tek bir $a$, $b$ gerçek sayı çifti için $q(x^2 + 1) + a + bx$ biçimindedir. Yani her sınıfın derecesi 2'den küçük olan tek bir $a + bx$ temsilcisi vardır. $x$'in sınıfını $\alpha$ ile gösterelim. O zaman $\alpha^2 + 1 = \bar 0$, yani $\alpha^2 = -1$ olur ve iki sınıfın çarpımı şudur:
$$ (a + b\alpha)(c + d\alpha) = ac + (ad + bc)\alpha + bd\alpha^2 = (ac - bd) + (ad + bc)\alpha . $$
Bu, $a + bi$ ve $c + di$ karmaşık sayılarının çarpımıdır. @sec:rquo-first bunu kesinleştirir.
:::

Aynı yöntem, bir $F$ cismi üzerinde derecesi $n \geq 1$ olan her $f$ polinomu için işler. $F[x]/(f)$ halkasının her sınıfının, derecesi $n$'den küçük olan tek bir temsilcisi vardır: $f$'ye bölümden kalan. A2 bunu @prop:quo-polys-mod-p olarak ispatladı; orada $F[x]/(f)$ bir bölüm uzayıydı: $1, x, \dots, x^{n - 1}$ sınıfları bir taban oluşturur. Şimdi bölüm halkasının bir çarpımı da vardır.

::: example ex:rquo-gaussian-mod-3 (3 modülünde Gauss tam sayıları)
$R = \mathbb{Z}[i]$ ve $I = (3)$ olsun; $I$, $3(c + di) = 3c + 3di$ katlarından oluşur. Yani $a + bi$ ve $a' + b'i$, ancak ve ancak $3$ hem $a - a'$ hem $b - b'$ farkını bölüyorsa aynı sınıftadır. Her sınıfın, $a$ ve $b$ değerleri $\{0, 1, 2\}$ içinde olan tek bir $a + bi$ temsilcisi vardır ve $\mathbb{Z}[i]/(3)$ dokuz elemanlıdır (@fig:rquo-gaussian-classes). Örneğin $(1 + i)(1 + 2i) = -1 + 3i$ çarpımının temsilcisi $2$'dir. @sec:rquo-adjoin bu halkanın bir cisim olduğunu gösterir.
:::

::: figure fig:rquo-gaussian-classes {fig=a4-rquo-gaussian-classes width=0.85}
$\mathbb{Z}[i]$'nin 3 modülündeki dokuz sınıfı. Gölgeli karo, $0 \le a, b \le 2$ olan dokuz $a + bi$ temsilcisini içerir. $3$ ve $3i$ okları karoyu komşularına taşır ve her karo her sınıftan bir nokta içerir.
:::

## Tek yanlı idealler yetmez

@prop:rquo-well-defined ispatı idealin iki yanını da kullanır. Sağ ideal olmayan bir sol ideal, bir halka vermez.

::: pitfall pit:rquo-one-sided (Bir sol ideal bölüm halkası vermez)
$M_2(\mathbb{R})$ içinde $L$, ikinci sütunu sıfır olan matrislerin kümesi olsun. O zaman $L$ bir sol idealdir: $X$'in ikinci sütunu sıfırsa $AX$'in de ikinci sütunu sıfırdır. Sağ ideal değildir ve sınıfların çarpımı iyi tanımlı değildir. $L$ içinden $E = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$ alın; böylece $E + L = 0 + L$ olur. $B = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ ile $EB = B$ bulunur ve bu $L$ içinde değildir, oysa $0 \cdot B = 0$'dır. Yani $(E + L)(B + L)$ hem $B + L$ hem $0 + L$ olurdu ve bunlar farklı sınıflardır.
:::

Değişmeli bir halkada sol, sağ ve iki yanlı idealler arasında fark yoktur ve bu tuzak ortaya çıkmaz. @prop:rng-matrix-ideals gereğince $M_n(F)$ halkasının yalnızca $\{0\}$ ve $M_n(F)$ iki yanlı idealleri vardır, bu yüzden bölüm halkaları yalnızca kendisi ve sıfır halkasıdır.

::: check chk:rquo-quotients
1. $\mathbb{Z}/7$ içinde önce indirgeyerek $\overline{100} \cdot \overline{45}$ değerini bulun.
2. $\mathbb{R}[x]/(x^2 + 1)$ içinde $x^3 + 2x^2 + 3$ polinomunun sınıfını $a + b\alpha$ olarak yazın.
3. $\mathbb{Z}[i]/(3)$ içinde $(2 + i)^2$ elemanının temsilcisini bulun.
4. $\mathbb{Q}$ içinde $2\mathbb{Z}$ bir alt gruptur ama ideal değildir. Aynı sınıfın iki temsilcisiyle $(a + 2\mathbb{Z})(b + 2\mathbb{Z}) = ab + 2\mathbb{Z}$ kuralının iyi tanımlı olmadığını gösterin.
:::
