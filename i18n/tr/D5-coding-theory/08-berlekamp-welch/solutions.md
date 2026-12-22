---
title: "Çözümler"
source: content/D5-coding-theory/08-berlekamp-welch/solutions.md
source_hash: "e400f272"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:bwd-opening
1. $t = 5$ ve $t = 4$.
2. $y$ bir kod kelimesiyse $y$'yi döndürür, değilse başarısızlık bildirir.
3. İkili Hamming kodları için. Bunlar mükemmeldir, dolayısıyla yarıçapı 1 olan yuvarlar bütün kelimeleri kaplar.
:::

::: answer chk:bwd-welch
1. O zaman $w = 0$ ve $t = 2$'dir, dolayısıyla $7^2 = 49$ çözüm vardır.
2. $E = 1$'dir ve $N$, $N(\alpha_i) = y_i$ olan, derecesi $k$'den küçük bir polinomdur. Yalnızca $y$ bir kod kelimesiyse vardır.
3. $n - w$ doğru nokta, $P$'nin $n - w$ farklı kökü olmalıdır.
:::

::: answer chk:bwd-syndromes
1. $e = 0$. $S = 0$ için $\Omega \equiv 0$'dır, dolayısıyla derecesi $2t$'den küçük olduğu için $\Omega = 0$'dır. @eq:bwd-omega-value gereğince bu, $w = 0$ olmasını gerektirir.
2. $\Lambda = 1 - 2x = 1 + 5x$ ve $\Omega = Y_1 X_1 = 8 = 1$'dir. $4 \cdot 2^j$ sendromları $S = 1 + 2x + 4x^2 + x^3$ verir.
3. Evet. Kongrüans doğru kalır, $\deg(x\Lambda) = w + 1 \le t$ ve $\deg(x\Omega) \le w < t$'dir.
:::

::: answer chk:bwd-pgz
1. $w = t$, çünkü $w < t$ için $H_t$ tekildir.
2. $H_2$'nin satırları $(1, 2)$ ve $(2, 4)$'tür, dolayısıyla tekildir. $H_1 = (1)$ tersinirdir, dolayısıyla $w = 1$'dir. O zaman $\Lambda_1 = -2$'dir, dolayısıyla $X_1 = 2$ ve $\Omega = 1$'dir. Forney formülü $Y_1 = -1/(-2) = 4$ verir.
3. $X_l^{-1}$, $\Lambda$'nın basit bir sıfırıdır ve türev basit bir sıfırda 0 değildir.
:::

::: answer chk:bwd-sugiyama
1. $r_4$'te durulur ve $\deg t_4 = 10 - \deg r_3 = 3$'tür. Demek ki 3 hata vardır.
2. Bir sonraki $t_{i+1}$ polinomunun derecesi $2t - \deg r_i > t$'dir. Demek ki anahtar denklemin bir çözümünde yer almaz.
:::

::: answer chk:bwd-massey
1. İkisi için de $L = 1$'dir. Yazmaçlar, $1, 1, 1, 1$ için $C = 1 + x$ ve $1, 0, 0, 0$ için $C = 1$'dir.
2. $20 + 1 - 7 = 14$.
3. $2w$. Ardışık herhangi $2w$ sendromun karmaşıklığı $w$'dir ve @prop:bwd-lc-determined gereğince onları bu uzunlukta yalnızca bir yazmaç üretir. Alıcı $w$'yi bilmez, dolayısıyla $2t$ sendromun hepsini okur.
:::

::: answer chk:bwd-erasures
1. $2e + 10 \le 32$'den 11 hata elde ederiz.
2. $t = 2$'dir, dolayısıyla 2 hata ve 4 sendrom.
3. $s$ sayısı uzunluğu değiştirir, bu yüzden $n - s \ge k$ gerekir. $e$ sayısı ise daha kısa kodun $\lfloor (n - s - k)/2 \rfloor$ tek türlü çözme yarıçapıyla karşılaştırılır.
:::

## Alıştırmalar

::: solution exr:bwd-hand
Burada $E = x + a$'dır. Altı doğrusal denklemin tek bir çözümü vardır: $E = x + 5 = x - 2$ ve $N = x^2 + 3 = (x + 2)(x - 2)$. Demek ki $f = x + 2$'dir ve 2 noktası yanlıştır. Bu, üçüncü harftir: 1 değil, 4 olmalıdır.

$t = 2$ için $w = 1$'dir. @prop:bwd-welch-locator gereğince çözümler, $\mathbb{F}_7$'nin 7 elemanı $a$ için $E = (x - 2)(x - a)$ ve $N = (x + 2)E$'dir.
:::

::: solution exr:bwd-lc-one
$L \le 3$ için $j = 3$ denklemi $1 = 0$ der. $L = 4$ için denklem yoktur, dolayısıyla uzunluğu 4 olan $q^4$ yazmacın hepsi işler. $0, 0, 0, 1, 0$ için karmaşıklık en az 4'tür. 4 uzunluğuyla denklem yalnızca $s_4 + c_1 s_3 = c_1 = 0$'dır, dolayısıyla karmaşıklık 4'tür.
:::

::: solution exr:bwd-one-error
$S_1 = Y_1 X_1$ ve $S_2 = Y_1 X_1^2$'den $X_1 = S_2/S_1$ ve $Y_1 = S_1^2/S_2$ elde ederiz. Burada $\Lambda' = -X_1$ ve $\Omega = Y_1 X_1$'dir, dolayısıyla $-\Omega/\Lambda' = Y_1$'dir. Örnekte $X_1 = 2$ ve $Y_1 = 1/2 = 4$'tür.
:::

::: solution exr:bwd-homogeneous
1. Artık $E$'de $t + 1$, $N$'de $t + k$ bilinmeyen vardır. Bunlar birlikte, $n$ homojen doğrusal denklemde $2t + k + 1 = n + 1$ bilinmeyendir, dolayısıyla sıfırdan farklı bir çözüm vardır.
2. $P = N - fE$ polinomunun derecesi $t + k$'den küçüktür ve en az $n - w \ge t + k$ kökü vardır. Demek ki $N = fE$'dir. $E = 0$ ise $N = 0$ da olur.
:::

::: solution exr:bwd-too-many
Burada $t = 1$ ve $\deg N \le 1$'dir. $y_i = \alpha_i$ için bir $E = x + a$ çözümü, $x(x + a) - N$'yi, derecesi 2 olan ve üç kökü, yani 1, 2, 3 olan bir polinom yapar. Bu olanaksızdır. $y_i = \alpha_i^{-1}$ için $E = x$, $N = 1$ ikilisi bir çözümdür.

Kod kelimeleri sabit kelimelerdir. İki kelimede de üç harf birbirinden farklıdır, dolayısıyla her kod kelimesine göre en az iki hata vardır. Teorem yalnızca bir hataya izin verir.
:::

::: solution exr:bwd-start
$Y'_l = Y_l X_l^{b-1} \ne 0$ olmak üzere $S_j = \sum_l Y_l X_l^{b+j-1} = \sum_l Y'_l X_l^j$'dir. Demek ki @thm:bwd-key-equation, aynı $\Lambda$ ile ve $\Omega$'da $Y_l$ yerine $Y'_l$ ile geçerlidir. Forney formülü $Y'_l$'yi verir ve $Y_l = X_l^{1-b} Y'_l$'dir.
:::

::: solution exr:bwd-two-errors
İki hata için $X_1 \ne X_2$ olduğundan $S_1 = X_1 + X_2 \ne 0$'dır. Karakteristik 2'de
$$ S_1^3 = X_1^3 + X_2^3 + X_1 X_2 (X_1 + X_2) = S_3 + X_1 X_2 S_1 . $$
Demek ki $X_1 X_2 = S_3/S_1 + S_1^2$ ve $\Lambda = 1 + (X_1 + X_2) x + X_1 X_2 x^2$'dir. Bir hata için $S_1 = X_1 \ne 0$ ve $S_3 = S_1^3$'tür, dolayısıyla son katsayı 0 ve $\Lambda = 1 + X_1 x$'tir. Demek ki alıcı $S_3 = S_1^3$ olup olmadığını test eder.
:::

::: solution exr:bwd-transform
İndirgeme bağıntısı $S_j = -5 S_{j-2} = 2 S_{j-2}$'dir. Demek ki $S_5 = 4$ ve $S_6 = 4 = S_0$'dır. $\mathbb{F}_7$'de $n = 6 = -1$ olduğu için ters dönüşüm, $(S_0, \dots, S_5) = (4, 1, 1, 2, 2, 4)$ ile $e_i = -\sum_{j=0}^{5} S_j 3^{-ij}$'dir. Örneğin $3^{-1} = 5$ ve
$$ e_1 = -(4 + 1 \cdot 5 + 1 \cdot 4 + 2 \cdot 6 + 2 \cdot 2 + 4 \cdot 3) = -41 = 1 . $$
Sonuç, @ex:bwd-key örneğindeki gibi, $e = (0, 1, 0, 0, 3, 0)$'dır.
:::

::: solution exr:bwd-erasures-sharp
Uzaklıkları $d = n - k + 1 \le 2e + s$ olan iki $c$ ve $c'$ kod kelimesi alın. $s$ konumu, aralarında $c$ ile $c'$'nün farklı olduğu olabildiğince çok konum bulunacak biçimde silin. $c_i \ne c'_i$ olan en çok $2e$ konum kalır. $y$, bunların en çok $e$ tanesinde $c$ ile, yine en çok $e$ tane olan ötekilerde $c'$ ile uyuşsun. $c_i = c'_i$ olan yerlerde $y_i = c_i$ olsun. O zaman $y$, $c$'den de $c'$'den de gelebilir ve bir çözücü bunlardan en çok birini döndürür.
:::

::: solution exr:bwd-lean
```lean
import Mathlib.Algebra.Polynomial.FieldDivision

open Polynomial

theorem bezout {F : Type*} [Field F] [DecidableEq F] (a b : F[X]) :
    ∃ s t : F[X], a * s + b * t = EuclideanDomain.gcd a b :=
  ⟨_, _, (EuclideanDomain.gcd_eq_gcd_ab a b).symm⟩
```

İfade son satır hakkındadır. Bir çözücü daha önce, derecesi $t$'den küçük olan ilk $r_i$'de durur ve oradaki $t_i$'nin derecesine gerek duyar.
:::

::: solution exr:bwd-rank
@thm:bwd-pgz ispatı gereğince $H_\nu$'nün rankı en çok $w$'dir. $H_\nu$'nün ilk $w$ satırı ve sütunu, tersinir olan $H_w$'yi oluşturur, dolayısıyla rank en az $w$'dir. $w = 0$ için matris 0'dır.

$\mathbb{F}_7$ üzerinde $X_1 = 1$, $Y_1 = 1$, $X_2 = 3$, $Y_2 = 2$ alın. O zaman $S_1 = 1 + 6 = 0$'dır, dolayısıyla $H_1$ tekildir, ama $w = 2$'dir.
:::

::: solution exr:bwd-euclid-points
$\deg r_0 = n \ge t + k$'dir, dolayısıyla $i \ge 1$ ve $\deg r_{i-1} \ge t + k$'dir. @prop:ffc-euclid-degrees gereğince $\deg t_i = n - \deg r_{i-1} \le t$ ve $t_i \ne 0$'dır. $r_i = s_i P + t_i R$'den her $j$ için $r_i(\alpha_j) = y_j t_i(\alpha_j)$ elde ederiz. Demek ki $r_i - f t_i$'nin derecesi $t + k$'den küçüktür ve bu polinom $n - w \ge t + k$ doğru noktada sıfırdır. Demek ki $r_i = f t_i$'dir.

İnterpolasyon da Öklid algoritması da $O(n^2)$ işlem alır, $P$ için çarpımlar da öyle.
:::

::: solution exr:bwd-erasure-locator
1. $y$'nin bütün yanlış harfleri, hataların ve silintilerin $e + s$ yerindedir. $\Omega$'yı, @def:bwd-error-evaluator içindeki gibi, bütün bu yerler üzerinden alın. Silinen bir konumdaki değer 0 olabilir. @thm:bwd-key-equation ispatındaki gibi $\Lambda \Gamma S \equiv \Omega$ ve $\deg \Omega < e + s$'dir. $X_l$ bir hatanın yeriyse, $X$ öteki yerleri taramak üzere, $\Omega(X_l^{-1}) = Y_l X_l \prod (1 - X X_l^{-1}) \ne 0$'dır.
2. $A\Omega \equiv A\Lambda T \equiv \Lambda B \pmod{x^{2t}}$'dir. $e \le u$ olduğu için iki tarafın da derecesi $e + u + s \le 2u + s \le 2t$'den küçüktür. Demek ki $A\Omega = \Lambda B$'dir. 1\. madde gereğince $\Lambda$ ile $\Omega$ aralarında asaldır, dolayısıyla $A = h\Lambda$ ve $B = h\Omega$'dır.
:::

::: solution exr:bwd-count
Uzunluğu $M$ ve karmaşıklığı $L$ olan bir dizi alın ve bir terim ekleyin. Yeni terimin bir değeri için yazmaç bozulmaz ve $L$ aynı kalır. @thm:bwd-massey ispatı gereğince öteki $q - 1$ değer için yeni karmaşıklık $\max(L, M + 1 - L)$'dir. Demek ki $1 \le L \le M + 1$ için, $A_M(M + 1) = 0$ olmak üzere:

- $2L \le M$ için $A_{M+1}(L) = A_M(L)$'dir;
- $2L = M + 1$ için $A_{M+1}(L) = q A_M(L)$'dir;
- $2L \ge M + 2$ için $A_{M+1}(L) = q A_M(L) + (q - 1) A_M(M + 1 - L)$'dir.

$M = 1$ için formül doğrudur: $A_1(0) = 1$ ve $A_1(1) = q - 1$. Formülün $M$ için geçerli olduğunu varsayın. Birinci durumda minimum, $M$ için de $M + 1$ için de $2L - 1$'dir. İkinci durumda minimum $M$ için $M - 1$, $M + 1$ için $M = 2L - 1$'dir. Üçüncü durumda önce $L \le M$ olsun. $A_M(L)$ de $A_M(M + 1 - L)$ de bilinir ve toplam şudur:
$$ (q - 1) q^{2M - 2L + 1} + (q - 1)^2 q^{2M - 2L + 1} = (q - 1) q^{2(M+1) - 2L} . $$
$L = M + 1$ için toplam $(q - 1) A_M(0) = q - 1$'dir. $A_{M+1}(0)$ sayısı 1'dir.
:::

::: solution exr:bwd-compute
Bunu $\operatorname{RS}_{256}[255, 223]$ için `TestDecoders` yapar. 16 hatayla 1000 kelimenin hepsi doğru çözülür. 17 hatayla 1000 kelimenin hepsi başarısızlık verir ve dört çözücü uyuşur. @ex:bwd-balls gereğince rastgele bir kelime $2.6 \cdot 10^{-14}$ olasılıkla bir yuvardadır, dolayısıyla 1000 denemede yanlış bir kod kelimesi beklenmez.

Bunu $\operatorname{RS}_{16}[15, 11]$ için `TestSmallCodes` yapar. 2 hatayla bütün kelimeler doğrudur. 3 hatayla 1000 kelimenin 300'ü yanlış bir kod kelimesi, 700'ü başarısızlık verir. Bu, $0.364$ oranıyla aynı büyüklüktedir.
:::

::: hint exr:bwd-paper
1\. madde için @thm:bwd-massey ispatını kullanın: sonda $B$'nin uzunluğu $L_B = j' + 1 - L$ ve $m = M - j'$'dür. 2\. madde için satırların bağımlı olduğunu varsayın ve $j_0$, bağımlılıktaki son satır olsun. O zaman uzunluğu $j_0 - L$ olan bir yazmaç $s_0, \dots, s_{j_0 - 1}$'i üretir. @prop:bwd-massey-length ile karşılaştırın. 3\. madde için makalenin başlığını okuyun: iki konuyu da adlandırır.
:::
