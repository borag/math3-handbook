---
title: Çözümler
source: content/A6-modules/10-semisimple-modules/solutions.md
source_hash: "ba0da700"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ssm-simple
1. $\mathbb{Z}/6$ basit değildir, çünkü $(2)$ bir alt modüldür. $\mathbb{Q}[x]/(x^2 - 2)$ basittir, çünkü $x^2 - 2$ polinomu $\mathbb{Q}$ üzerinde indirgenemezdir. $\mathbb{C}[x]/(x^2 + 1)$ basit değildir, çünkü $x^2 + 1 = (x - i)(x + i)$ ve $(x - i)/(x^2 + 1)$, $0$'dan farklı bir has alt modüldür.
2. Hayır. Üst üçgen bir matris $e_1$'i $e_1$'in bir katına götürür, bu yüzden $k e_1$ doğrusu bir alt modüldür.
3. $\operatorname{Ann}(e_2)$, ikinci sütunu $0$ olan matrislerin kümesidir. $A \mapsto A e_2$ dönüşümü $M_2(k)$'yi basit modül $k^2$ üzerine götürür, bu yüzden çekirdeği maksimal bir sol idealdir.
:::

::: answer chk:ssm-schur
1. Bir $\mathbb{Z}/p \to \mathbb{Z}/q$ dönüşümünün görüntüsünün mertebesi $p$'yi ve $q$'yü böler, bu yüzden dönüşüm $0$'dır. $\operatorname{End}_{\mathbb{Z}}(\mathbb{Z}/p) \cong \mathbb{Z}/p$ bir cisimdir.
2. Modül $\mathbb{Q}(\sqrt 2)$ cismidir ve $\mathbb{Q}[x]$-doğrusal bir dönüşüm, $x$'in etkisi olan $\sqrt 2$ ile değişmelidir. Dolayısıyla $\mathbb{Q}(\sqrt 2)$'nin bir elemanıyla çarpımdır ve halka $\mathbb{Q}(\sqrt 2)$'dir.
3. $p$ indirgenemez olmak üzere $S \cong \mathbb{C}[x]/(p)$ olur, bu yüzden $p = x - \lambda$ olur. O zaman $x$, $S$ üzerinde $\lambda$ olarak etki eder.
:::

::: answer chk:ssm-semisimple
1. $\mathbb{Z}/30 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/3 \oplus \mathbb{Z}/5$ yarı basittir. $\mathbb{Z}/12$ yarı basit değildir, çünkü alt modülü $(3) \cong \mathbb{Z}/4$ yarı basit değildir (@prop:ssm-sub-quotient).
2. $0 \oplus \mathbb{Z}/2$ ve köşegen $\{(0, 0), (1, 1)\}$.
3. Hayır. Basit bir alt grubun mertebesi asaldır ve $\mathbb{Q}$'da $0$ dışında sonlu mertebeli eleman yoktur. Dolayısıyla $\mathbb{Q} \neq 0$, basit alt modüllerin toplamı değildir.
:::

::: answer chk:ssm-operators
1. Evet. $1$ ve $2$ özdeğerleri farklıdır, bu yüzden $m_A = (x - 1)(x - 2)$ polinomunun kare çarpanı yoktur.
2. Bir $m$ için $m_N = x^m$ olur ve $N \neq 0$ olduğundan $m \geq 2$ olur. Dolayısıyla $m_N$'nin kare çarpanı vardır ve @thm:ssm-operator uygulanır.
3. Evet. $m_A$, $\mathbb{R}$ üzerinde indirgenemez olan $x^2 + 1$'i böler. Böylece $m_A = x^2 + 1$ olur ve kare çarpanı yoktur.
:::

::: answer chk:ssm-cyclic
1. $\omega$, $1$'in ilkel bir küpkökü olmak üzere $\mathbb{C}[C_3] \cong \mathbb{C}^3$ ve $\mathbb{Q}[C_3] \cong \mathbb{Q} \times \mathbb{Q}(\omega)$ olur.
2. $\mathbb{F}_3[C_3]$ yarı basit değildir, çünkü $3$, $3$'ü böler. $\mathbb{F}_2[C_3] \cong \mathbb{F}_2 \times \mathbb{F}_4$ yarı basittir.
3. $8$'in bölenleri $1, 2, 4, 8$'dir, bu yüzden boyutlar $\varphi(d) = 1, 1, 2, 4$ olur.
:::

::: answer chk:ssm-isotypic
1. Bileşenler $\mathbb{Z}/2 \oplus \mathbb{Z}/2 \oplus 0$ ve $0 \oplus 0 \oplus \mathbb{Z}/3$'tür. Endomorfizma halkası $M_2(\mathbb{F}_2) \times \mathbb{F}_3$'tür.
2. $\operatorname{soc}(\mathbb{Z}/100) = (10)$, mertebesi $10$. $\operatorname{soc}(\mathbb{Z}/4 \oplus \mathbb{Z}/2) = (2) \oplus \mathbb{Z}/2$, mertebesi $4$.
3. $3^2 + 1^2 = 10$.
:::

::: answer chk:ssm-rings
1. $\mathbb{Z}/30 \cong \mathbb{F}_2 \times \mathbb{F}_3 \times \mathbb{F}_5$ yarı basittir. $\mathbb{Z}/12$ değildir, çünkü idealleri alt gruplarıyla aynıdır ve $\mathbb{Z}/12$, yarı basit bir $\mathbb{Z}$-modülü değildir.
2. İki tane: çarpan $\mathbb{C}$'nin $0$ olarak etki ettiği $\mathbb{C}^2$ ve $M_2(\mathbb{C})$'nin $0$ olarak etki ettiği $\mathbb{C}$.
3. Bir $W \subseteq k^2$ doğrusu için, satırları $W$ içinde olan matrisler basit bir $L_W \cong k^2$ sol idealini oluşturur. Basit sol idealler bunlardır. Sonra $M_2(k) = L_{k(1,0)} \oplus L_{k(0,1)} = L_{k(1,0)} \oplus L_{k(1,1)}$ olur.
:::

## Alıştırmalar

::: solution exr:ssm-z12
1. $\mathbb{Z}/12 \cong \mathbb{Z}/4 \oplus \mathbb{Z}/3$. $\mathbb{Z}/4$ grubunun tek bir minimal alt grubu vardır: $(2)$. $0$'dan farklı iki toplam terimi olsaydı ikisi de onu içerirdi, bu yüzden kesişimleri $0$ olmazdı.
2. Yarı basit değildir, çünkü $\mathbb{Z}/4$ değildir. Kaide, @prop:ssm-socle-zn gereğince $(2)$'dir. $(6)$'nın bir tümleyeninin mertebesi $6$ olur ve mertebesi $6$ olan tek alt grup $(6)$'yı içeren $(2)$'dir.
3. Bunlar, $\mathbb{Z}/12$'nin $(2)$ ve $(3)$ maksimal ideallerine göre bölüm modülleridir (@prop:ssm-simple-cyclic), yani $\mathbb{Z}/2$ ve $\mathbb{Z}/3$.
:::

::: solution exr:ssm-char2
$\operatorname{char} k \neq 2$ ise $x - 1$ ve $x + 1$ çarpanları farklıdır ve @thm:rcrt-crt, $M \cong k[x]/(x - 1) \oplus k[x]/(x + 1)$ sonucunu verir. Toplam terimleri, $M$ içinde $x + 1$ ve $x - 1$ ile gerilen doğrulardır. $\operatorname{char} k = 2$ ise $x^2 - 1 = (x + 1)^2$ polinomunun kare çarpanı vardır, bu yüzden @thm:ssm-operator gereğince $M$ yarı basit değildir.
:::

::: solution exr:ssm-z36
$\operatorname{soc}(\mathbb{Z}/36) = (6) = (18) \oplus (12)$, bileşenlerinin mertebeleri $2$ ve $3$'tür. $\operatorname{soc}(\mathbb{Z}/6 \oplus \mathbb{Z}/36) = \mathbb{Z}/6 \oplus (6)$. Bileşenleri $(3) \oplus (18) \cong (\mathbb{Z}/2)^2$ ve $(2) \oplus (12) \cong (\mathbb{Z}/3)^2$'dir.
:::

::: solution exr:ssm-which-simple
1. $\mathbb{Z}$ üzerinde $\mathbb{Q}$ basit değildir, çünkü $\mathbb{Z} \subset \mathbb{Q}$. $\mathbb{Q}$ üzerinde basittir ve endomorfizma halkası $\mathbb{Q}$'dur.
2. $k(t)$ üzerinde basittir ve endomorfizma halkası $k(t)$'dir. $k[t]$ üzerinde basit değildir, çünkü $k[t] \subset k(t)$.
3. $x$, $x^2 - x + 1 = 0$ denklemini sağlar ve bu denklemin gerçek kökü yoktur. Dolayısıyla modül $\mathbb{R}[x]/(x^2 - x + 1) \cong \mathbb{C}$ olur, bu basittir ve endomorfizma halkası $\mathbb{C}$'dir.
:::

::: solution exr:ssm-quaternion-matrix
1. @prop:ssm-matrix-simple gereğince $\mathbb{H}^2$ basittir ve gerçek boyutu $8$'dir.
2. @ex:ssm-end-column gereğince endomorfizmalar, $\mathbb{H}$'nin elemanlarıyla sağdan çarpımlardır, dolayısıyla halka $\mathbb{H}^{\mathrm{op}}$'dir. $q \mapsto \bar q$ dönüşümü çarpımları tersine çevirir, bu yüzden $\mathbb{H}^{\mathrm{op}} \cong \mathbb{H}$.
3. $\dim_{\mathbb{R}} R = 16$ ve her $C_j \cong \mathbb{H}^2$ olmak üzere ${}_R R = C_1 \oplus C_2$ olur. Yani $2$ kopya vardır.
:::

::: solution exr:ssm-q-c4
1. $x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$ olduğundan $\mathbb{Q}[C_4] \cong \mathbb{Q} \times \mathbb{Q} \times \mathbb{Q}(i)$ olur ve boyutlar $1, 1, 2$'dir.
2. $x^2 + 1$ polinomunun mod $3$ kökü yoktur, bu yüzden $\mathbb{F}_3[C_4] \cong \mathbb{F}_3^2 \times \mathbb{F}_9$. Mod $5$'te $x^4 - 1$ polinomunun $1, 2, 3, 4$ olmak üzere dört kökü vardır, bu yüzden $\mathbb{F}_5[C_4] \cong \mathbb{F}_5^4$.
3. Karakteristik $2$'de $x^4 - 1 = (x + 1)^4$ olur. @prop:ssm-socle-zn gereğince kaide, $(x + 1)^3$ ile gerilen doğrudur.
:::

::: solution exr:ssm-f2-dim3
Yarı basit bir modül, $p$ indirgenemez olmak üzere $\mathbb{F}_2[x]/(p)$ modüllerinin toplamıdır ve toplam terimleri izomorfizma farkıyla tektir (@thm:flen-krull-schmidt). Derecesi en çok $3$ olan indirgenemez $p$ polinomları $x$, $x + 1$, $x^2 + x + 1$, $x^3 + x + 1$ ve $x^3 + x^2 + 1$'dir. Derece örüntüleri $1 + 1 + 1$, $1 + 2$ ve $3$ olmak üzere $3$ tanedir ve bunlar toplam $4 + 2 + 2 = 8$ polinom seçimi verir:

1. üç tane birinci derece: $\operatorname{diag}(0,0,0)$, $\operatorname{diag}(0,0,1)$, $\operatorname{diag}(0,1,1)$, $\operatorname{diag}(1,1,1)$;
2. bir tane birinci, bir tane ikinci derece: $C$, $x^2 + x + 1$'in eşlik matrisi olmak üzere $\operatorname{diag}(0, C)$ ve $\operatorname{diag}(1, C)$;
3. bir tane üçüncü derece: $x^3 + x + 1$ ve $x^3 + x^2 + 1$'in eşlik matrisleri.
:::

::: solution exr:ssm-no-nilpotent-ideal
1. $x \in I$ olsun. Bu durumda $x = xe + xf$ olur ve $x - xe \in I$, $xf \in J$'dir. Dolayısıyla $xf \in I \cap J = 0$ ve $x = xe$ olur. $x = e$ için bu $e^2 = e$ verir ve $I = Ie \subseteq Re \subseteq I$ olur.
2. $I = Re$ ve $I^n = 0$ ise $e = e^n \in I^n = 0$ olur, bu yüzden $I = 0$.
3. $T_2(k)$ içinde $kE_{12}$ doğrusu, karesi $0$ olan bir sol idealdir. $\mathbb{Z}/8$ içinde $(2)$ idealinin küpü $0$'dır.
:::

::: solution exr:ssm-submodules-count
1. Alt modüller $\mathbb{F}_p$ üzerindeki alt uzaylardır: $0$, modülün kendisi ve $(p^2 - 1)/(p - 1) = p + 1$ doğru.
2. $\mathbb{Q}[C_6] \cong S_1 \oplus S_2 \oplus S_3 \oplus S_4$ olur; dört basit toplam terimi vardır ve sıfırlayanları $(\Phi_d)$ farklı olduğundan hiçbir ikisi izomorf değildir. @prop:ssm-sub-quotient gereğince bir $N$ alt modülü yarı basittir. @prop:ssm-isotypic gereğince $N$, izotipik bileşenlerinin toplamıdır ve her $N_S$, $\mathbb{Q}[C_6]$'nın $S$-bileşeni olan bir $S_i$ içinde yer alır. $S_i$ basit olduğundan $N_S$, $0$ ya da $S_i$'dir. Dolayısıyla $N$, $S_i$'lerin bir kümesinin toplamıdır ve bu $2^4 = 16$ verir. Halka değişmelidir, bu yüzden her alt modül bir idealdir.
:::

::: solution exr:ssm-multiplicities
$\mathbb{Z}/6 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/3$ ve benzeri olduğundan $M \cong (\mathbb{Z}/2)^2 \oplus (\mathbb{Z}/3)^2 \oplus (\mathbb{Z}/5)^2$ olur. İzotipik bileşenler, mertebesi sırasıyla $2$, $3$ ve $5$'i bölen elemanların alt gruplarıdır ve her birinin katlılığı $2$'dir. $2v = 0$ olan $v$'ler $(3a, 5b, 0)$ biçimindeki dört elemandır; bu, $\mathbb{F}_2$ üzerinde boyutu $2$ olan $(\mathbb{Z}/2)^2$'dir. @thm:ssm-end-isotypic gereğince $\operatorname{End}(M) \cong M_2(\mathbb{F}_2) \times M_2(\mathbb{F}_3) \times M_2(\mathbb{F}_5)$ olur ve mertebesi $2^4 \cdot 3^4 \cdot 5^4 = 810\,000$'dir.
:::

::: solution exr:ssm-real-blocks
1. $J = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ olmak üzere $A = \operatorname{diag}(J, J, 1)$.
2. $S_1$ ve $S_2$ basittir ve izomorf değildir, @sec:ssm-schur gereğince $\operatorname{End}(S_1) \cong \mathbb{C}$ ve $\operatorname{End}(S_2) = \mathbb{R}$'dir. Dolayısıyla @thm:ssm-end-isotypic, gerçek boyutu $8 + 1 = 9$ olan $M_2(\mathbb{C}) \times \mathbb{R}$ halkasını verir. $A$ ile değişmeli olan matrisler, $M$'nin $\mathbb{R}[x]$-doğrusal dönüşümleridir, bu yüzden boyutu $9$ olan bir uzay oluştururlar.
3. Bunlar, $c \in \mathbb{R}$ olmak üzere $\operatorname{diag}(B, c)$ matrisleridir; $B$, $aI + bJ$ biçiminde dört $2 \times 2$ bloktan oluşan $4 \times 4$ bir matristir.
:::

::: solution exr:ssm-c2xc2
1. $\mathbb{F}_3$ içinde $2$ tersinir elemandır. $s = \pm 1$ için $u_s = (1 + sa)/2$ elemanı $u_s^2 = u_s$, $u_1 + u_{-1} = 1$ ve $u_1 u_{-1} = 0$ koşullarını sağlar. Aynısı $v_t = (1 + tb)/2$ için de geçerlidir. Böylece $u_s v_t = (1 + sa)(1 + tb)/4$ biçimindeki dört çarpım, toplamı $1$ ve çarpımları $0$ olan idempotent elemanlardır. Her $u_s v_t$, üzerinde $a$'nın $s$, $b$'nin $t$ olarak etki ettiği bir doğru gerer. Dolayısıyla $\mathbb{F}_3[G] \cong \mathbb{F}_3^4$.
2. $S$ basit bir alt modül olsun. $(1 + a)^2 = 0$ olduğundan $1 + a$'nın $S$ üzerindeki çekirdeği $0$'dan farklı bir alt modüldür, yani $S$'nin kendisidir. Aynısı $1 + b$ için de geçerlidir. Dolayısıyla $S$, $G$'nin sabit vektörleri içinde yer alır ve bunlar $1 + a + b + ab = (1 + a)(1 + b)$'nin doğrusunu oluşturur. Bu doğru kaidedir. Bu doğru $\mathbb{F}_2[G]$'nin tamamı değildir, bu yüzden $\mathbb{F}_2[G]$ yarı basit değildir.
:::

::: solution exr:ssm-socle-essential
$N \neq 0$ alt modülü sonlu uzunluklu olduğundan, $N$'nin $0$'dan farklı en kısa uzunluklu bir alt modülü basittir. Bu alt modül $N \cap \operatorname{soc}(M)$ içinde yer alır. $f$ kaide üzerinde birebir ve $\ker f \neq 0$ ise $\ker f$, kaide ile $0$'dan farklı bir alt modülde kesişir ve bu bir çelişkidir. $\mathbb{Z}$-modülü $\mathbb{Z}$'nin kaidesi $0$'dır, çünkü her $n\mathbb{Z} \neq 0$ alt grubu $2n\mathbb{Z}$'yi içerir.
:::

::: solution exr:ssm-tensor-split
@prop:tnsm-cc gereğince $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C} \cong \mathbb{C} \times \mathbb{C}$ olur. İki cismin çarpımı iki basit idealin toplamıdır, bu yüzden yarı basittir. Basit modülleri, birinci çarpanın etki ettiği $\mathbb{C}$ ve ikinci çarpanın etki ettiği $\mathbb{C}$'dir. $1, x$ bir taban olduğundan $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{R}[x]/(x^2)$ cebiri $\mathbb{C}[x]/(x^2)$'dir. $0$'dan farklı tek has ideali $(x)$'tir ve bunun tümleyeni yoktur. Dolayısıyla yarı basit değildir.
:::

::: solution exr:ssm-schur1905
1. $hg$, $G$ üzerinde dolaştığından $\rho(h) \bar X \rho(h)^{-1} = \sum_g \rho(hg) X \rho(hg)^{-1} = \bar X$ olur.
2. Böylece $\bar X$, basit modül $\mathbb{C}^n$ üzerinde $\mathbb{C}[G]$-doğrusaldır ve @prop:ssm-schur-closed, $\bar X = cI$ sonucunu verir. Her terimin izi $\operatorname{tr} X$'tir, bu yüzden $cn = |G| \operatorname{tr} X$ olur.
3. Burada $n = 1$ ve her terim $X$'tir, bu yüzden $\bar X = 4X = (4 \operatorname{tr} X / 1) I$ olur.
:::

::: solution exr:ssm-maschke1899
1. $h \in G$ için $h \bar\pi h^{-1} = \frac{1}{|G|} \sum_g (hg) \pi (hg)^{-1} = \bar\pi$ olur, bu yüzden $\bar\pi$, $k[G]$-doğrusaldır. Her terim $V$'yi $gW = W$ içine götürür. $w \in W$ için $g^{-1} w \in W$ olur, dolayısıyla $g \pi g^{-1} w = w$ ve $\bar\pi w = w$ olur.
2. Böylece $\bar\pi^2 = \bar\pi$ ve görüntüsü $W$'dir. Sonra $V = W \oplus \ker \bar\pi$ olur ve çekirdek bir alt modüldür. Her alt modülün bir tümleyeni vardır ve @thm:ssm-equivalent uygulanır.
3. Burada $1/|G| = 1/2$ yoktur. $\pi + g \pi g^{-1}$ toplamı $1 + g$'yi $2(1 + g) = 0$'a götürür, bu yüzden $W$ üzerine bir izdüşüm değildir.
:::

::: solution exr:ssm-compute
1. Boyutlar, $n$'nin $d$ bölenleri için $\varphi(d)$'dir ve her bölen için bir tanedir. Örneğin $n = 12$ için $1, 1, 2, 2, 2, 4$ elde edilir.
2. $n = 1, 3, 5, \dots, 21$ için sayılar $1, 2, 2, 3, 3, 2, 2, 5, 3, 2, 6$'dır. Sayı $n = 3, 5, 11, 13, 19$ için $2$'dir. Bunlar, $2$'nin mod $n$'de mertebesi $n - 1$ olan asal $n$ sayılarıdır.
3. On altı matrisin on ikisi yarı basit bir $V_A$ verir. Dört istisna $\begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$, $\begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix}$, $\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ ve $\begin{bmatrix} 1 & 0 \\ 1 & 1 \end{bmatrix}$'dir.
:::

::: solution exr:ssm-lean
Bu, Mathlib içindeki `LinearMap.bijective_of_ne_zero` teoremidir.

```lean
example {R M N : Type*} [Ring R] [AddCommGroup M] [Module R M] [AddCommGroup N] [Module R N]
    [IsSimpleModule R M] [IsSimpleModule R N] (f : M →ₗ[R] N) (h : f ≠ 0) :
    Function.Bijective f :=
  LinearMap.bijective_of_ne_zero h
```
:::
