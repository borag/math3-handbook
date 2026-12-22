---
title: Çözümler
source: content/T4-elliptic-curves/05-two-descent/solutions.md
source_hash: "4ca99fbc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tdsc-map
1. $-12 = -3 \cdot 2^2$ için sınıf $-3$, $50 = 2 \cdot 5^2$ için sınıf 2 ve $-1/8 = -8/8^2$ için sınıf $-2$'dir.
2. $T_1 + T_2 = T_3$ olduğundan $\delta(T_1 + T_2) = \delta(T_3) = (-6, -12) = (-6, -3)$. Çarpım $(-1, -6)(6, 2) = (-6, -12)$ olur ve aynı sınıftır. 3. $\delta$ yalnızca $x$'e bağlıdır ve $-P = (x, -y)$ noktasının $x$'i aynıdır.
:::

::: answer chk:tdsc-candidates
1. Çarpımlar $(e_1 - e_2)(e_1 - e_3) = -1$ ve $(e_2 - e_1)(e_2 - e_3) = 2$'dir. Buna göre $d_1 \in \{1, -1\}$ ve $d_2 \in \{\pm 1, \pm 2\}$. 2. $16 = 2^{r + 2}$ olduğundan $r = 2$. 3. Denklemler $v^2 - u^2 = t^2$ ve $u^2 + w^2 = t^2$'dir. $(u, v, w, t) = (0, 1, 1, 1)$ noktası bu denklemleri sağlar ve $T_1 = (0, 0)$ noktasına gider.
:::

::: answer chk:tdsc-local
1. $\mathbb{Q}_2$ içinde yalnızca 17 bir karedir: $3 \equiv 3$ ve $-1 \equiv 7 \pmod 8$, ayrıca 6'nın değerlemesi tek sayıdır. $\mathbb{Q}_3$ içinde hiçbiri kare değildir: 2 ve $-1 \equiv 2$ mod 3'te kare değildir ve 3'ün değerlemesi tek sayıdır.
2. Hayır. İlk denklem $-u^2 - v^2 = 2t^2$ olur. Bu denklem $\mathbb{R}$ üzerinde $u = v = t = 0$ olmasını gerektirir, sonra ikinci denklem $w = 0$ verir. Bu, $d_1d_2 > 0$ testiyle uyuşur. 3. Denklemler homojendir, bu yüzden bir nokta $p$'nin bir kuvvetiyle ölçeklenebilir.
:::

::: answer chk:tdsc-examples
1. $\delta(T_1) = (-100, -10) = (-1, -10)$, $\delta(T_2) = (10, 200) = (10, 2)$ ve $\delta(T_3) = (-10, -20) = (-10, -5)$.
2. $(-4)^3 + 100 = 36 = 6^2$. $(-4, 6)$ noktasındaki teğetin eğimi $(48 - 25)/12 = 23/12$'dir, dolayısıyla $x(2P) = 529/144 + 8 = 1681/144$. Bu, $c = 41/6$ için $c^2/4$'tür. $c$, dik kenarları $3/2$ ve $20/3$ olan, alanı 5 olan üçgenin hipotenüsüdür.
3. $18^3 - 36 \cdot 18 = 5184 = 72^2$ ve $\delta(18, 72) = (18, 12) = (2, 3)$.
:::

::: answer chk:tdsc-isogeny
1. Eş eğri $y^2 = x^3 - 20x$'tir ve $\bar{\alpha}(\bar{T}) = -20$, yani $-5$'tir. 2. $-1$ ve $-7$ sınıfları: bunlar için $dM^4 + (7/d)e^4$ ifadesinin her iki terimi de negatiftir. 3. $2^r = 2 \cdot 2/4 = 1$, dolayısıyla $r = 0$.
:::

::: answer chk:tdsc-selmer
1. Burada $32 = 2^{s+2}$ olduğundan $s = 3$ ve nokta $f \geq 1$ verir. Dolayısıyla $r$ 1, 2 ya da 3'tür. 2. Bir örtünün rasyonel noktası, $\mathbb{R}$ üzerinde ve her $\mathbb{Q}_p$ üzerinde bir noktadır. 3. $x = 0$ ve $z = 1$ ile $4y^3 = -5$ olur ve $y = -(5/4)^{1/3}$ gerçek bir sayıdır.
:::

## Alıştırmalar

::: solution exr:tdsc-image-origin
Burada $\delta(0, 0) = ((e_1 - e_2)(e_1 - e_3), \, 0 - 1) = (-1, -1)$. Sonra $\delta(1, 0) = (1, (e_2 - e_1)(e_2 - e_3)) = (1, 2)$ ve $\delta(-1, 0) = (-1, -2)$. Çarpım $(1, 4)$ olur. Bu, kareler modülünde $(1, 1)$'dir. $T_1 + T_2 + T_3 = O$ olması bunu gerektirir.
:::

::: solution exr:tdsc-divisors
2'nin bölenleri $\pm 1$, $\pm 2$; 6'nın bölenleri $\pm 1$, $\pm 2$, $\pm 3$, $\pm 6$'dır. $4 \cdot 8 = 32$ aday vardır. $d_2$'nin işaretini değiştirmek iki yarının yerini değiştirdiği için bunların yarısında $d_1d_2 > 0$ olur. Yani 16 aday testi geçer.
:::

::: solution exr:tdsc-real-conic
$(x, y) = (0, 1)$ noktası rasyoneldir, bu yüzden birinci denklem $\mathbb{Q}$ üzerinde ve $\mathbb{R}$ üzerinde çözülebilirdir. İkinci denklemde $2x^2 + y^2 = -1$ denkleminin sol tarafı pozitiftir, dolayısıyla gerçek çözüm yoktur.
:::

::: solution exr:tdsc-covering-x3-x
$d_1 = 1$ ve $d_2 = 2$ ile denklemler $u^2 - 2v^2 = t^2$ ve $u^2 - 2w^2 = -t^2$'dir. $v = 0$ ile birinci denklem $u = t$ verir, sonra $2w^2 = 2t^2$ olur. Yani $(u, v, w, t) = (1, 0, 1, 1)$ bir noktadır. Bu nokta $(e_1 + d_1u^2, d_1d_2uvw) = (1, 0) = T_2$ noktasına gider ve gerçekten $\delta(T_2) = (1, 2)$'dir.
:::

::: solution exr:tdsc-lean-mod8
`ZMod 8`, eşitliği karar verilebilir sonlu bir tiptir, bu yüzden `decide` sekiz değeri kontrol eder.

```lean
import Mathlib.Data.ZMod.Basic

/-- 3 is not a square modulo 8. -/
example : ∀ x : ZMod 8, x ^ 2 ≠ 3 := by decide

/-- The squares modulo 8 are 0, 1 and 4. -/
example : ∀ x : ZMod 8, x ^ 2 = 0 ∨ x ^ 2 = 1 ∨ x ^ 2 = 4 := by decide

/-- 2 is not a square modulo 8. -/
example : ∀ x : ZMod 8, x ^ 2 ≠ 2 := by decide
```

Birinci olgu, 3 tersinir elemanı için @prop:tdsc-local-test önermesinin $p = 2$ durumudur. Karelerin listesi, @prop:tdsc-n2-n3 ve @prop:tdsc-n6 içindeki her parite argümanının arkasındadır. Üçüncü olgu, @sec:tdsc-local kısmında $y^2 = x^3 - 4x$ eğrisinin $C_{1,2}$ örtüsüne ilişkin argümanı bitirir.
:::

::: solution exr:tdsc-x3-4x-isogeny
Burada $a = 0$ ve $b = -4$ olduğundan $\alpha$ için adaylar $\pm 1$, $\pm 2$'dir. Hepsine ulaşılır: $\alpha(T) = -4 \equiv -1$, $\alpha(2, 0) = 2$, $\alpha(-2, 0) = -2$. Eş eğri için $\bar{a} = 0$ ve $\bar{b} = 16$ olur, yani eğri $y^2 = x^3 + 16x$'tir ve $\bar{\alpha}(\bar{T}) = 16 \equiv 1$. $d < 0$ için $dM^4 + (16/d)e^4$ dördüncü dereceden ifadesi negatiftir. $d = 2$ için $N^2 = 2M^4 + 8e^4$ olur. Sonra $N = 2N_1$ ve $2N_1^2 = M^4 + 4e^4$, dolayısıyla $M = 2M_1$ çifttir. Bu, $N_1^2 = 8M_1^4 + 2e^4$ verir, yani $N_1 = 2N_2$ ve $2N_2^2 = 4M_1^4 + e^4$. Demek ki $e$ çifttir, bu da $\gcd(M, e) = 1$ ile çelişir. Yani $\bar{\alpha}$'nın görüntüsü $\{1\}$'dir ve $2^r = 4 \cdot 1/4 = 1$, dolayısıyla $r = 0$.
:::

::: solution exr:tdsc-x3-9x-isogeny
$\alpha$ için adaylar $\pm 1$, $\pm 3$'tür ve hepsine ulaşılır: $\alpha(T) = -9 \equiv -1$, $\alpha(3, 0) = 3$, $\alpha(-3, 0) = -3$. $y^2 = x^3 + 36x$ üzerinde $\bar{\alpha}(\bar{T}) = 36 \equiv 1$'dir ve negatif sınıflar gerçek testi geçemez. $d = 3$ için $N^2 = 3M^4 + 12e^4$ denklemi $N = 3N'$ ve $3N'^2 = M^4 + 4e^4$ verir. Dördüncü kuvvetler mod 3'te 0 ya da 1 olduğundan 3, $M$'yi ve $e$'yi böler. $d = 6$ için $N^2 = 6M^4 + 6e^4$ denklemi 3'ün $N$'yi bölmesini sağlar, sonra $M^4 + e^4$'ü böler, sonra yine $M$'yi ve $e$'yi böler. $d = 2$ için $N^2 = 2M^4 + 18e^4$ denklemi $N = 2N_1$ ve $2N_1^2 = M^4 + 9e^4$ verir. Dolayısıyla $M$ ve $e$ ikisi de tek sayıdır, $M^4 + 9e^4 \equiv 10 \pmod{16}$ ve $N_1^2 \equiv 5 \pmod 8$ olur, bu imkânsızdır. Yani $2^r = 4 \cdot 1/4$ ve $r = 0$, tıpkı @prop:tdsc-n2-n3 önermesindeki gibi.
:::

::: solution exr:tdsc-grid-36
(a) Bir hücre, $d_1d_2 < 0$ olduğunda gerçek testi geçemez. Bu, 64 hücrenin 32'sinde olur. (b) $x = 18$ için $18^3 - 648 = 72^2$ ve $\delta = (18, 12) = (2, 3)$. $x = 12$ için $1728 - 432 = 36^2$ ve $\delta = (12, 6) = (3, 6)$. $x = -2$ için $-8 + 72 = 8^2$ ve $\delta = (-2, -8) = (-2, -2)$. (c) Kareler modülünde $(2, 1) = (2, 3)(1, 3)$. $(2, 1)$ ikilisine ulaşılsaydı, görüntü bir grup olduğundan $(1, 3) = (2, 1)(2, 3)$ ikilisine de ulaşılırdı. @prop:tdsc-n6 önermesinin ispatı, $C_{1,3}$'ün 2-adik noktası olmadığını gösterir.
:::

::: solution exr:tdsc-x3-5x
$d < 0$ için $dM^4 + (5/d)e^4$ ifadesinin her iki terimi de negatiftir, dolayısıyla $\alpha$'nın görüntüsü $\{1, 5\}$'tir ve $5 = \alpha(T)$. $y^2 = x^3 - 20x$ üzerinde $\bar{\alpha}(\bar{T}) = -20 \equiv -5$'tir ve $(-4, 4)$ bir noktadır, çünkü $-64 + 80 = 16$, ve $\bar{\alpha} = -4 \equiv -1$. Yani $\bar{\alpha}$'nın görüntüsü $\{1, -1, 5, -5\}$ kümesini içerir ve öbür yan küme 2'yi içerir. $d = 2$ için dördüncü dereceden denklem $N^2 = 2M^4 - 10e^4$'tür. 5, $M$'yi bölmüyorsa $N^2 \equiv 2M^4 \equiv 2 \pmod 5$ olur, ama mod 5'te kareler 0, 1 ve 4'tür. 5, $M$'yi bölüyorsa $N$'yi de böler, sonra 25, $10e^4$'ü böler ve 5, $e$'yi böler. Yani $2^r = 2 \cdot 4/4 = 2$ ve $r = 1$. $(1/4, 9/8)$ noktası tam sayı koordinatlı değildir, dolayısıyla @thm:tors-nagell-lutz gereğince mertebesi sonsuzdur.
:::

::: solution exr:tdsc-n7
$25^3 - 49 \cdot 25 = 15625 - 1225 = 14400 = 120^2$. Sonra $\delta(25, 120) = (25, 18) = (1, 2)$. Burada $4a^3 + 27b^2 = 4 \cdot (-49)^3 = -470596$ ve $120^2 = 14400$ bunu bölmez, çünkü $470596/14400$ bir tam sayı değildir. Dolayısıyla $(25, 120)$ bir burulma noktası değildir ve $E_7$'nin rankı en az 1'dir. $y \neq 0$ olan bir nokta Bölüm 11'e göre bir üçgen verir, yani 7 kongrüent sayıdır. Kenarları $35/12$, $24/5$ ve $337/60$ olan üçgenin alanı 7'dir.
:::

::: solution exr:tdsc-congruent-table
`examples/T4/descent` içindeki `TestCongruentTable` testi, @alg:tdsc-rank algoritmasını $n \leq 50$ olan 31 karesiz $n$ için çalıştırır. Selmer rankı $n = 5$, 6, 7, 13, 14, 15, 21, 22, 23, 29, 30, 31, 37, 38, 39, 46, 47 için 1, $n = 17$, 34, 41 için 2'dir. Öbür 11 değer için 0'dır. $B = 100$ ile program, $n = 17$, 23, 37 ve 47 dışında $f = s$ bulur. Bu dördünde $f = 0$'dır.

Sınırı yükseltmek 23, 37 ve 47'yi kapatır. $n = 23$ için $(1, 2)$ ikilisi $u = 205/17$ ister, yani $B = 205$ yeter ve noktanın koordinatı $x = 42025/289$ olur. $n = 37$ için $(-1, -1)$ ikilisine $u = 42/145$ ile, $n = 47$ için $(1, 2)$ ikilisine $u = 4105/511$ ile ulaşılır. Hiçbir sınır $n = 17$'yi kapatmaz. Orada, @sec:tdsc-selmer kısmındaki gibi Ш$[2]$ grubunun mertebesi 4'tür ve rank 0'dır.
:::

::: solution exr:tdsc-torsion-index
Mordell teoremine (@thm:mord-mordell) ve @thm:fab-structure gereğince $T$ sonlu olmak üzere $E(\mathbb{Q}) \cong T \times \mathbb{Z}^r$. Bu durumda $E(\mathbb{Q})/2E(\mathbb{Q}) \cong T/2T \times (\mathbb{Z}/2\mathbb{Z})^r$. $T$ üzerinde 2 ile çarpmanın çekirdeği $T[2]$, görüntüsü $2T$'dir, dolayısıyla $|T/2T| = |T|/|2T| = |T[2]|$. $2P = O$ olan her nokta bir burulma noktasıdır, yani $|T[2]| = t$. Mertebesi 2 olan tek bir rasyonel noktası bulunan bir eğri için $t = 2$'dir, dolayısıyla $|E(\mathbb{Q})/2E(\mathbb{Q})| = 2^{r+1}$.
:::

::: solution exr:tdsc-doubling
$x$'i, $e_1 = 0$ olacak biçimde kaydırın. O zaman $a = -(e_2 + e_3)$ ve $b = e_2e_3 = (e_1 - e_2)(e_1 - e_3)$ olmak üzere $f(x) = x^3 + ax^2 + bx$. $P$'deki teğetin eğimi $\lambda = f'(x)/(2y)$'dir ve $x(2P) = \lambda^2 - a - 2x$. Buna göre
$$ 4y^2\,x(2P) = (3x^2 + 2ax + b)^2 - 4(x^3 + ax^2 + bx)(2x + a) = x^4 - 2bx^2 + b^2 = (x^2 - b)^2 . $$
Geri kaydırmak formülü verir. Yani $x(2P) - e_1$ bir karedir. $2P = T_1$ olduğunda 0'dır; orada $\varphi_1(T_1) = b$ özel değeri, $x^2 = b$ olduğu için bir karedir. $P = (-3, 9)$ için $(x - e_1)^2 - (e_1 - e_2)(e_1 - e_3) = 9 + 36 = 45$ ve $45^2/(4 \cdot 81) = 25/4 = x(2P)$.
:::

::: solution exr:tdsc-rational-roots
$y^2 = \prod (x - e_i)$ ise $(c^3y)^2 = \prod (c^2x - c^2e_i)$, dolayısıyla $(c^2x, c^3y)$ noktası $E' : Y^2 = \prod (X - c^2e_i)$ üzerindedir. $c^2e_i = c(ce_i)$ kökleri tam sayıdır. Dönüşümün tersi $(X, Y) \mapsto (X/c^2, Y/c^3)$'tür ve bu, izin verilebilir bir değişken dönüşümüdür, yani bir grup izomorfizmasıdır. Şimdi $c^2x - c^2e_i = c^2(x - e_i)$ ve özel değerler $c^4$ ile çarpılır. İkisi de kareler modülünde aynı sınıflardır, dolayısıyla görüntünün $\delta'$ değeri noktanın $\delta$ değeridir. Yani $\delta(E(\mathbb{Q})) = \delta'(E'(\mathbb{Q}))$ sonludur ve $E(\mathbb{Q}) \cong E'(\mathbb{Q})$ grubunun rankı @thm:tdsc-rank-formula ile verilir.
:::

::: solution exr:tdsc-odd-classes
(a) $\xi = p^k\epsilon$ yazın. @prop:tdsc-local-test gereğince $\xi$'nin sınıfı yalnızca $k$'nin 2 modülündeki değerine ve $\epsilon$'un mod $p$ kare olup olmadığına bağlıdır. Kare değilse $\epsilon/c$ karedir, yani $\epsilon$, $c$'nin sınıfındadır. Böylece sınıflar 1, $c$, $p$ ve $cp$ sınıflarıdır ve birbirinden farklıdır. (b) $c = 2$ alın. 10, 15 ve $1/5$ sayılarının değerlemesi tek sayıdır, dolayısıyla kare değildirler. $-1 \equiv 4 = 2^2$ ve $6 \equiv 1 \pmod 5$, yani $-1$ ve 6 karedir. (c) $-1$ bir tersinir elemandır, dolayısıyla $\mathbb{Q}_p$ içinde ancak ve ancak mod $p$ kare ise karedir. @thm:qres-euler-criterion gereğince bu, ancak ve ancak $(-1)^{(p-1)/2} = 1$ ise, yani $p \equiv 1 \pmod 4$ ise olur.
:::

::: solution exr:tdsc-alpha-first
Burada $e_1 = 0$, dolayısıyla $P \neq O, T_1$ için $\varphi_1(P) = x - e_1 = x = \alpha(P)$. Ayrıca $\alpha(O) = 1 = \varphi_1(O)$ ve $\alpha(T_1) = b = -n^2 = (e_1 - e_2)(e_1 - e_3) = \varphi_1(T_1)$. Yani $\alpha$, $\delta$'nın birinci bileşenidir ve görüntüsü $\delta(E(\mathbb{Q}))$ ikililerinin birinci bileşenleri kümesidir. $n = 6$ için @prop:tdsc-n6 içindeki sekiz ikilinin birinci bileşenleri 1, $-1$, 6, $-6$, $-3$, 3, $-2$, 2'dir. Bunlar, @sec:tdsc-isogeny kısmında $\alpha$ için bulunan sekiz sınıftır.
:::

::: solution exr:tdsc-selmer-cubic-local
$\mathbb{R}$ üzerinde $(0, -(5/4)^{1/3}, 1)$ bir noktadır. $\mathbb{Q}_2$ üzerinde $x = y = 1$ alın ve $g(z) = 5z^3 + 7$ olsun. O zaman $g(1) = 12$ çifttir ve $g'(1) = 15$ tek sayıdır, dolayısıyla @thm:zn-hensel, $z = 1$'i $\mathbb{Z}_2$ içindeki bir köke yükseltir. $\mathbb{Q}_5$ üzerinde $y = 1$, $z = 0$ alın ve $g(x) = 3x^3 + 4$ olsun. O zaman $g(3) = 85 \equiv 0 \pmod 5$ ve $g'(3) = 81$, 5 ile aralarında asaldır, yani $x = 3$ yükselir.

$\mathbb{Q}_3$ üzerinde $g(y) = 4y^3 + 5$'in türevi $12y^2$'dir ve her zaman 3'e bölünür, dolayısıyla Hensel yükseltmesi hemen uygulanmaz. Ama $g(7) = 1377 = 3^4 \cdot 17$. $y = 7 + 3s$ alın. O zaman $g(7 + 3s) = 9h(s)$ ve
$$ h(s) = 12s^3 + 84s^2 + 196s + 153 . $$
Burada $h(0) = 153 = 9 \cdot 17$ ve $h'(0) = 196$, 3 ile aralarında asaldır, dolayısıyla $s = 0$, $\mathbb{Z}_3$ içindeki bir köke yükselir ve $(0, 7 + 3s, 1)$ bir noktadır.
:::

::: solution exr:tdsc-quartic-model
(a) $t = 1$ ve $v = 3 + m(u - 1)$ alın. Bunu $v^2 - 3u^2 = 6$ içine koyup $u - 1$'e bölmek $u - 1 = 6(1 - m)/(m^2 - 3)$ verir. $m = M/N$ ile şunlar bulunur:
$$ u = M^2 - 6MN + 3N^2 , \quad v = -3M^2 + 6MN - 9N^2 , \quad t = M^2 - 3N^2 , $$
ve $v^2 - 3u^2 = 6t^2$ eşitliğinin özdeş olarak sağlandığı kontrol edilir. (b) Sonra $w^2 = 2t^2 - u^2$ olur; bu açıldığında şu elde edilir:
$$ w^2 = M^4 + 12M^3N - 54M^2N^2 + 36MN^3 + 9N^4 . $$
(c) $(M, N) = (1, 0)$ için $w = \pm 1$ ve $(u, v, t) = (1, -3, 1)$. $(x, y) = (-3u^2/t^2, \, 3uvw/t^3)$ dönüşümü $(-3, \mp 9)$ verir, yani $\mp P$ noktalarını. $(M, N) = (1, 5)$ için dördüncü dereceden ifade $8836 = 94^2$ olur ve $(u, v, t) = (46, -198, -74)$. Bu, $x = -3(23/37)^2 = -1587/1369$ verir, yani $3P$'nin $x$-koordinatını. $3P = P + 2P$ olduğundan her iki görüntünün de $\delta$ değeri $(-3, -1)$'dir.
:::
