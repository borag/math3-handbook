---
title: Çözümler
source: content/N10-dynamical-systems/09-horseshoe/solutions.md
source_hash: "8251d266"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hors-horseshoe
1. $(\frac14, \frac12) \in V_0$ olduğundan $f(\frac14, \frac12) = (\frac34, \frac16)$ olur. $(\frac56, \frac13) \in V_1$ olduğundan $f(\frac56, \frac13) = (3 - \frac52, 1 - \frac19) = (\frac12, \frac89)$ olur. $(\frac14, \frac12)$ noktasının $S$ içinde ters görüntüsü yoktur, çünkü $\frac12$ ne $[0, \frac13]$ içinde ne de $[\frac23, 1]$ içinde yer alır.
2. $T(\frac14) = \frac34$ ve $T(\frac34) = \frac34$ olduğundan $\frac14$'ün yörüngesi $[0, \frac13] \cup [\frac23, 1]$ içinde kalır ve $\frac14 \in C$ olur. Dolayısıyla $(\frac14, \frac14) \in \Lambda$ iken $(\frac14, \frac12)$ ve $(\frac12, \frac14)$, $\Lambda$ içinde değildir, çünkü $\frac12 \notin C$.
3. Koşullar $x \in C_2$ ve $y \in C_1$ olduğundan alan $\frac49 \cdot \frac23 = \frac{8}{27}$ olur.
:::

::: answer chk:hors-coding
1. $(\frac34, \frac34)$ sabit noktası her zaman $V_1$ içinde yer alır, bu yüzden kodu $\ldots 111 \ldots$ olur. $(\frac{3}{10}, \frac{9}{10})$ noktası $V_0$ içinde, görüntüsü $(\frac{9}{10}, \frac{3}{10})$ ise $V_1$ içinde yer alır. Bu yüzden kodu $\ldots 0101 \ldots$ olur ve $s_0 = 0$, $s_1 = 1$ olur.
2. Kod $001$ bloğunu tekrarlar, bu yüzden $s_0 s_1 = 00$ ve $s_{-2} s_{-1} = s_1 s_2 = 01$ olur. Kare sol sütunda ve üst satırdadır; gerçekten de $\frac{3}{28} < \frac19$ ve $\frac{27}{28} > \frac89$.
3. $\Lambda$, sayılamaz bir küme olan $\Sigma_2^{\mathbb{Z}}$ ile homeomorftur. Periyodik noktalar ise sayılabilirdir: her $n$ için periyodu $n$ olan $2^n$ nokta vardır.
:::

::: answer chk:hors-hyperbolic-sets
1. $(0, 0)$ noktasında türev, elemanları $3$ ve $\frac13$ olan köşegen matristir. $E^s$ olarak $y$-eksenini, $E^u$ olarak $x$-eksenini alın; $C = 1$ ve $\lambda = \frac13$ olur.
2. Hayır. Türev her noktada elemanları $2$ ve $1$ olan köşegen matristir. $e_2 = (0, 1)$ vektörü her $Df^n$ tarafından sabit tutulur, bu yüzden 2. ve 3. koşullar onun için sağlanmaz. @thm:hors-hyperbolic teoreminin 1. maddesi $e_2$'yi hem $E^s_p$ hem de $E^u_p$ içine koyardı, dolayısıyla böyle bir ayrışım yoktur.
3. $A(2, 1) = (5, 3)$ ve $A(1, 1) = (3, 2)$ olur. Doğrusal bir dönüşüm, iki vektörün gerdiği koniyi, bu vektörlerin görüntülerinin gerdiği koninin üzerine gönderir.
:::

::: answer chk:hors-properties
1. $[p, q] = (x_p, y_q) = (0, \frac{2}{27})$ ve $[q, p] = (\frac{1}{27}, 0)$ olur. $3$ tabanında $\frac{1}{27} = 0.001$ ve $\frac{2}{27} = 0.002$ sayıları yalnızca $0$ ve $2$ basamaklarını kullanır, bu yüzden $C$ içinde yer alırlar ve her iki nokta da $C \times C = \Lambda$ içinde yer alır. Ayrıca $\lVert p - q \rVert = \frac{2}{27} < \frac13$ olur.
2. $s_0, \ldots, s_5$ sembolleri $x$'in $C_6$ kümesinin uzunluğu $3^{-6}$ olan hangi aralığında olduğunu, $s_{-1}, \ldots, s_{-5}$ sembolleri de $y$'nin $C_5$ kümesinin uzunluğu $3^{-5}$ olan hangi aralığında olduğunu belirler. Böylece $\lVert p - q \rVert \le 3^{-5}$ olur. $f^6(p)$ ve $f^6(q)$ noktaları, birinci koordinatları en az $\frac13$ farklı olan $V_0$ ve $V_1$ şeritlerinde bulunur.
3. $c < 1$ olan her $c$ olur; çünkü $d(s, t) \le c < 1$ ise $h$ birim dönüşüm olmak üzere zaten $d(h(s), h(t)) < 1$ olur.
:::

::: answer chk:hors-henon
1. $H(1, 1) = (1 - 2 + 1, \frac12) = (0, \frac12)$ ve $L(0, \frac12) = (0, 2)$ olur. Ayrıca $L(1, 1) = (2, 4)$ ve $F(2, 4) = (2 - 4 + 2, 2) = (0, 2)$ olur.
2. $\beta = 1.3$ ve eşik $\frac14 (5 + 2\sqrt5)\, 1.69 = 4.00198$ olur. $a = 6$ için $R = (1.3 + \sqrt{25.69})/2 = 3.18427$ ve $m = \sqrt{6 - 1.3 \cdot 3.18427} = 1.36399$ olur.
3. $a = 4$ için $R = 2.75297$ ve $m = 0.64895 < 0.65 = \beta/2$ olur. Böylece $\theta = \beta/(2m) > 1$ olur ve $T_s$ bir büzülme dönüşümü olmak zorunda değildir.
:::

::: answer chk:hors-smale-birkhoff
1. $D_0 = \{ \lvert x \rvert \le 0.2/27 \}$, yaklaşık $\lvert x \rvert \le 0.0074$, ve $D_1 = \{ x \in [0.0889, 0.1333] \}$ olur; ikisinde de $y \in [-0.2, 1.2]$ alınır. O zaman $F(D_0) = [-0.2, 0.2] \times [-0.0074, 0.0444]$ ve $F(D_1) = [-0.2, 0.2] \times [0.9778, 1.1333]$ olur.
2. $27x = x$ ve $y/27 = y$ denklemleri $(0, 0)$ noktasını, yani eyer noktası $p$'nin kendisini verir.
3. $2^{-n} \cdot 1.2 \le 0.2$ ifadesi $2^n \ge 6$ demektir, dolayısıyla $n = 3$ olur.
:::

::: answer chk:hors-flows
1. Asal periyodu $7$ olan $2^7 - 2 = 126$ nokta vardır ve bunlar $18$ kapalı yörüngede yer alır. Asal periyodu $8$ olan $2^8 - 2^4 = 240$ nokta vardır ve bunlar $30$ kapalı yörüngede yer alır.
2. Kodları $001$ ve $011$ olan, $(\frac{3}{28}, \frac{27}{28})$ ve $(\frac{3}{13}, \frac{9}{13})$ noktalarından geçen yörüngeler.
3. $1$ ve $-2 \pm i$ için $\rho = 2 > \lambda = 1$ olduğundan önerme uygulanmaz. $2$ ve $-1 \pm i$ için $\rho = 1 < 2 = \lambda$ olduğundan önerme uygulanır.
:::

## Alıştırmalar

::: solution exr:hors-itinerary
1. $p \in V_0$ olduğundan $f(p) = (0.3, 0.26667)$ olur; bu nokta yine $V_0$ içindedir, bu yüzden $f^2(p) = (0.9, 0.08889)$ olur; bu nokta $V_1$ içindedir, bu yüzden $f^3(p) = (0.3, 0.97037)$ olur. $p$ noktası $H_1$ içinde yer alır, bu yüzden $f^{-1}(p) = (1 - \frac{0.1}{3}, 3 - 2.4) = (0.96667, 0.6)$ olur. İkinci koordinatı $0.6$ orta üçte birlik aralıktadır, yani $H_0 \cup H_1$ içinde değildir ve $S$ içinde ters görüntüsü yoktur.
2. $x = 0.1 \in V_0$ ve $y = 0.8 \in H_1$ olduğundan $p$ noktası $10$ etiketli kutudadır. Semboller $s_{-1} = 1$, $s_0 = 0$, $s_1 = 0$, $s_2 = 1$ ve $s_3 = 0$ olur.
3. Birinci koordinatlar $0.1, 0.3, 0.9, 0.3, 0.9, \ldots$ olur ve hepsi $[0, \frac13] \cup [\frac23, 1]$ içinde yer alır. $k = 1$'den itibaren $f^k(p)$ ile $f^{k-1}(\frac{3}{10}, \frac{9}{10})$ noktasının birinci koordinatları aynıdır ve aynı şeritlerde bulunurlar. Bu yüzden ikinci koordinatlarının uzaklığı her adımda üçte birine iner.
:::

::: solution exr:hors-henon-inverse
1. $H(H^{-1}(x, y)) = (1 - a y^2/b^2 + x - 1 + a y^2/b^2, \ b \cdot y/b) = (x, y)$ ve $H^{-1}(H(x, y)) = (bx/b, \ 1 - a x^2 + y - 1 + a b^2 x^2/b^2) = (x, y)$ olur.
2. $L(H(x, y))$ ve $F(L(x, y))$ ikisi de $(a - a^2 x^2 + a y, \ a x)$ değerine eşittir. $L \circ H = F \circ L$ eşitliğini $H^{-1}(z)$ üzerinde uygularsak $L(z) = F(L(H^{-1}(z)))$ olur, bu yüzden $L \circ H^{-1} = F^{-1} \circ L$ olur.
3. $H(0, 0) = (1, 0)$, $H^2(0, 0) = (1 - 1.4, 0.3) = (-0.4, 0.3)$ ve $H^{-1}(0, 0) = (0, -1)$ olur.
:::

::: solution exr:hors-henon-fixed
1. $y = bx$ ve $x = 1 - a x^2 + bx$ denklemleri $a x^2 + (1 - b) x - 1 = 0$ denklemini verir. $a \ne 0$ için gerçek kökleri ancak ve ancak $(1 - b)^2 + 4a \ge 0$ ise vardır. $a = 0$ için $b \ne 1$ olduğunda $1/(1 - b)$ kökü vardır.
2. $x = (-0.7 \pm \sqrt{6.09})/2.8$ olduğundan $x = 0.63135$ ya da $x = -1.13135$ olur. Sabit noktalar $(0.6314, 0.1894)$, yani @ex:hgr-henon örneğindeki $p_+$ noktası, ve $(-1.1314, -0.3394)$ olur.
3. $u = w$ ve $u = a - u^2 + bu$ denklemleri $u^2 + (1 - b) u - a = 0$ denklemini verir. $a = 5$ ve $b = 0.3$ için kökler $u = (-0.7 \pm \sqrt{20.49})/2$, yani $1.91329$ ve $-2.61329$ olur.
:::

::: solution exr:hors-period-two
1. Üst çizgi, $0$ yerinden itibaren tekrar eden bloğu gösterir. $f^2(p) = p$ olan noktalar, kodları $\overline{0}$ ve $\overline{1}$ olan $(0, 0)$ ve $(\frac34, \frac34)$ sabit noktalarıdır. Diğer ikisi, kodları $\overline{01}$ ve $\overline{10}$ olan $(\frac{3}{10}, \frac{9}{10})$ ve $(\frac{9}{10}, \frac{3}{10})$ noktalarıdır.
2. $2^4 = 16$ nokta. Periyodu $1$ ya da $2$ olanlar 1. maddedeki $4$ noktadır, bu yüzden $12$ noktanın asal periyodu $4$ olur ve bunlar $0001$, $0011$ ve $0111$ bloklarıyla $3$ yörüngede yer alır.
3. $x$, $T_1(T_0(T_0(T_0(x)))) = 3 - 81x = x$ denklemini çözer, bu yüzden $x = \frac{3}{82}$ olur. $y$ ise $T_0(T_0(T_0(T_1(y)))) = 81 - 81y = y$ denklemini çözer, bu yüzden $y = \frac{81}{82}$ olur. Yörünge $(\frac{3}{82}, \frac{81}{82}) \mapsto (\frac{9}{82}, \frac{27}{82}) \mapsto (\frac{27}{82}, \frac{9}{82}) \mapsto (\frac{81}{82}, \frac{3}{82}) \mapsto (\frac{3}{82}, \frac{81}{82})$ olur.
:::

::: solution exr:hors-linear-dimension
1. Birinci koordinat $[0, \frac14]$ üzerinde $x \mapsto 4x$, $[\frac34, 1]$ üzerinde $x \mapsto 4 - 4x$ kuralını izler. $f^{-1}$ altında ikinci koordinat $[0, \frac15]$ üzerinde $y \mapsto 5y$, $[\frac45, 1]$ üzerinde $y \mapsto 5 - 5y$ kuralını izler. @prop:hors-product-cantor önermesinin ispatı, $C$ yerine $C'$ ve $C''$ alınarak aynen geçerlidir.
2. $\log 2 / \log 4 = 0.5$ ve $\log 2 / \log 5 = 0.43068$ olur; toplamları $0.93068$'dir.
3. @lem:hors-tent-itinerary lemmasının ve @thm:hors-horseshoe-conjugacy teoreminin ispatları yalnızca şunu kullanır: her kol, kendi şeridini $[0, 1]$ üzerine, eğiminin mutlak değeri $1$'den büyük olan afin bir dönüşümle götürür; bu, @exr:hors-two-branches alıştırmasındaki gibidir.
:::

::: solution exr:hors-cat-cones
1. $A = \begin{pmatrix} F_3 & F_2 \\ F_2 & F_1 \end{pmatrix}$ olur ve $A^{n+1} = A^n A$ matrisinin birinci satırı $(2F_{2n+1} + F_{2n}, F_{2n+1} + F_{2n}) = (F_{2n+3}, F_{2n+2})$, ikinci satırı da aynı biçimde $(F_{2n+2}, F_{2n+1})$ olur. $A^n C$ konisinin kenarları sütunlardır; eğimleri $F_{2n}/F_{2n+1}$ ve $F_{2n-1}/F_{2n}$ olur ve $F_{k-1}/F_k \to S$ olur.
2. $v_1, v_2 \ge 0$ için $\lVert A v \rVert = 3 v_1 + 2 v_2 \ge 2 (v_1 + v_2)$ olur. $v_1 \ge 0 \ge v_2$ için $A^{-1} v = (v_1 - v_2, \ 2 v_2 - v_1)$ vektörünün işaretleri $\ge 0$ ve $\le 0$ olur ve $\lVert A^{-1} v \rVert = 2 v_1 + 3 \lvert v_2 \rvert \ge 2 \lVert v \rVert$ olur.
3. Kadranlar $C^u$ ve $C^s$ konilerinin yerini tutar ve $\mu = 2$ olur. @prop:hors-cones önermesinin ispatı, bu koniler ve 2. maddedeki normla, bu normda $\lambda = \frac12$ olan ayrışımı verir.
:::

::: solution exr:hors-jacobian
1. $DH = \begin{pmatrix} -2ax & 1 \\ b & 0 \end{pmatrix}$ matrisinin determinantı $-b$'dir; $DF = \begin{pmatrix} -2u & b \\ 1 & 0 \end{pmatrix}$ matrisinin determinantı da öyledir.
2. Ayakkabı bağı formülü alanı $1.48139$ verir. $H$ alanları $0.3$ ile çarptığından $H^5(Q)$'nun alanı $1.48139 \cdot 0.3^5 = 0.0036$ olur.
3. $b > 0$ için determinant negatiftir. Türev, küçük bir karenin pozitif sıralı bir kenar çiftini negatif sıralı bir çifte götürür, bu yüzden karenin görüntüsü ters yönde dolaşılır.
:::

::: solution exr:hors-henon-period-two
1. $u_{-1} = u_1$ ile özyineleme $u_1 = a - u_0^2 + b u_1$ ve $u_0 = a - u_1^2 + b u_0$ biçimini alır. Çıkarırsak $(u_1 - u_0)(1 - b) = (u_1 - u_0)(u_1 + u_0)$ olur, dolayısıyla $u_0 \ne u_1$ iken $u_0 + u_1 = 1 - b$ olur. Toplarsak $(1 - b)^2 = 2a - (u_0^2 + u_1^2) = 2a - (1 - b)^2 + 2 u_0 u_1$ olur, yani $u_0 u_1 = (1 - b)^2 - a$ olur. İki farklı gerçek kök ancak ve ancak $(1 - b)^2 - 4((1 - b)^2 - a) > 0$ ise, yani $4a > 3(1 - b)^2$ ise vardır. Tersine, böyle bir çift iki denklemi de sağlar.
2. $u^2 - 0.7u - 4.51 = 0$ denklemi $2.50232$ ve $-1.80232$ değerlerini verir. $u_0 = -1.80232$ ve $u_1 = 2.50232$ ile bu, Kısım 9.5'teki $01$ kodlu yörüngedir.
3. $u^2 - 0.7u - 0.91 = 0$ denklemi $1.36612$ ve $-0.66612$ değerlerini verir; $x = u/a$ ise $0.97580$ ve $-0.47580$ verir. Noktalar $(0.97580, -0.14274)$ ve $(-0.47580, 0.29274)$ olur ve $H$ her birini diğerine götürür.
:::

::: solution exr:hors-henon-expansive
1. $\Lambda_F$ içinde $z \ne z'$ olsun. @thm:hors-henon teoremi gereğince kodları bir $k$ yerinde farklıdır. O zaman $F^k(z)$ ve $F^k(z')$ noktalarının birinci koordinatları $u_k$ ve $u'_k$ zıt işaretlidir ve modülleri en az $m$'dir, bu yüzden $\lVert F^k(z) - F^k(z') \rVert \ge 2m > c$ olur.
2. $a = 5$ için $2m = 2.12394$ ve $a = 10$ için $2m = 4.45336$ olur.
3. $\Lambda_F$'nin bütün noktaları, noktaları maksimum normda birbirinden en çok $2R$ uzakta olan $Q$ içinde yer alır, bu yüzden hiçbir iki görüntü birbirinden $2R$'den fazla uzakta değildir.
:::

::: solution exr:hors-model
1. $2^{-n} \cdot 1.2 \le 0.2$ ifadesi $n = 3$ ve $M = 4$ verir. O zaman $D = [-0.2, 0.2] \times [-0.2, 1.2]$ içinde $D_0 = \{ \lvert x \rvert \le 0.0125 \}$ ve $D_1 = \{ 0.1 \le x \le 0.15 \}$ olur; $F(D_0) = [-0.2, 0.2] \times [-0.0125, 0.075]$ ve $F(D_1) = [-0.2, 0.2] \times [0.975, 1.15]$ olur.
2. $8x - 1 = x$ ve $\frac18 y + 1 = y$ denklemleri $(\frac17, \frac87)$ noktasını verir. Bu noktanın $f$ altındaki yörüngesi $(\frac17, \frac87) \mapsto (\frac27, \frac47) \mapsto (\frac47, \frac27) \mapsto (\frac87, \frac17) \mapsto (\frac17, \frac87)$ olur ve periyodu $4$'tür.
3. $z_0 \in D_0$ ve $z_1 = F(z_0) \in D_1$ ile: $8 \cdot 16 x_0 - 1 = x_0$ denklemi $x_0 = \frac{1}{127}$ verir, $y_0 = \frac18 \cdot \frac{y_0}{16} + 1$ denklemi de $y_0 = \frac{128}{127}$ verir. Böylece $z_0 = (\frac{1}{127}, \frac{128}{127})$ ve $z_1 = (\frac{16}{127}, \frac{8}{127})$ olur.
:::

::: solution exr:hors-compute
1. `Orbit` şunları döndürür:
   $$ \begin{gathered} (-2.74903, -1.70164, 1.27972, 2.85183) \quad \text{kod: } 0011 , \\ (-2.04250, 1.65198, 1.65822, 2.74590) \quad \text{kod: } 0111 , \\ (-2.85366, -2.32300, -1.25241, 2.73458) \quad \text{kod: } 0001 , \end{gathered} $$
   Artıklar $10^{-15}$'ten küçüktür.
2. `Periodic`, her $n \le 12$ için $2^n$ döndürür ve bu değerler $4096$'ya kadar çıkar; $b = -0.3$ için de $n \le 4$ iken $2^n$ döndürür.
3. $n = 1$ için $4$ kodlu $74847$ kutu, $n = 2$ için $16$ kodlu $6433$ kutu ve $n = 3$ için $64$ kodlu $1755$ kutu bulunur; karara bağlanamayan kutu yoktur. $4.0020$ eşiğinin altındaki $a = 4$ için `Orbit`, `ErrSmall` hatasını döndürür.
:::

::: solution exr:hors-lean
```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Tactic.FieldSimp
import Mathlib.Tactic.Ring

/-- Hénon's map `H(x, y) = (1 - a x² + y, b x)`. -/
noncomputable def henon (a b : ℝ) (p : ℝ × ℝ) : ℝ × ℝ :=
  (1 - a * p.1 ^ 2 + p.2, b * p.1)

/-- The candidate inverse `(x, y) ↦ (y / b, x - 1 + a y² / b²)`. -/
noncomputable def henonInv (a b : ℝ) (p : ℝ × ℝ) : ℝ × ℝ :=
  (p.2 / b, p.1 - 1 + a * p.2 ^ 2 / b ^ 2)

theorem henon_henonInv (a b : ℝ) (hb : b ≠ 0) (p : ℝ × ℝ) :
    henon a b (henonInv a b p) = p := by
  obtain ⟨x, y⟩ := p
  simp only [henon, henonInv, Prod.mk.injEq]
  constructor
  · field_simp
    ring
  · field_simp

theorem henonInv_henon (a b : ℝ) (hb : b ≠ 0) (p : ℝ × ℝ) :
    henonInv a b (henon a b p) = p := by
  obtain ⟨x, y⟩ := p
  simp only [henon, henonInv, Prod.mk.injEq]
  constructor
  · field_simp
  · field_simp
    ring
```

Çift, `Prod.mk.injEq` ile iki koordinatına ayrılır. Her koordinatta `field_simp`, `hb` kullanarak $b$ ve $b^2$ paydalarını temizler ve `ring` geriye kalanı kapatır. Dosya Mathlib ile kontrol edilmiştir.
:::

::: solution exr:hors-two-branches
1. $K = \bigcap_n K_n$ olur; burada $K_n$, ilk $n$ yinelemesi $I_0 \cup I_1$ içinde kalan noktaların kümesidir. Her $K_n$ kapalıdır, bu yüzden $K$ kompakttır. Tümevarımla $K_n$, uzunlukları en çok $\kappa^{-n} \lvert I \rvert$ olan $2^n$ aralığın birleşimidir, bu yüzden $K$ hiçbir aralık içermez.
2. @lem:hors-tent-itinerary lemmasının ispatı kelimesi kelimesine çalışır; $T$'nin kolu yerine $g_{w_0}$ kolu, $C_n$ aralıkları yerine de $K_n$ aralıkları alınır.
3. Modelde $X$ ve $Y$ dönüşümleri bu türdendir, bu yüzden $F$-yörüngeleri $D_0 \cup D_1$ içinde kalan noktalar $C_X \times C_Y$ kümesini oluşturur ve kod, @thm:hors-horseshoe-conjugacy teoremindeki gibi bir eşleniklik olur.
:::

::: solution exr:hors-cones
$L_n(p) = Df^{-n}(f^n(p))\, C^s$ olsun. $f^{n+1}(p)$ noktasındaki (S) koşulu $L_{n+1}(p) \subset L_n(p)$ verir. Her $L_n(p)$, $C^s$ içindeki doğruların kapalı bir birleşimidir ve her doğru $\{ v_2 = 1 \}$ ile tek bir noktada kesişir, bu yüzden $E^s_p = \bigcap_n L_n(p)$ bir doğru içerir. $v \in E^s_p$ için $Df^n(p) v \in C^s$ olur ve (S) koşulunu $n$ kez uygulamak $\lvert v_2 \rvert \ge \mu^n \lvert (Df^n(p) v)_2 \rvert$ verir, dolayısıyla $\lVert Df^n(p) v \rVert \le \mu^{-n} \lVert v \rVert$ olur. $E^s_p$ iki bağımsız vektör içerseydi doğrusallık her $w$ için $Df^n(p) w \to 0$ verirdi; özel olarak $e_1 = (1, 0) \in C^u$ için de. Oysa (U) koşulu $\lVert Df^n(p) e_1 \rVert \ge \mu^n$ verir. Son olarak $Df(p) L_n(p) = L_{n-1}(f(p))$ olduğundan $Df(p) E^s_p = E^s_{f(p)}$ olur.
:::

::: solution exr:hors-henon-bound
1. İki yörünge de $Q$ içinde yer alır, bu yüzden $e_k \le 2R$ olur. $\lvert k \rvert \le n$ için $\epsilon_k$ işaretleri aynıdır ve @thm:hors-henon teoreminin ispatındaki gibi $e_k \le (e_{k+1} + \lvert b \rvert e_{k-1})/(2m) \le \theta \max(e_{k-1}, e_{k+1})$ olur.
2. $\Phi$, bir $x$ dizisini $\lvert k \rvert \le n$ için $\Phi(x)_k = \theta \max(x_{k-1}, x_{k+1})$, diğer yerlerde $\Phi(x)_k = 2R$ olacak biçimde gönderen dönüşüm olsun. $\Phi$ sırayı korur, $e \le \Phi(e)$ olur ve $x^0 = 2R$ sabit dizisi için $e \le x^0$ olur. Böylece her $j$ için $e \le \Phi^j(x^0)$ olur. $j$ üzerinden tümevarımla $\Phi^j(x^0)_k = 2R\theta^{\min(j, n + 1 - \lvert k \rvert)}$ olur, bu yüzden $e_k \le 2R \theta^{n + 1 - \lvert k \rvert}$ olur. Özel olarak $e_0 \le 2R\theta^{n+1}$ ve $e_{-1} \le 2R\theta^n$ olur.
3. $h(z_j) \to h(z)$ olan $z_j \in \Lambda_F$ noktaları alalım. Her $n$ için, yeterince büyük $j$ için $z_j$ ile $z$'nin kodları $\lvert k \rvert \le n$ yerlerinde aynıdır ve o zaman $\lVert z_j - z \rVert \le 2R\theta^n$ olur. Böylece $z_j \to z$ olur ve $h^{-1}$ süreklidir. $s_{-n}, \ldots, s_{n-1}$ sembolleri verilen kodlar $\lvert k \rvert \le n - 1$ yerlerinde aynıdır, bu yüzden bu kümenin çapı en çok $2R\theta^{n-1}$ olur. $a = 5$ ve $b = 0.3$ için $2R = 5.957$ ve $\theta = 0.612$ olduğundan bu değer $5.957 \cdot 0.612^{n-1}$ olur.
:::

::: solution exr:hors-hyperbolic-limit
$v, w \in K_n(p)$ vektörlerinin birinci koordinatı $1$ olsun. Farkları $d = (0, d_2)$, $C^s$ içinde yer alır, bu yüzden (S) koşulu $\lVert Df^{-n}(p) d \rVert \ge \mu^n \lvert d_2 \rvert$ verir. Öte yandan $Df^{-n}(p) v$ ve $Df^{-n}(p) w$ vektörleri $C^u$ içinde yer alır ve (U) koşulu, @eq:hors-cone-bound eşitsizliğindeki gibi $\lVert Df^{-n}(p) v \rVert \le \mu^{-n}$ verir; $w$ için de aynısı geçerlidir. Böylece $\lvert d_2 \rvert \le 2\mu^{-2n}$ olur.

$v \in C^u$ ve $v \ne 0$ için $Df^n(f^{-n}(p)) v$ vektörü $K_n(p)$ içinde yer alır, $E^u_p$ de öyledir. Bu yüzden $Df^n(f^{-n}(p)) v$ vektörünün doğrusunun eğimi ile $E^u_p$'nin eğimi arasındaki fark en çok $2\mu^{-2n}$'dir; bu geometrik bir hızdır. $v = e_1$ alın. Sabit bir $n$ için $Df^n(f^{-n}(p)) e_1$ vektörünün $\sigma_n(p)$ eğimi $p$'nin sürekli bir fonksiyonudur, çünkü $f^{-n}$ ve $Df^n$ süreklidir. $\sigma_n$ eğimleri $p$'ye göre düzgün olarak $E^u_p$'nin eğimine yakınsar ve sürekli fonksiyonların düzgün limiti süreklidir.
:::

::: solution exr:hors-smale-source
Smale, @fig:hors-opening ve @fig:hors-nested içindeki gibi bir kareyi ileri ve geri doğru izler. Sonsuza dek kalan noktalar iç içe geçmiş şerit kesişimlerinde yer alır ve her biri ziyaret ettiği şeritlerin dizisiyle adlandırılır; bu da dönüşümü bir kaydırmaya çevirir. Transversal bir homoklinik nokta, yörüngesinin yakınında, ince bir dikdörtgeni bu biçimde kendi üzerinden geçirecek şekilde eşleyen bir yineleme verir; bu, Kısım 9.6'daki gibidir. Böylece bu yinelemenin, üzerinde bir kaydırma olduğu değişmez bir Cantor kümesi vardır ve difeomorfizmanın homoklinik yörüngenin yakınında sonsuz sayıda periyodik noktası vardır [@smale1965].
:::

::: solution exr:hors-henon-source
Hénon'un $(x, y) \mapsto (1 + y - a x^2, b x)$ dönüşümü @eq:hors-henon ile verilen dönüşümdür ve onun $a = 1.4$ ve $b = 0.3$ değerleri @fig:hors-henon-attractor içindekilerdir. Dörtgenin dört kenarını eşleyen bir program, görüntülerinin dörtgenin içinde kaldığını kontrol eder; resmi çizen program da bunu $0.0007$'lik bir payla yapar. Hénon, sabit noktanın çevresindeki küçük bir kutuyu birkaç kez büyüttü. Her ölçekte, kendileri de yeni eğri gruplarına ayrılan birkaç paralel eğri gördü; bu, eğrilerden oluşan bir Cantor kümesinin yapısıdır [@henon1976].
:::
