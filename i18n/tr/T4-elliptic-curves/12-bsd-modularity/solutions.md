---
title: "Çözümler"
source: content/T4-elliptic-curves/12-bsd-modularity/solutions.md
source_hash: "0c1c0f33"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:bsdm-heuristic
1. $N_{13} = 13 + 1 - (-2) = 16$ olur, bu yüzden çarpan $16/13 \approx 1.231$'dir. 2. Hasse sınırı $|N_2 - 3| \le 2\sqrt{2} \approx 2.83$ verir ve $O$ nedeniyle $N_2 \ge 1$ olur. Demek ki $N_2 \in \{1, 2, 3, 4, 5\}$ olur ve çarpan $1/2$, $1$, $3/2$, $2$ ya da $5/2$'dir. 3. $10^3$'ten $10^6$'ya geçerken $\log X$ sayısı iki katına çıkar, bu yüzden $(\log X)^2$ 4 katına çıkar. Öngörü yaklaşık $5 \cdot 4 = 20$'dir.
:::

::: answer chk:bsdm-l-function
1. 5 iyi asalında $a_{25} = a_5a_5 - 5a_1 = 4 - 5 = -1$ olur. 3'te $a_{27} = a_3a_9 - 3a_3 = (-3)(6) - 3(-3) = -18 + 9 = -9$ olur. 2. 11a3 eğrisi için $\Delta = -11$ ve $c_4 = 16$ olur. $11 \nmid 16$ olduğundan 11'deki indirgeme çarpımsaldır, bu yüzden $N = 11$ olur ve eğri yarı kararlıdır. $y^2 = x^3 - x$ eğrisinin 2'de toplamsal indirgemesi vardır, bu yüzden yarı kararlı değildir. 3. İlk terim, $a_1 = 1$ olmak üzere $a_1e^{-2\pi t/\sqrt{N}}$'dir. Geri kalanı $e^{-2\pi t/\sqrt{N}}\sum_{n \ge 2} a_n e^{-2\pi(n - 1)t/\sqrt{N}}$'dir ve $|a_n| \le n^2$ olduğundan bu toplam $t \to \infty$ iken 0'a yakınsar.
:::

::: answer chk:bsdm-conjecture
1. Burada $r_{\mathrm{an}} = 0$ olur, bu yüzden zayıf biçim rank 0 öngörür: $E(\mathbb{Q})$ sonludur. 2. $6.3460465214/25 = 0.2538418609$; bu, on basamağa kadar tablodaki $L(E, 1)$ değeridir. 3. Her terim $e^{-2\pi n/\sqrt{N}}$ çarpanını taşır ve ardışık çarpanların $e^{-2\pi/\sqrt{N}}$ oranı, $N$ küçükken küçüktür. $N = 11$ için $0.15$'tir.
:::

::: answer chk:bsdm-modular
1. Evet: determinantı $12 - 11 = 1$'dir ve $11 \mid 11$ olur. $\begin{pmatrix} 2 & 1 \\ 3 & 2 \end{pmatrix}$ için, $3^{-1} = 4$ olduğundan, alt satır $\mathbb{P}^1(\mathbb{F}_{11})$ içinde $(3 : 2) = (1 : 2 \cdot 3^{-1}) = (1 : 8) = (1 : -3)$ verir. Demek ki temsilci $ST^{-3}$'tür. 2. $37 + 1 = 38$. 3. $b_2^2 - 2 = 4 - 2 = 2 = b_4$ ve $b_2b_3 = (-2)(-1) = 2 = b_6$ olur.
:::

::: answer chk:bsdm-fermat
1. $\Delta = 16(3 \cdot 5 \cdot 8)^2 = 16 \cdot 14400 = 230400$ ve $c_4 = 16(9 + 15 + 25) = 784$ olur. 2. Üç sayı ikişer ikişer aralarında asaldır, bu yüzden en çok biri çifttir. Üçü de tek sayı olsaydı $a^p + b^p$ çift sayı, $c^p$ tek sayı olurdu. 3. Çelişki ortadan kalkardı. Ribet teoreminin verdiği formu elemek için onun hakkında daha çok bilgi, örneğin katsayıları, gerekirdi.
:::

::: answer chk:bsdm-known
1. @thm:bsdm-gross-zagier-kolyvagin. Kök numarası $-1$'dir ve @prop:bsdm-37-check içindeki hata sınırıyla $L'(E, 1) = 0.306 \ne 0$ olur, bu yüzden $r_{\mathrm{an}} = 1$ olur. 2. Analitik rankı çifttir ve sıfırdan farklıdır, bu yüzden en az 2'dir. Teorem onun hakkında hiçbir şey söylemez. 3. Güçlü biçim Ш$(E)$'nin sonlu olduğunu varsayar ve bunun, $r_{\mathrm{an}} \ge 2$ olan hiçbir eğri için hakem değerlendirmesinden geçmiş bir ispatı yoktur. Demek ki $m$'nin varlığı burada ispatlanmış değildir ve formül onu yalnızca öngörür.
:::

## Alıştırmalar

::: solution exr:bsdm-traces-37
2 modülünde $x^3 - x$, $x = 0$ ve $x = 1$'de 0'dır ve $y^2 + y = 0$ denkleminin iki kökü $0$ ve $1$'dir. $O$ ile birlikte 5 nokta vardır ve $a_2 = 3 - 5 = -2$ olur. 3 modülünde, Fermat'nın küçük teoremi gereğince her $x$ için $x^3 - x = 0$ olur ve $y^2 + y = 0$ denkleminin kökleri $0$ ve $2$'dir. Bu, 6 nokta ve $O$'yu verir, bu yüzden $a_3 = 4 - 7 = -3$ olur. 5 modülünde $x^3 - x$, $x = 0, \dots, 4$ noktalarında $0, 0, 1, 4, 0$ değerlerini alır. $y^2 + y = 0$ denkleminin kökleri $0$ ve $4$'tür. $y^2 + y = 1$ denkleminin diskriminantı $5 \equiv 0$'dır ve tek kökü $y = 2$'dir. $y^2 + y = 4$ denkleminin diskriminantı $17 \equiv 2$'dir; bu bir kare değildir, bu yüzden kök yoktur. Bu, $3 \cdot 2 + 1 = 7$ nokta ve $O$'yu verir, bu yüzden $a_5 = 6 - 8 = -2$ olur. Bunlar Bölüm 6'daki değerlerdir. $N_p/p$ çarpanları $5/2$, $7/3$ ve $8/5$'tir.
:::

::: solution exr:bsdm-conductor-32
(a) $y^2 = x^3 + ax + b$ için $\Delta = -16(4a^3 + 27b^2)$ ve $c_4 = -48a$ olur. $a = -1$, $b = 0$ ile bu, $\Delta = 64 = 2^6$ ve $c_4 = 48$ verir. $\Delta$'nın tek asal çarpanı 2'dir. (b) $u = 2$ olan bir değişken dönüşümü, diskriminantı $2^{-12}\Delta = 1/64$ olan tam sayı katsayılı bir denklem verirdi; bu bir tam sayı değildir. Demek ki denklem 2'de minimaldir. (c) Kısım 12.2, $x = X + 1$ ile 2 modülünde eğrinin, sivri noktası olan $(y + X)^2 = X^3$ eğrisi olduğunu buldu. Demek ki indirgeme toplamsaldır ve $E$ yarı kararlı değildir. (d) $p = 2$'deki toplamsal indirgeme; burada $f_2$, Tate algoritmasından gelir ve $f_2 = 5$'tir.
:::

::: solution exr:bsdm-frey-odd
$\Delta = 16(3 \cdot 5 \cdot 8)^2 = 230400 = 2^{10} \cdot 3^2 \cdot 5^2$ ve $c_4 = 16(3^2 + 3 \cdot 5 + 5^2) = 16 \cdot 49 = 784$ olur. Kötü asallardan tek sayı olanlar 3 ve 5'tir. İkisi de $784 = 2^4 \cdot 7^2$ sayısını bölmez. Demek ki denklem 3'te ve 5'te minimaldir ve oradaki indirgeme çarpımsaldır. Bu, (b) maddesiyle uyuşur: $3 \mid A$, $A^2 + AB + B^2 \equiv B^2 = 25 \equiv 1 \pmod 3$ verir ve $5 \mid B$, $\equiv A^2 = 9 \equiv 4 \pmod 5$ verir.
:::

::: solution exr:bsdm-lean-flt-four
`fermatLastTheoremFour` teriminin tipi `FermatLastTheoremFor 4`'tür; bu, açıldığında sıfırdan farklı doğal sayılar için olan ifadedir. $a$, $b$, $c$ ve üç varsayıma uygulandığında ilk iddiayı verir. `fermatLastTheoremFor_iff_int` lemması, $\mathbb{N}$ üzerindeki ifadeyi $\mathbb{Z}$ üzerindekine çevirir. Bu, @thm:bsdm-flt ispatındaki 4 üssünü, dolayısıyla 4 ile bölünen her üssü kapsar.

```lean
import Mathlib.NumberTheory.FLT.Four

example (a b c : ℕ) (ha : a ≠ 0) (hb : b ≠ 0) (hc : c ≠ 0) :
    a ^ 4 + b ^ 4 ≠ c ^ 4 :=
  fermatLastTheoremFour a b c ha hb hc

example (a b c : ℤ) (ha : a ≠ 0) (hb : b ≠ 0) (hc : c ≠ 0) :
    a ^ 4 + b ^ 4 ≠ c ^ 4 :=
  fermatLastTheoremFor_iff_int.mp fermatLastTheoremFour a b c ha hb hc
```
:::

::: solution exr:bsdm-gamma0-cosets
(a) Kısım 12.4'teki akıl yürütme gereğince, $p = 2$ ile, yan kümeler $\mathbb{P}^1(\mathbb{F}_2)$'nin $(0 : 1)$, $(1 : 0)$, $(1 : 1)$ olmak üzere üç noktasına karşılık gelir. $I$, $S = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ ve $ST = \begin{pmatrix} 0 & -1 \\ 1 & 1 \end{pmatrix}$ matrislerinin alt satırları $(0, 1)$, $(1, 0)$ ve $(1, 1)$'dir. (b) $4 \cdot 3 = 12 \equiv 1 \pmod{11}$ olduğundan $(4, 1)$ alt satırı $(4 : 1) = (1 : 4^{-1}) = (1 : 3)$ verir. Demek ki temsilci $ST^3$'tür. Kontrol için: $\begin{pmatrix} 1 & 0 \\ 4 & 1 \end{pmatrix}(ST^3)^{-1} = \begin{pmatrix} 1 & 0 \\ 4 & 1 \end{pmatrix}\begin{pmatrix} 3 & 1 \\ -1 & 0 \end{pmatrix} = \begin{pmatrix} 3 & 1 \\ 11 & 4 \end{pmatrix}$ olur ve bu, $\Gamma_0(11)$ içindedir.
:::

::: solution exr:bsdm-parity
$s = 1$ noktasında fonksiyonel denklem $\Lambda(E, 1) = -\Lambda(E, 1)$ olur, bu yüzden $\Lambda(E, 1) = 0$ olur. $\Lambda(E, 1) = (\sqrt{N}/2\pi)\Gamma(1)L(E, 1)$ ve $\Gamma(1) = 1$ olduğundan $L(E, 1) = 0$ olur. Demek ki $r_{\mathrm{an}} \ge 1$ olur ve zayıf biçim, rankın en az 1 olduğunu öngörür. O zaman $E(\mathbb{Q})$ sonsuzdur.
:::

::: solution exr:bsdm-local-37
(a) @eq:bsdm-bad-ap gereğince 37, $a_{37} = -1$ olan kötü bir asaldır, bu yüzden çarpan $1/(1 - a_{37}37^{-s}) = 1/(1 + 37^{-s})$ ve $a_{37^k} = a_{37}^k = (-1)^k$ olur. (b) Çarpımsallık gereğince $a_{74} = a_2a_{37} = (-2)(-1) = 2$ ve $a_{111} = a_3a_{37} = (-3)(-1) = 3$ olur. (c) Parçalanmayan durumda tekil olmayan noktalar, $O$ dahil, $p + 1 = 38$ elemanlı bir grup oluşturur. Düğümü eklemek 39 nokta verir ve gerçekten $37 + 1 - a_{37} = 39$ olur.
:::

::: solution exr:bsdm-level-eleven-ten
(a) $q^{10}$ modülünde çalışın ve $\prod_{n \le 9}(1 - q^n)$ çarpımını adım adım açın:

- $(1 - q)(1 - q^2) = 1 - q - q^2 + q^3$.
- $1 - q^3$ ile çarpın: $1 - q - q^2 + q^4 + q^5 - q^6$.
- $1 - q^4$ ile çarpın: $1 - q - q^2 + 2q^5 - q^8 - q^9$.
- $1 - q^5$ ile çarpın: $1 - q - q^2 + q^5 + q^6 + q^7 - q^8 - q^9$.
- $1 - q^6$ ile çarpın: $1 - q - q^2 + q^5 + 2q^7 - q^9$.
- $1 - q^7$ ile çarpın: $1 - q - q^2 + q^5 + q^7 + q^8$.
- $1 - q^8$ ile çarpın: $1 - q - q^2 + q^5 + q^7 + q^9$.
- $1 - q^9$ ile çarpın: $P = 1 - q - q^2 + q^5 + q^7$.

Şimdi $P$'nin karesini alın. $P^2$ içinde $q^0, \dots, q^9$'un katsayıları $1$, $-2$, $1 - 2 = -1$, $2$, $1$, $2$, $-2$, $2 - 2 = 0$, $-2$, $-2$'dir. $q$ ile çarpmak bunları, iddia edildiği gibi, $b_1, \dots, b_{10}$'a kaydırır.

(b) $a_4 = a_2^2 - 2 = 2$, $a_6 = a_2a_3 = 2$, $a_8 = a_2a_4 - 2a_2 = -4 + 4 = 0$, $a_9 = a_3^2 - 3 = -2$, $a_{10} = a_2a_5 = -2$ olur. $a_1 = 1$ ile liste $1, -2, -1, 2, 1, 2, -2, 0, -2, -2$ olur ve (a)'dakiyle aynıdır.
:::

::: solution exr:bsdm-frey-disc
Burada $a_1 = a_3 = a_6 = 0$, $a_2 = B - A$ ve $a_4 = -AB$'dir. Bu yüzden $b_2 = 4a_2 = 4(B - A)$, $b_4 = 2a_4 = -2AB$, $b_6 = 4a_6 = 0$ ve $b_8 = 4a_2a_6 - a_4^2 = -A^2B^2$ olur. O zaman
$$ \Delta = 16(B - A)^2A^2B^2 + 64A^3B^3 = 16A^2B^2\bigl((B - A)^2 + 4AB\bigr) = 16A^2B^2(A + B)^2 . $$
$A + B = C$ ve $ABC = (abc)^p$ ile bu, $16(abc)^{2p}$'dir.
:::

::: solution exr:bsdm-root-number-six
(a) $(-3)^3 - 36(-3) = -27 + 108 = 81 = 9^2$ olur. Teğetin eğimi $\lambda = (3 \cdot 9 - 36)/(2 \cdot 9) = -1/2$'dir, bu yüzden $x(2P) = \lambda^2 - 2(-3) = 1/4 + 6 = 25/4$ olur. Nagell-Lutz teoremi (@thm:tors-nagell-lutz) gereğince sonlu mertebeli bir noktanın koordinatları tam sayıdır. Demek ki $2P$ sonsuz mertebelidir, $P$ de öyledir. (b) Zayıf biçim $r_{\mathrm{an}} = 1$ verir ve @eq:bsdm-parity $w = (-1)^1 = -1$ verir. (c) Evet. Programın bulduğu $w = -1$ bununla uyuşur ve $L'(E_6, 1) \ne 0$, $r_{\mathrm{an}} = 1$ olduğunu, yani analitik rankın ranka eşit olduğunu gösterir. $6 \equiv 6 \pmod 8$ olduğundan @thm:cnum-parity de kök numarası olarak $-1$ verir.
:::

::: solution exr:bsdm-compute
`Partial` fonksiyonunu her eğri için bir kez, 61 sınırla çağırın, logaritmaları alın ve $u_i = \log\log X_i$ ile $v_i = \log P_E(X_i)$ olmak üzere $\sum(u_i - \bar{u})(v_i - \bar{v})/\sum(u_i - \bar{u})^2$ eğim formülünü kullanın. $10^3 \le X \le 10^6$ üzerinde eğimler $-0.027$, $1.042$, $1.970$ ve $3.089$'dur. 10'dan $10^3$'e kadar olan 9 sınırda, @fig:bsdm-opening içindeki değerlerle, $0.093$, $1.129$, $2.440$ ve $3.839$'dur. Daha geniş aralık ranklara daha yakın eğimler verir. Küçük $X$ için ilk birkaç çarpan baskındır ve $C_E$ sabiti eğimi bulanıklaştırır.
:::

::: solution exr:bsdm-l-eleven
$x = 0.1504008$ alın. $n = 1, \dots, 7$ için $2(a_n/n)x^n$ terimleri $0.3008016$, $-0.0452408$, $-0.0022681$, $0.0005117$, $0.0000308$, $0.0000077$ ve $-0.0000010$'dur. Kısmi toplamlar $0.3008016$, $0.2555608$, $0.2532927$, $0.2538044$, $0.2538352$, $0.2538429$ ve $0.2538419$'dur. Sonuncusu $\Omega_E/25 = 0.2538419$ ile altı ondalık basamağa kadar uyuşur, altıncısı uyuşmaz, bu yüzden yedi terim gerekir. $a_8 = 0$ olduğundan $n = 8$ terimi 0'dır.
:::

::: solution exr:bsdm-convergence-product
(a) $|x_p| \ge 1/2$ olan yalnızca sonlu sayıda $p$ vardır. $|x| < 1/2$ için $\log(1 + x)$ serisi $|\log(1 + x)| \le |x| + |x|^2 + \dots \le 2|x|$ verir. Bu yüzden $|x_p| < 1/2$ olan $p$'ler üzerinden $\sum_p \log(1 + x_p)$ mutlak olarak bir $\ell$ sayısına yakınsar. Bu $p$'ler üzerinden kısmi çarpımlar, kısmi toplamların $\exp$ altındaki değerleridir, bu yüzden $e^\ell \ne 0$'a yakınsarlar. Geriye kalan sonlu sayıda çarpan, $x_p \ne -1$ olduğundan sıfırdan farklıdır.

(b) Yerel çarpan $\sum_{k \ge 0} a_{p^k}p^{-ks}$'dir, bu yüzden $x_p(s) = \sum_{k \ge 1} a_{p^k}p^{-ks}$ olur. $u = p^{1/2 - \sigma}$ alın; o zaman $u < p^{-1} \le 1/2$ olur. İyi bir asalda @prop:bsdm-local-factor içindeki sınır şunu verir:
$$ |x_p(s)| \le \sum_{k \ge 1}(k + 1)u^k = \frac{1}{(1 - u)^2} - 1 = \frac{u(2 - u)}{(1 - u)^2} \le \frac{2u}{1/4} = 8u . $$
Kötü bir asalda $|x_p(s)| \le \sum_{k \ge 1}p^{-k\sigma} \le 2p^{-\sigma} \le 8u$ olur. Her çarpan sıfırdan farklıdır, bu yüzden $x_p \ne -1$ olur. $1/2 - \sigma < -1$ olduğundan $\sum_p 8p^{1/2 - \sigma} < \infty$ olur. (a) gereğince çarpım yakınsar. @prop:bsdm-convergence gereğince limiti $L(E, s)$'dir.

(c) (a) gereğince limit 0 değildir.
:::

::: solution exr:bsdm-frey-two
(a) $x = 4X$ ve $y = 8Y + 4X$ ile sol taraf $64Y^2 + 64XY + 16X^2$, sağ taraf $64X^3 + 16(B - A)X^2 - 4ABX$ olur. 64'e bölmek ve $X^2/4$'ü sağa geçirmek verilen denklemi verir. $A \equiv 3$ ve $B \equiv 0 \pmod 4$ olduğundan $B - A - 1 \equiv 0 \pmod 4$ olur. $32 \mid B$ olduğundan $16 \mid AB$ olur. Demek ki katsayılar tam sayıdır.

(b) Dönüşümde $u = 2$'dir, bu yüzden @prop:glaw-delta-scale ve $c_4$ için aynı kural gereğince $\Delta' = 2^{-12}\Delta = 2^{-12} \cdot 16(abc)^{2p} = (abc)^{2p}/2^8$ ve $c_4' = 2^{-4}c_4 = A^2 + AB + B^2$ olur. Burada $v_2(\Delta') = 2p\,v_2(b) - 8 \ge 10 - 8 = 2$ olur, bu yüzden $\Delta'$, 4 ile bölünen bir tam sayıdır.

(c) $A$ tek sayı ve $B$ çift sayı olduğundan $c_4' = A^2 + AB + B^2$ tek sayıdır. Yeni denklemin katsayıları tam sayıdır, $2 \mid \Delta'$ ve $2 \nmid c_4'$ olur. Demek ki, önermenin (b) maddesindeki gibi, 2'de minimaldir ve 2'deki indirgeme çarpımsaldır. (b) maddesiyle birlikte, her kötü asal $abc$'yi böler ve üssü 1'dir; $2 \mid b$ olduğundan $abc$'yi bölen her asal da kötüdür. Demek ki $N = \prod_{q \mid abc} q$ olur.
:::

::: solution exr:bsdm-local-factor-roots
(a) Katsayıları karşılaştırınca $\alpha + \beta = a_p$ ve $\alpha\beta = p$ olur. Bunlar $z^2 - a_pz + p$ polinomunun kökleridir; $4p$ bir kare olmadığından, polinomun $a_p^2 - 4p$ diskriminantı Hasse sınırı gereğince negatiftir. Demek ki karmaşık eşleniktirler ve $|\alpha|^2 = \alpha\bar{\alpha} = \alpha\beta = p$ olur.

(b) $\frac{1}{(1 - \alpha T)(1 - \beta T)} = \sum_i \alpha^iT^i \cdot \sum_j \beta^jT^j$ olur. $T^k$'nin katsayısı $\sum_{i + j = k}\alpha^i\beta^j$'dir ve @eq:bsdm-local-factor gereğince $a_{p^k}$'dir. Toplamın, her birinin mutlak değeri $p^{k/2}$ olan $k + 1$ terimi vardır.

(c) $\alpha \ne \beta$ olduğundan geometrik toplam $\sum_{i = 0}^{k}\alpha^i\beta^{k - i} = (\alpha^{k + 1} - \beta^{k + 1})/(\alpha - \beta)$ verir. $\cos\theta = a_p/(2\sqrt{p})$ olmak üzere $\alpha = \sqrt{p}e^{i\theta}$ ve $\beta = \sqrt{p}e^{-i\theta}$ yazın. O zaman $a_{p^k} = p^{k/2}\sin((k + 1)\theta)/\sin\theta$ olur; bu, @prop:bsdm-local-factor ispatındaki formüldür.
:::

::: solution exr:bsdm-deduce-flt
(a) $g = \gcd(x, y, z)$ olsun. O zaman $(x/g, y/g, z/g)$ yine bir çözümdür. Bir $q$ asalı onun terimlerinden ikisini bölerse $q^p$, üçüncünün $p$'inci kuvvetini böler, bu yüzden $q$ üçünü de böler; bu imkânsızdır. Demek ki terimler ikişer ikişer aralarında asaldır ve en çok biri çifttir. Hepsi tek sayı olsaydı $x^p + y^p$ çift sayı, $z^p$ tek sayı olurdu. Demek ki tam olarak biri çifttir.

(b) $p$ tek sayı olduğundan $(-z)^p = -z^p$ ve $x^p + y^p + (-z)^p = 0$ olur. $x$, $y$, $-z$'yi, $u_2$ çift olacak biçimde $u_1, u_2, u_3$ olarak sıralayın. O zaman $u_1^p + u_2^p = (-u_3)^p$ olur, bu yüzden $(a, b, c) = (u_1, u_2, -u_3)$, $b$'si çift olan bir çözümdür. $a \equiv 1 \pmod 4$ ise $(a, b, c)$ yerine $(-a, -b, -c)$ koyun; $p$ tek sayı olduğundan bu da bir çözümdür. Şimdi $a \equiv 3 \pmod 4$ olur. O zaman $a^2 \equiv 1 \pmod 8$ olduğundan $A = a^p \equiv a \equiv 3 \pmod 4$ ve $2^5 \mid b^5 \mid B$ olur.

(c) @prop:bsdm-frey-discriminant ispatı yalnızca $A + B = C$'yi, sayıların aralarında asal olmasını, $A \equiv 3 \pmod 4$'ü ve $32 \mid B$'yi kullanır. Diskriminant bir karenin 16 katıdır ve bölünebilme işaretleri görmez.

(d) Çözüm, sonra (a) ve (b) gereğince normalleştirilmiş çözüm. Sonra, @prop:bsdm-frey-discriminant gereğince yarı kararlı olan ve kondüktörü $\prod_{q \mid abc} q$ olan Frey eğrisi. Bu eğri @thm:bsdm-modularity gereğince, [@wiles1995] ve [@taylorwiles1995] kaynaklarındaki yarı kararlı durumda, modülerdir. O zaman, [@ribet1990] kaynağındaki @thm:bsdm-ribet gereğince, düzeyi 2 olan sıfırdan farklı bir form vardır. Ama [@diamond2005] kaynağından alınan @eq:bsdm-small-levels gereğince $S_2(\Gamma_0(2)) = 0$ olur. $n = 4$ ve $p = 3$ durumları @prop:dio-flt4 önermesinden ve [@euler1770] kaynağından gelir.
:::

::: solution exr:bsdm-birch1965
(a) $p \equiv 3 \pmod 4$ için $-1$, $p$ modülünde bir kare değildir, bu yüzden $\left(\frac{-1}{p}\right) = -1$ olur. $f(x) = x^3 - Dx$ yazın; bu tek fonksiyondur. Nokta sayımı $N_p = 1 + \sum_x\bigl(1 + \bigl(\frac{f(x)}{p}\bigr)\bigr) = p + 1 + \sum_x\bigl(\frac{f(x)}{p}\bigr)$ verir. $x \ne 0$ için $\bigl(\frac{f(-x)}{p}\bigr) = \bigl(\frac{-1}{p}\bigr)\bigl(\frac{f(x)}{p}\bigr) = -\bigl(\frac{f(x)}{p}\bigr)$ olur, bu yüzden $x$ ve $-x$ terimleri birbirini götürür. $x = 0$ terimi 0'dır. Demek ki $N_p = p + 1$ olur. (b) O zaman $N_p/p = 1 + 1/p$ olur ve bu, $D$'ye bağlı değildir. (c) $0.6555143886/5.2441151086 = 0.1250000$ olur, bu yüzden $L(E, 1)/\Omega_E = 1/8$ olur. Burada $r = 0$, $R_E = 1$ ve $N = 32$'dir, bu yüzden @eq:bsdm-strong, $L(E, 1)/\Omega_E = m \cdot c_2/4^2 = m/8$ olur. $m = 1$ öngörür: Ш aşikârdır.
:::

::: solution exr:bsdm-frey1986
(a) Burada $A \equiv 3 \pmod 4$ ve $32 \mid B$ olur, bu yüzden @exr:bsdm-frey-two, $(abc)^p$ yerine $ABC$ ile uygulanır. $\Delta' = (3 \cdot 32 \cdot 35)^2/2^8 = 3360^2/256 = 210^2 = 44100$ ve $c_4' = 9 + 96 + 1024 = 1129$ verir. $1129$ tek sayı olduğundan ve 3, 5, 7 modülünde sırasıyla 1, 4, 2 kalanlarını verdiğinden, 2, 3, 5 ve 7'deki indirgeme çarpımsaldır. Demek ki $N = 210$ ve $\log|\Delta'|/\log N = \log(210^2)/\log 210 = 2$ olur.

(b) $x^p + y^p = z^p$ olan pozitif $x$, $y$, $z$ alın. $x = 1$ ise $z > y \ge 1$ ve $z^p - y^p \ge z^p - (z - 1)^p \ge z^{p - 1} \ge 2$ olur; bu bir çelişkidir. Demek ki $x$, $y$, $z \ge 2$'dir ve ikişer ikişer aralarında asaldır; $|abc| = xyz \ge 2 \cdot 3 \cdot 5 = 30$ olur. $\ell = \log|abc|$ alın. O zaman $\log|\Delta'| = 2p\ell - 8\log 2$ olur ve $N = \prod_{q \mid abc} q \le |abc|$ olduğundan $\log N \le \ell$ olur. Demek ki $\log|\Delta'|/\log N \ge 2p - 8\log 2/\ell \ge 2p - 8\log 2/\log 6$ olur.

(c) $\varepsilon = 1$ alın. $8\log 2/\log 6$ sınırı yaklaşık $3.1$'dir, bu yüzden (b) $|\Delta'| \ge N^{2p - 3.1}$ verir, Szpiro'nun sınırı ise $|\Delta'| \le C_1N^7$ verir. Buradan $N^{2p - 10.1} \le C_1$ olur. $x, y, z \ge 2$ ikişer ikişer aralarında asal olduğundan $abc$'nin en az üç asal çarpanı vardır, bu yüzden $N \ge 2 \cdot 3 \cdot 5 = 30$ olur ve $p$ büyük olunca bu sağlanmaz. Demek ki sonsuz çoklukta $p$ için çözüm olması sanıyla çelişirdi.
:::
