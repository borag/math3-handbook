---
title: Çözümler
source: content/T4-elliptic-curves/01-plane-cubics/solutions.md
source_hash: "56e0cb8b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cubc-examples
1. $t = 3$ için $x = (1 - 9)/(1 + 9) = -4/5$ ve $y = 3(-4/5 + 1) = 3/5$. Nokta $(-4/5, 3/5)$'tir.
2. Doğru $y = x + 1$'dir ve $x^3 + 1 - (x + 1)^2 = x^3 - x^2 - 2x = x(x - 2)(x + 1)$. Üçüncü nokta $(-1, 0)$'dır.
3. $x^3 + (a - m^2)x^2 + \cdots$ polinomunun üç kökünün toplamı $m^2 - a$'dır, bu yüzden $x_3 = m^2 - a - x_1 - x_2$.
:::

::: answer chk:cubc-projective
1. $[2 : 4 : 6] = [1 : 2 : 3] = [1/3 : 2/3 : 1]$. $[-1 : -2 : 3]$ noktası farklıdır, çünkü $-1$ çarpanı son koordinatı $-3$ yapardı.
2. Burada $a = 2$ ve $b = -3$, bu yüzden sonsuzdaki nokta $[b : -a : 0] = [-3 : -2 : 0] = [3 : 2 : 0]$'dır. $X - Y = 0$ ve $X - Y + Z = 0$ doğruları $Z = 0$ ve $X = Y$ olduğu yerde, yani $[1 : 1 : 0]$ noktasında kesişir.
3. $Y^2Z = X^3 - XZ^2$. $Z = 0$ için $X^3 = 0$ elde edilir, bu yüzden sonsuzdaki tek nokta $O = [0 : 1 : 0]$'dır.
:::

::: answer chk:cubc-intersection
1. $x^3 - x = x(x - 1)(x + 1)$ üç basit köke sahiptir, bu yüzden katlılık $(0, 0)$, $(1, 0)$ ve $(-1, 0)$ noktalarının her birinde 1'dir.
2. $F = Y^2Z - X^3 - Z^3$ için $\nabla F = (-3X^2, 2YZ, Y^2 - 3Z^2)$ olur ve bu $(2, 3, 1)$ noktasında $(-12, 6, 6)$'dır. Teğet $-12X + 6Y + 6Z = 0$, yani $y = 2x - 1$'dir.
3. $f = y^2 + y - x^3 + x$ için $(0, 0)$ noktasında $f_x = 1$ ve $f_y = 1$'dir, bu yüzden teğet $y = -x$'tir. Yerine koymak $x^2 - x - x^3 + x = x^2(1 - x)$ verir. $(0, 0)$ noktasındaki katlılık 2'dir, yani bu nokta büküm değildir ve teğet eğriyi $(1, -1)$ noktasında yeniden keser.
:::

::: answer chk:cubc-singular
1. Burada $f(x) = x^3 - 3x + 2 = (x - 1)^2(x + 2)$. Tekil bir noktada $y = 0$ ve $f(x) = f'(x) = 0$ olur, bu yüzden nokta $(1, 0)$'dır. $x = 1 + u$ alınca denklem $y^2 = u^3 + 3u^2$ olur, dolayısıyla $f_2 = y^2 - 3u^2 = (y - \sqrt 3 u)(y + \sqrt 3 u)$. Nokta bir düğümdür ve teğet doğruları $y = \pm\sqrt 3 (x - 1)$'dir.
2. $\Delta(x^3 - x) = 4$. Tek sayı olan $p$ için bu, $\mathbb{F}_p$ içinde 0 değildir, bu yüzden eğri @prop:cubc-weierstrass-smooth gereğince tekil olmayan bir eğridir. $p = 2$ için eğri @pit:cubc-char-two gereğince $(1, 0)$ noktasında tekildir. Yani yalnızca $p = 2$.
3. $\mathbb{F}_2$ üzerinde $f_y = 2y = 0$ ve $f_x = -3x^2 = x^2$, bu yüzden $x = 0$. Sonra $f = y^2 - 1 = 0$ ifadesinden $y = 1$ bulunur. $(0, 1)$ noktası tekildir.
:::

::: answer chk:cubc-chord-tangent
1. Eğim $(3 - 1)/(2 - 0) = 1$'dir, bu yüzden $x_3 = 1 - 0 - 2 = -1$ ve $y_3 = 1 + 1 \cdot (-1 - 0) = 0$. Yani $(0, 1) * (2, 3) = (-1, 0)$ ve $(0, 1) + (2, 3) = (-1, 0)$, kendi yansımasıdır.
2. $(0, 0)$ noktasındaki teğet düşeydir, çünkü orada $y = 0$'dır, bu yüzden $(0, 0) + (0, 0) = O$. $(1, 0)$ ve $(-1, 0)$ noktalarından geçen doğru $y = 0$'dır ve üçüncü noktası $(0, 0)$'dır. Yani $(1, 0) + (-1, 0) = O * (0, 0) = (0, 0)$.
3. Doğru eğriyi $P$'de iki kez, $Q$'da bir kez keser, toplam üçtür. Bu yüzden $P$ ve $Q$'dan sonraki üçüncü nokta $P$'dir.
:::

::: answer chk:cubc-rational
1. $t = y/x = 6/3 = 2$. $t = 3$ için nokta $(9 - 1, 27 - 3) = (8, 24)$'tür. Kontrol edin: $24^2 = 576 = 512 + 64$.
2. $(-3)^3 - 36 \cdot (-3) = -27 + 108 = 81 = 9^2$. Üç sayı $(9 - 36)/9 = -3$, $-36/9 = -4$ ve $45/9 = 5$'tir. Kenarları 3, 4, 5 olan üçgenin alanı 6'dır.
3. $\varphi = g/h$ için her $c$ değeri, sıfır olmayan $g - ch$ polinomunun sonlu sayıda kökünde alınır ve $h$'nin kökü olmayan sonsuz sayıda rasyonel $t$ vardır.
:::

::: answer chk:cubc-link-g2
1. Noktalar $[1 : 1 : 0]$, $[1 : 0 : 1]$ ve $[0 : 1 : 1]$'dir. $\mathbb{F}_2^3$ içinde $(1, 1, 0) + (1, 0, 1) = (0, 1, 1)$.
2. $Y^3 - XZ^2$ ifadesi $s^3t^3 - s^2t^4 = s^2t^3(s - t)$ olur. $s = 0$, $t = 0$ ve $s = t$ kökleri sırasıyla $[0 : 0 : 1]$, $[1 : 0 : 0]$ ve $[1 : 1 : 1]$ noktalarını verir, katlılıklar $2 + 3 + 1 = 6$'dır.
:::

## Alıştırmalar

::: solution exr:cubc-third-point
Eğim $(1 - 0)/(0 - (-1)) = 1$'dir, bu yüzden $x_3 = 1 - (-1) - 0 = 2$ ve $y_3 = 0 + 1 \cdot (2 + 1) = 3$. Üçüncü nokta $(2, 3)$'tür ve $3^2 = 9 = 2^3 + 1$. Toplam onun yansımasıdır: $(-1, 0) + (0, 1) = (2, -3)$.
:::

::: solution exr:cubc-p2-f3
Dokuz tane $[x : y : 1]$ noktası ile $[0 : 1 : 0]$, $[1 : 1 : 0]$, $[2 : 1 : 0]$ ve $[1 : 0 : 0]$ noktaları: toplam on üç nokta. Bir doğrunun $3^2 - 1 = 8$ sıfır olmayan vektörü vardır ve her noktaya ikişer tane düşer, yani 4 nokta. Doğrular, bir çarpan farkıyla sıfır olmayan $(a, b, c)$ üçlüleridir, bu yüzden 13 tanedir.
:::

::: solution exr:cubc-node-check
Hayır. $f = y^2 - x^3 - 3x^2$ için $f_x = -3x(x + 2)$ ve $f_y = 2y$. Tekil bir noktada $y = 0$ ve $x \in \{0, -2\}$ olur ve $f(-2, 0) = -4 \neq 0$. Yani tek tekil nokta $(0, 0)$'dır ve $f_2 = y^2 - 3x^2 = (y - \sqrt 3 x)(y + \sqrt 3 x)$ olduğundan bu bir düğümdür; teğetleri $y = \pm\sqrt 3 x$, $\mathbb{Q}$ üzerinde tanımlı değildir. $y = tx$ doğrusu $t^2x^2 = x^3 + 3x^2$ verir, bu yüzden $x = t^2 - 3$ ve $y = t^3 - 3t$.
:::

::: solution exr:cubc-homogenize
Derece 3'e ulaşmak için her tek terimliyi $Z$'nin bir kuvvetiyle çarpın: $F = Y^2Z + YZ^2 - X^3 + XZ^2$. $Z = 0$ için $F = -X^3$, bu yüzden sonsuzdaki tek nokta $O = [0 : 1 : 0]$'dır. Gradyan $\nabla F = (-3X^2 + Z^2,\ 2YZ + Z^2,\ Y^2 + 2YZ + 2XZ)$ olur ve $O$'da $(0, 0, 1)$'dir. Yani $O$ tekil olmayan bir noktadır ve teğet doğrusu $Z = 0$'dır. $p = (0, 1, 0)$ ve $q = (1, 0, 0)$ ile $F(sp + tq) = F(t, s, 0) = -t^3$ elde ederiz, bu yüzden $I_O(C, T) = 3$ ve $O$ bir bükümdür.
:::

::: solution exr:cubc-lean-point
Lemma, hedefi $5^2 + 0 \cdot 3 \cdot 5 + 0 \cdot 5 = 3^3 + 0 \cdot 3^2 + 0 \cdot 3 + (-2)$ biçimine getirir ve `norm_num` $25 = 25$ eşitliğini kontrol eder.

```lean
import Mathlib.AlgebraicGeometry.EllipticCurve.Affine.Basic

/-- The curve y^2 = x^3 - 2 over ℚ, with a₆ = -2. -/
def E : WeierstrassCurve ℚ := ⟨0, 0, 0, 0, -2⟩

example : E.toAffine.Equation 3 5 := by
  rw [WeierstrassCurve.Affine.equation_iff]
  simp only [E]
  norm_num
```
:::

::: solution exr:cubc-tangent-17
$(-1, 4)$ noktasında eğim $3x^2/(2y) = 3/8$'dir, bu yüzden teğet $y = 4 + 3(x + 1)/8$'dir. Sonra $x_3 = 9/64 + 2 = 137/64$ ve $y_3 = 4 + \frac 38(137/64 + 1) = 4 + 603/512 = 2651/512$. Kontrol edin: $(2651/512)^2 = 7\,027\,801/262\,144$ ve $(137/64)^3 + 17 = 2\,571\,353/262\,144 + 4\,456\,448/262\,144$, aynı sayı. Yani $2 \cdot (-1, 4) = (137/64, -2651/512)$.
:::

::: solution exr:cubc-flexes-e2
$O$ noktası bir bükümdür ve $y_0 = 0$ olan bir nokta büküm değildir, çünkü düşey teğeti $O$'yu keser. $y_0 \neq 0$ olsun ve $m = f'(x_0)/(2y_0)$ alalım. O zaman $g(x) = f(x) - (y_0 + m(x - x_0))^2$ için $g(x_0) = g'(x_0) = 0$ ve $g''(x_0) = f''(x_0) - 2m^2$. Yani nokta ancak ve ancak $2f(x_0)f''(x_0) = f'(x_0)^2$ ise bükümdür. $f = x^3 + 1$ için bu $12x(x^3 + 1) = 9x^4$ olur, yani $3x(x^3 + 4) = 0$. $x = 0$ kökü $(0, 1)$ ve $(0, -1)$ noktalarını verir. $x^3 = -4$ denkleminin üç kökü $y^2 = -3$ verir, yani $y = \pm\sqrt{-3}$, altı nokta. $O$ ile birlikte dokuz büküm vardır. Rasyonel olanlar $O$, $(0, 1)$ ve $(0, -1)$'dir.
:::

::: solution exr:cubc-node-param
$f = y^2 - x^3 - x^2$ için tekil bir noktada $y = 0$, $x^2(x + 1) = 0$ ve $x(3x + 2) = 0$ olur, bu yüzden nokta $(0, 0)$'dır. Orada $f_2 = y^2 - x^2 = (y - x)(y + x)$ ve $2 \neq 0$ olduğundan çarpanlar orantılı değildir: teğetleri $y = \pm x$ olan bir düğüm. $(t^2 - 1, t^3 - t)$ noktası eğri üzerindedir, çünkü $(t^3 - t)^2 = (t^2 - 1)^2t^2$. Eğri üzerinde $(x, y) \neq (0, 0)$ için $x \neq 0$ ve $t = y/x$ için $t^2 = x + 1$, bu yüzden $x = t^2 - 1$ ve $y = t^3 - t$. $t = \pm 1$ değerleri $(0, 0)$ noktasını verir ve diğer her $t$, noktası tarafından $y/x$ olarak belirlenir.
:::

::: solution exr:cubc-pq-count
$\mathbb{F}_q^3$ içindeki sıfır olmayan vektörlerin sayısı $q^3 - 1$'dir ve her nokta, bunlardan birinin $q - 1$ sıfır olmayan katından oluşan kümedir. Yani $(q^3 - 1)/(q - 1) = q^2 + q + 1$ nokta vardır. Bir doğru, bir çarpan farkıyla sıfır olmayan bir $(a, b, c)$ ile verilir, bu yüzden doğru sayısı da aynıdır. Bir doğru 2 boyutlu bir alt uzaydır ve $q^2 - 1$ sıfır olmayan vektörü vardır, bu yüzden $(q^2 - 1)/(q - 1) = q + 1$ noktası vardır. Dual olarak her noktadan $q + 1$ doğru geçer.
:::

::: solution exr:cubc-e4-multiples
$3P = (-1, -1)$ olmak üzere $P + 3P$ için eğim $(-1 - 0)/(-1 - 0) = 1$'dir, bu yüzden $x_3 = 1 - 0 + 1 = 2$ ve $y_3 = 0 + 1 \cdot 2 = 2$. $(x, y) \mapsto (x, -y - 1)$ yansıması $4P = (2, -3)$ verir. Kontrol edin: $9 - 3 = 6 = 8 - 2$. $P + 4P$ için eğim $-3/2$'dir, bu yüzden $x_3 = 9/4 - 2 = 1/4$ ve $y_3 = (-3/2)(1/4) = -3/8$. Yani $5P = (1/4, 3/8 - 1) = (1/4, -5/8)$. $2P + 2P$ için $(1, 0)$ noktasındaki teğetin eğimi $(3x^2 - 1)/(2y + 1) = 2$'dir ve $(2, 2)$ elde edilir, yine $4P = (2, -3)$.
:::

::: solution exr:cubc-chord-sequence
Paketin `Multiples` fonksiyonunu $(-2, 3)$ noktası ve $n = 10$ ile çağırın. Birinci koordinatlar $-2$, $8$, $19/25$, $752/529$, $174598/32761$, $-4471631/3027600$, $12870778678/76545001$, $-3705032916448/1556248765009$, $15080161077203059/1146705139411225$ ve son olarak şudur:

$$ x(10P) = 2621479238320017368/21550466484219504001 . $$

Paydaların basamak sayıları 1, 1, 2, 3, 5, 7, 8, 13, 16, 20'dir. Büyüme yaklaşık olarak ikinci derecedendir ve paydalar karelerdir. Bölüm 4, ikisini de bir noktanın yüksekliğiyle açıklar. `TestChordSequence` testi bu basamakları ve $x(10P)$ değerini kontrol eder.
:::

::: solution exr:cubc-singular-test-proof
$X^iY^jZ^k$ tek terimlisi için $X$'e göre türev alıp sonra $Z = 1$ koymak $ix^{i - 1}y^j$ verir, bu da $x^iy^j$ teriminin $x$'e göre türevidir. Doğrusallıkla $F_X(x, y, 1) = f_x(x, y)$ ve aynı biçimde $F_Y(x, y, 1) = f_y(x, y)$. Ayrıca $F(a, b, 1) = f(a, b)$. @lem:cubc-taylor içindeki Euler özdeşliği $p = (a, b, 1)$ noktasında $aF_X(p) + bF_Y(p) + F_Z(p) = d\,F(p)$ verir. Yani $(a, b)$ noktasında $f = f_x = f_y = 0$ ise $F_Z(p) = 0$ olur ve karşıtı açıktır. Tekil olmayan bir noktada $F_Z(p) = -aF_X(p) - bF_Y(p)$, bu yüzden teğet $f_x(a, b)(X - aZ) + f_y(a, b)(Y - bZ) = 0$'dır.
:::

::: solution exr:cubc-rational-third-proof
$p \in K^3$ için $P = [p]$ olsun. $P \neq Q$ ise $q \in K^3$ için $Q = [q]$ alın. $P = Q$ ise $p$ ile orantılı olmayan ve $\nabla F(p) \cdot q = 0$ sağlayan bir $q \in K^3$ alın. Bu mümkündür, çünkü $\nabla F(p) \in K^3$ sıfır değildir. O zaman $G(s, t) = F(sp + tq)$ polinomunun katsayıları $K$ içindedir ve @lem:cubc-no-line gereğince sıfır olmayan bir kübik formdur. $P \neq Q$ ise $G = st\,(\alpha s + \beta t)$; $P = Q$ ise $G = t^2(\alpha s + \beta t)$. Bölmek katsayıları $K$ içinde tutar, bu yüzden $\alpha, \beta \in K$ ve ikisi birden 0 değildir. Kalan çarpan $[s : t] = [\beta : -\alpha]$ noktasında sıfırlanır, bu yüzden $P * Q = [\beta p - \alpha q]$ noktasının koordinatları $K$ içindedir. Bir Weierstrass kübiği için $O = [0 : 1 : 0]$ noktasının koordinatları $K$ içindedir, bu yüzden $P + Q = O * (P * Q)$ noktasınınki de öyledir.
:::

::: solution exr:cubc-weierstrass-smooth-proof
$O$ noktası tekil değildir (@ex:cubc-o-flex). $h = y^2 - f(x)$ ile @thm:cubc-singular-test gereğince bir $(a, b)$ noktası ancak ve ancak $2b = 0$, $f(a) = b^2$ ve $f'(a) = 0$ ise tekildir. $2 \neq 0$ olduğundan bu, $b = 0$ ve $a$'nın $f$'nin katlı kökü olması demektir (@thm:sepn-multiple-root); bu durum ancak ve ancak $\Delta(f) \neq 0$ ise dışlanır.

Şimdi tek sayı olan $p$ için $\mathbb{F}_p$ üzerindeki $f$ polinomunun katlı bir $\alpha$ köküne sahip olduğunu varsayalım. $f = (x - \alpha)^3$ ve $p \neq 3$ ise $-3\alpha \in \mathbb{F}_p$ olduğundan $\alpha \in \mathbb{F}_p$ bulunur. $p = 3$ için $\alpha^3 = c \in \mathbb{F}_3$ ve $c^3 = c$, bu yüzden küp alma birebir olduğundan $\alpha = c$. Aksi halde $\beta \neq \alpha$ için $f = (x - \alpha)^2(x - \beta)$ olur ve $\mathbb{F}_p[x]$ içinde Öklid algoritmasıyla hesaplanan $\gcd(f, f') = x - \alpha$ olduğundan $\alpha \in \mathbb{F}_p$.
:::

::: solution exr:cubc-bezout-conic-param
$B(u, v) = u^{\mathsf T}Sv$ olsun, böylece $G(u + v) = G(u) + 2B(u, v) + G(v)$.

1. $G = 0$ bir $U$ düzleminde ise $2 \neq 0$ olduğundan $U$ üzerinde $B = 0$ olur. O zaman $S$, $U$'yu $U$'ya ortogonal vektörlerin oluşturduğu 1 boyutlu alt uzayın içine gönderir, bu da $S$'nin tersinir olmasıyla çelişir.
2. $a = G(v)$ ve $b = -2B(p_0, v)$ alın. O zaman $G(ap_0 + bv) = 2abB(p_0, v) + b^2G(v) = b\,(2aB(p_0, v) + bG(v)) = b\,(2G(v)B(p_0, v) - 2B(p_0, v)G(v)) = 0$. $b \neq 0$ ise $v \notin Kp_0$ olduğundan $\varphi \neq 0$. $b = 0$ ve $G(v) = 0$ ise $[p_0]$ ve $[v]$ noktalarından geçen doğru $Q$ içinde kalırdı, bu da madde 1 ile çelişir.
3. $[\varphi(v)] = [p_0]$ ancak ve ancak $B(p_0, v) = 0$ ise olur ve bu, $p_0 \notin W$ ve $Sp_0 \neq 0$ olduğundan $W$'nin tek bir $[v]$ noktasında gerçekleşir. $Q$'nun $[p_0]$'dan farklı bir $R$ noktası, $[p_0]$'dan geçen tek bir doğru üzerindedir ve bu doğru $W$'yi tek bir $[v]$ noktasında keser. O doğru üzerinde $b\,(2aB(p_0, v) + bG(v))$ ifadesinin iki kökü $[p_0]$ ve $[\varphi(v)]$'dir, bu yüzden $[\varphi(v)] = R$. $[p_0]$'dan geçen farklı doğrular yalnızca $[p_0]$'da kesişir, bu yüzden o noktadan başka farklı $[v]$ noktaları farklı görüntüler verir ve dönüşüm birebir örtendir.
:::

::: solution exr:cubc-nine-flexes
1. $Y = 0$ üzerinde $F(t, 0, s) = a\,st^2 + et^3$, bu yüzden $I_R(C, T) \geq 3$ ancak ve ancak $a = 0$ ise olur. $H$ için $F = YZ^2 + (aX^2 + bXY + cY^2)Z + F_3(X, Y)$ yazın. $(0, 0, 1)$ noktasında ikinci türevler $F_{XX} = 2a$, $F_{XY} = b$, $F_{YY} = 2c$, $F_{XZ} = 0$, $F_{YZ} = 2$ ve $F_{ZZ} = 0$'dır; bu yüzden şu eşitlik elde edilir:
$$ H(R) = \det\begin{pmatrix} 2a & b & 0 \\ b & 2c & 2 \\ 0 & 2 & 0 \end{pmatrix} = -8a . $$
2. Polinomlar için zincir kuralı $\operatorname{Hess}(F \circ A)(v) = A^{\mathsf T}\operatorname{Hess}(F)(Av)A$ verir ve determinant almak formülü verir. Koordinat değişimi bükümleri korur ve $C$'nin herhangi bir noktasını, teğeti $Y = 0$ olacak biçimde $[0 : 0 : 1]$ noktasına taşır, bu da madde 1'deki biçimdir. Yani $R$ ancak ve ancak $H(R) = 0$ ise bükümdür.
3. Madde 1'deki orijinin yakınında $f_y = 1$'dir, bu yüzden $C$'nin karmaşık noktaları bir kuvvet serisinin $y = \phi(x)$ grafiğini oluşturur ve bir nokta ancak ve ancak orada $\phi'' = 0$ ise bükümdür. Her nokta büküm olsaydı $\phi$ doğrusal olurdu ve $C$ içinde bir doğru bulunurdu, bu da @lem:cubc-no-line ile çelişir. Yani $H$, $C$'nin tamamında sıfırlanmaz ve aynı lemma gereğince $F$ indirgenemezdir. Bézout teoremine göre $C$ ve $H = 0$ katlılıklarıyla sayıldığında 9 noktada kesişir, bu yüzden $C$'nin en çok 9 bükümü vardır. $y^2 = x^3 + 1$ eğrisinin tam dokuz bükümü vardır (@exr:cubc-flexes-e2).
:::

::: solution exr:cubc-newton
1. Üç gerçek kök: $y^2 = x^3 - x$ gibi bir oval ve sınırsız bir dal. Bir gerçek kök: $y^2 = x^3 + 1$ gibi tek dal. Basit bir $\gamma$ kökünün üstünde çift katlı bir $\alpha$ kökü: $(\alpha, 0)$ noktasında kendini kesen bir ilmek, $y^2 = x^3 + x^2$ gibi. Basit bir kökün altında çift katlı bir $\alpha$ kökü: yalıtılmış bir $(\alpha, 0)$ noktası ve bir dal, $y^2 = x^2(x - 1)$ gibi. Üç katlı kök: $y^2 = (x - \alpha)^3$ sivri noktası. Bunlar Newton'un beş ıraksak parabolüdür: ovalli, saf, düğümlü, noktalı ve sivri noktalı.
2. İlk ikisi tekil olmayan eğrilerdir (@prop:cubc-weierstrass-smooth), son üçü $(\alpha, 0)$ noktasında tekildir. Düğümlüde gerçek teğetli bir düğüm vardır. Noktalıda $u = x - \alpha$ ve $k = \gamma - \alpha > 0$ ile $f_2 = y^2 + ku^2$ olur: iki karmaşık teğetli bir düğüm. Sivri noktalıda $f_2 = y^2$ olur, bir sivri nokta.
:::

::: solution exr:cubc-fermat-tangent
1. Teğetin eğimi $\lambda = 3x^2/(2y)$'dir ve @sec:cubc-chord-tangent gereğince $x' = \lambda^2 - 2x$. $y^2 = x^3 + c$ kullanılırsa $x' = (9x^4 - 8xy^2)/(4y^2) = (9x^4 - 8x^4 - 8cx)/(4y^2) = (x^4 - 8cx)/(4y^2)$.
2. $(3, 5)$ için: $x' = (81 + 48)/100 = 129/100$. $(129/100, 383/1000)$ için: $x^4 + 16x = 276\,922\,881/10^8 + 2064/100 = 2\,340\,922\,881/10^8$ ve $4y^2 = 586\,756/10^6$, bu yüzden $x' = 2\,340\,922\,881/58\,675\,600$.
3. $v(x^3) = -6k < 1 = v(-2)$ olduğundan $v(y^2) = v(x^3 - 2) = -6k$ ve $v(y) = -3k$. Pay için $v(x^4) = -8k < 4 - 2k = v(16x)$ olduğundan $v(x^4 + 16x) = -8k$. Paydada $v(4y^2) = 2 - 6k$. Yani $v(x') = -8k - 2 + 6k = -2k - 2$. $k = 1$ ile $x = 129/100$'den başlarsak üsler $-2, -4, -6, \ldots$ olur, hepsi farklıdır, bu yüzden noktalar hep farklıdır. Her birinde $y \neq 0$ olduğundan teğet yeniden alınabilir ve $y^2 = x^3 - 2$ eğrisinin sonsuz sayıda rasyonel noktası vardır.
:::
