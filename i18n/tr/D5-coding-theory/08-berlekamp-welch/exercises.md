---
title: "Alıştırmalar"
source: content/D5-coding-theory/08-berlekamp-welch/exercises.md
source_hash: "f202a97f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:bwd-hand {level=1}
$y = (3, 5, 1, 1, 6, 0)$ kelimesi, noktaları $1, 3, 2, 6, 4, 5$ olan $\operatorname{RS}_7[6, 2]$'den gelir. Bir hatası vardır. Derecesi 1 olan $E$'yi, derecesi en çok 2 olan $N$'yi, iletiyi ve yanlış konumu bulun. Sonra @eq:bwd-welch sisteminin $t = 2$ ile bütün çözümlerini betimleyin.
:::

::: exercise exr:bwd-lc-one {level=1}
$0, 0, 0, 1$ dizisinin doğrusal karmaşıklığının her cisim üzerinde 4 olduğunu gösterin. $\mathbb{F}_q$ üzerinde onu, uzunluğu 4 olan kaç yazmaç üretir? $0, 0, 0, 1, 0$'ın karmaşıklığı nedir?
:::

::: exercise exr:bwd-one-error {level=1}
$w = 1$ olsun. $X_1$ ve $Y_1$'i $S_1$ ve $S_2$ cinsinden yazın ve Forney formülünü kontrol edin. $\mathbb{F}_7$ üzerinde $S_1 = 1$, $S_2 = 2$ için hatanın yeri ve değeri nedir?
:::

::: exercise exr:bwd-homogeneous {level=2}
@eq:bwd-welch içinde $E$ üzerindeki koşulun yerine $\deg E \le t$ koyun. Artık $(0, 0)$ bir çözümdür.

1. $n - k$ çift sayı olsun. Her $y$ kelimesi için $(0, 0)$'dan başka bir çözüm olduğunu ispatlayın.
2. $w \le t$ olsun. $(0, 0)$'dan başka her çözüm için $E \ne 0$ ve $N = fE$ olduğunu ispatlayın.
:::

::: exercise exr:bwd-too-many {level=2}
$q \ge 5$ asal olsun ve noktaları $1, 2, 3$ olan $\operatorname{RS}_q[3, 1]$'i alın. $y = (1, 2, 3)$ için @eq:bwd-welch sisteminin çözümü olmadığını gösterin. $y_i = \alpha_i^{-1}$ için bir çözüm olduğunu, ama $E$'nin $N$'yi bölmediğini gösterin. Bu neden @thm:bwd-welch ile çelişmez?
:::

::: exercise exr:bwd-start {level=2}
Devirli bir kodun sıfırları, bir $b \in \mathbb{Z}$ için $\alpha^b, \dots, \alpha^{b+2t-1}$'dir. $S_j = y(\alpha^{b+j-1})$ olsun ve $S(x)$'i önceki gibi tanımlayın. Hangi $\Lambda$ ve $\Omega$ anahtar denklemi sağlar? Hata değerlerinin $-X_l^{1-b} \, \Omega(X_l^{-1})/\Lambda'(X_l^{-1})$ olduğunu ispatlayın.
:::

::: exercise exr:bwd-two-errors {level=2}
$\delta = 5$ olan ikili bir BCH kodu için $t = 2$'dir. Bir ya da iki hata için $S_1 \ne 0$ ve $\Lambda = 1 + S_1 x + (S_3/S_1 + S_1^2) x^2$ olduğunu ispatlayın. Alıcı yalnızca bir bitin yanlış olduğunu nasıl görür?
:::

::: exercise exr:bwd-transform {level=2}
@ex:bwd-key örneğinden $\Lambda = 1 + 5x^2$ ve $S_1, \dots, S_4 = 1, 1, 2, 2$'yi alın. $S_5$ ve $S_6 = S_0$'ı indirgeme bağıntısıyla hesaplayın ve $e$ hatasını ters dönüşümle bulun.
:::

::: exercise exr:bwd-erasures-sharp {level=2}
$2e + s > n - k$ olmak üzere $1 \le k \le n$, $0 \le s \le n$ ve $e \ge 0$ olsun. $\operatorname{RS}_q[n, k]$ için, $s$ silinti ve en çok $e$ hatadan oluşan örüntülerin hepsini düzelten bir çözücü bulunmadığını ispatlayın.
:::

::: exercise exr:bwd-lean {level=2 lean=true}
Lean 4'te Mathlib ile, $F$ bir cisim ve $a, b \in F[x]$ olsun. $as + bt = \gcd(a, b)$ olan $s$ ve $t$'nin var olduğunu `EuclideanDomain.gcd_eq_gcd_ab` ile ispatlayın. Bir çözücü, @eq:ffc-euclid içindeki satırlardan, bu ifadenin söz etmediği hangilerine gerek duyar?
:::

::: exercise exr:bwd-rank {level=3}
$w \le t$ olsun. $w \le \nu \le t$ için $H_\nu$'nün rankının $w$ olduğunu ispatlayın. Bir cisim üzerinde, $H_1$'in tekil olduğu iki hata bulun.
:::

::: exercise exr:bwd-euclid-points {level=3}
$n - k = 2t$ ve $y \ne 0$ olsun. $P = \prod_i (x - \alpha_i)$ olsun ve $R$, her $i$ için $R(\alpha_i) = y_i$ olan, derecesi $n$'den küçük polinom olsun. Öklid algoritmasını $r_0 = P$ ve $r_1 = R$ üzerinde çalıştırın ve derecesi $t + k$'den küçük olan ilk $r_i$'de durun. $w \le t$ ise $f = r_i / t_i$ olduğunu ispatlayın. Bu çözücü kaç işlem alır?
:::

::: exercise exr:bwd-erasure-locator {level=3}
$y$'nin $Z_1, \dots, Z_s$ yerlerinde 0 ile doldurulmuş $s \le 2t$ silintisi ve başka yerlerde $e$ hatası olsun; $2e + s \le 2t$ olsun. $\Gamma = \prod_i (1 - Z_i x)$ ve $T = \Gamma S \bmod x^{2t}$ olsun. $\Lambda$, silintiler olmadan, $e$ hatanın yer polinomu olsun.

1. Derecesi $e + s$'den küçük olan ve $\Lambda$ ile ortak sıfırı olmayan bir $\Omega$ ile $\Lambda T \equiv \Omega \pmod{x^{2t}}$ olduğunu ispatlayın.
2. $u = \lfloor (2t - s)/2 \rfloor$ olsun. $AT \equiv B \pmod{x^{2t}}$, $\deg A \le u$ ve $\deg B < u + s$ olan her $(A, B)$ ikilisinin $(h\Lambda, h\Omega)$ biçiminde olduğunu ispatlayın.
:::

::: exercise exr:bwd-count {level=3}
$A_M(L)$, $\mathbb{F}_q$ üzerinde uzunluğu $M$ ve doğrusal karmaşıklığı $L$ olan dizilerin sayısı olsun. $A_M(0) = 1$ olduğunu ve aşağıdaki eşitliği ispatlayın:
$$ A_M(L) = (q - 1) \, q^{\min(2L - 1, \, 2M - 2L)} \qquad (1 \le L \le M) . $$
:::

::: exercise exr:bwd-compute {level=3 compute=true}
$\operatorname{RS}_{256}[255, 223]$'ün 16 rastgele hatalı 1000 rastgele kelimesini dört çözücüyle çözün (tohum 1) ve çözücülerin uyuştuğunu kontrol edin. Sonra 17 hata kullanın; yanlış kod kelimelerini ve başarısızlıkları sayın. @ex:bwd-balls ile karşılaştırın. İkisini de $\operatorname{RS}_{16}[15, 11]$ için 2 ve 3 hatayla yineleyin.
:::

::: exercise exr:bwd-paper {level=4 source=massey1969}
$s_0, \dots, s_{M-1}$'in doğrusal karmaşıklığı, $2L > M$ ve $L \le M$ olmak üzere $L$ olsun ve terimlerin hepsinin 0 olmadığını varsayın. $C$, $B$ ve $m$, @alg:bwd-massey algoritmasının sonundaki değerler olsun.

1. $\deg Q < 2L - M$ olan $q^{2L-M}$ tane $C + Q x^m B$ polinomunun hepsinin $\mathbb{F}_q$ üzerindeki en kısa yazmaçlara ait olduğunu ispatlayın.
2. $L$ bilinmeyen $c_1, \dots, c_L$ için $M - L$ tane @eq:bwd-register denkleminin bağımsız olduğunu ispatlayın. Buradan 1. maddenin bütün en kısa yazmaçları verdiğini çıkarın.
3. Makalede karşılık gelen teoremi ve yazmaçları BCH kodlarının çözülmesine bağlayan kısmı bulun.
:::
