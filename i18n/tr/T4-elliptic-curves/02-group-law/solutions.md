---
title: Çözümler
source: content/T4-elliptic-curves/02-group-law/solutions.md
source_hash: "d640f81c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:glaw-group
1. Bu iki noktadan geçen $x = 0$ doğrusunun üçüncü noktası $O$'dur, bu yüzden toplam $O * O = O$ olur. 2. $y = x + 1$ doğrusu $P = (2, 3)$, $2P = (0, 1)$ ve $3P = (-1, 0)$ noktalarından geçer. Böylece $P + 2P = O * 3P = -3P$ olur. 3. Nokta kendi yansımasıdır, bu yüzden kendi tersidir ve $O$ değildir.
:::

::: answer chk:glaw-formulas
1. Eğim $\lambda = (0 - 3)/(-1 - 2) = 1$ olur. Sonra $x_3 = 1 - 2 - (-1) = 0$ ve $y_3 = -(1 \cdot (0 - 2) + 3) = -1$ bulunur. Böylece $(2, 3) + (-1, 0) = (0, -1)$ olur. Bu, @fig:glaw-e1-table içindeki tabloda $P + 3P = 4P$ noktasıdır. 2. Burada $-(x, y) = (x, -y - 1)$ olur. Böylece $-(1, 0) = (1, -1)$ ve $-(-1, -1) = (-1, 0)$ bulunur. 3. Mertebesi 2 olan bir nokta kendi tersine eşittir: $y_1 = -y_1 - a_1x_1 - a_3$, yani $2y_1 + a_1x_1 + a_3 = 0$.
:::

::: answer chk:glaw-associativity
1. İki tarafa da $O * {\cdot}$ uygulayın. $A + B = O * (A * B)$ olduğundan sol taraf $(P + Q) + R$, sağ taraf $P + (Q + R)$ olur. 2. $\ell_2$ doğrusu $P + Q$, $R$ ve $X$ noktalarını içerir. $m_3$ doğrusu $P$, $Q + R$ ve $Y$ noktalarını içerir. İspattan sonra $X = Y$ olur ve nokta ikisinin de üzerindedir. 3. Dokuz noktanın hepsi $E$ üzerindedir ve $E$'nin bileşeni olmayan bir doğru, @lem:glaw-line-divides gereğince onu en çok üç noktada keser.
:::

::: answer chk:glaw-weierstrass
1. Denklem $[1, 0, 1, 0, 0]$ olur. Böylece $b_2 = 1 + 0 = 1$, $b_4 = 0 + 1 \cdot 1 = 1$ ve $b_6 = 1 + 0 = 1$ bulunur. 2. Hayır. Diskriminantı $-432 = -16 \cdot 27$ olur ve bu $\mathbb{F}_3$'te 0'dır. Gerçekten de karakteristik 3'te $x^3 + 1 = (x + 1)^3$ olur. 3. $x$'in ağırlığı 2, $y$'nin ağırlığı 3 alınırsa her terimin ağırlığı 6 olur. $a_5$ katsayısı ağırlığı 1 olan bir tek terimle çarpılırdı ve böyle bir tek terim yoktur.
:::

::: answer chk:glaw-j-invariant
1. Denklemde $a = 0$ olduğundan $c_4 = 0$ ve $j = 0$ olur. 2. $[\tfrac12, 0, 0, 0]$ ölçeklemesi, yani $x = x'/4$ ve $y = y'/8$. Bu, $y'^2 = x'^3 + 64$ verir. 3. Gerçek $u$ için $u^6 = (u^3)^2$ sayısı en az 0'dır. $\mathbb{C}$'de her sayının altı tane altıncı kökü vardır.
:::

::: answer chk:glaw-nagell
1. $F$'nin $P = [0 : 1 : 0]$ noktasında $z$'ye göre türevi $d$'dir ve diğer iki türev orada 0'dır. Nokta tekil olmadığından $d \neq 0$ olur. 2. $k = 9$ ile $X = 12 \cdot 9/3 = 36$ ve $Y = 36 \cdot 9 \cdot 1/3 = 108$ olur. Böylece $(2, 1)$ noktası $(36, 108)$ noktasına gider. 3. $Y$'yi $-Y$'ye gönderir ve $X$'i korur. Model üzerinde bu, $P \mapsto -P$ dönüşümüdür.
:::

::: answer chk:glaw-fields
1. Bir tane. Diskriminantı $-432 < 0$ olduğundan $x^3 + 1$ polinomunun tek bir gerçek kökü vardır: $-1$. 2. $P$'nin mertebesi 9 olduğundan $P + 8P = 9P = O$ olur. 3. $x$'in $p$ değerinin her biri en çok iki $y$ değeri verir ve $O$ bir tane ekler.
:::

## Alıştırmalar

::: solution exr:glaw-double-three-five
Burada $\lambda = 27/10$ olur. Sonra $x_3 = \lambda^2 - 2x_1 = 729/100 - 6 = 129/100$ bulunur ve şu elde edilir:
$$ y_3 = -\left( \lambda(x_3 - x_1) + y_1 \right) = -\left( \frac{27}{10} \cdot \left( -\frac{171}{100} \right) + 5 \right) = -\frac{383}{1000} . $$
Böylece $2P = (129/100, -383/1000)$ olur. Eğri üzerinde: $(129/100)^3 - 2 = 146689/10^6 = (383/1000)^2$.
:::

::: solution exr:glaw-37a-inverse
Burada $a_1 = 0$ ve $a_3 = 1$ olduğundan $-(x, y) = (x, -y - 1)$ olur ve $-(2, -3) = (2, 2)$ bulunur. İkisi de $y^2 + y = 6 = x^3 - x$ denklemini sağlar.
:::

::: solution exr:glaw-delta-32a
Denklem $[0, 0, 0, -1, 0]$ olur. Böylece $b_2 = 0$, $b_4 = -2$, $b_6 = 0$ ve $b_8 = -1$ bulunur. Sonra $c_4 = 0 - 24(-2) = 48$, $c_6 = 0$ ve $\Delta = -8(-2)^3 = 64$ olur. Ayrıca $j = 48^3/64 = 110592/64 = 1728$ bulunur. $\Delta = 64 > 0$ olduğundan $x^3 - x$ kübiğinin $-1, 0, 1$ olmak üzere üç gerçek kökü vardır. Bu yüzden $E(\mathbb{R})$ iki bileşenden oluşur: $[-1, 0]$ üzerinde bir oval ve $[1, \infty)$ üzerinde sınırsız bir dal.
:::

::: solution exr:glaw-collinear-sum
$P$, $Q$, $R$ aynı doğru üzerindeyse $R = P * Q$ olur. Bu yüzden $P + Q = O * R = -R$ ve $P + Q + R = O$ bulunur. Tersine, $P + Q + R = O$ ise $R = -(P + Q) = O * (O * (P * Q))$ olur. $O * (O * S) = S$ olduğundan bu, $R = P * Q$ demektir. Özel olarak $P * Q = -(P + Q)$ olur.
:::

::: solution exr:glaw-lean-delta
Simp kümesi `Δ`'yı $a_i$'lere açar ve `norm_num` sonucu hesaplar.

```lean
import Mathlib.AlgebraicGeometry.EllipticCurve.Weierstrass

/-- The curve y^2 = x^3 - x over the rationals. -/
def E32 : WeierstrassCurve ℚ := { a₁ := 0, a₂ := 0, a₃ := 0, a₄ := -1, a₆ := 0 }

example : E32.Δ = 64 := by
  norm_num [E32, WeierstrassCurve.Δ, WeierstrassCurve.b₂, WeierstrassCurve.b₄,
    WeierstrassCurve.b₆, WeierstrassCurve.b₈]
```
:::

::: solution exr:glaw-37a-multiples
Burada $a_3 = 1$, $a_4 = -1$ ve diğer katsayılar 0'dır. $4P = 3P + P$ için $(-1, -1)$ ve $(0, 0)$ noktalarından geçen kiriş $y = x$ olur. Burada $\lambda = 1$ ve $\nu = 0$ bulunur. Böylece $x_3 = 1 + 1 - 0 = 2$ ve $y_3 = -2 - 0 - 1 = -3$ olur ve $4P = (2, -3)$ bulunur. $5P$ için $(2, -3)$ ve $(0, 0)$ noktalarından geçen kiriş $y = -\tfrac32 x$ olur. Böylece $x_3 = \tfrac94 - 2 = \tfrac14$ ve $y_3 = \tfrac32 \cdot \tfrac14 - 1 = -\tfrac58$ olur ve $5P = (\tfrac14, -\tfrac58)$ bulunur. $6P$ için $(\tfrac14, -\tfrac58)$ ve $(0, 0)$ noktalarından geçen kiriş $y = -\tfrac52 x$ olur. Böylece $x_3 = \tfrac{25}{4} - \tfrac14 = 6$ ve $y_3 = \tfrac52 \cdot 6 - 1 = 14$ olur ve $6P = (6, 14)$ bulunur.
:::

::: solution exr:glaw-xy-weierstrass
Burada $b_2 = 1$, $b_4 = 0$, $b_6 = -4$ ve $b_8 = -1$ olur ve $\eta = 2y + x$ ile eğri $\eta^2 = 4x^3 + x^2 - 4$ olur. Sonra $c_4 = 1$ ve $c_6 = 863$ bulunur ve $x = (X - 3)/36$, $\eta = Y/108$ dönüşümüyle şu elde edilir:
$$ Y^2 = X^3 - 27X - 46602 . $$
İlk denklemin diskriminantı $\Delta = -1 \cdot (-1) - 27 \cdot 16 = -431$ ve $j = c_4^3/\Delta = -1/431$ olur. Yeni denklem için $-16(4 \cdot (-27)^3 + 27 \cdot 46602^2) = -938193186816 = 6^{12} \cdot (-431)$ bulunur. Dönüşümde $u = 1/6$ olduğundan bu, @prop:glaw-delta-scale önermesinin söylediği gibi $u^{-12}\Delta$ olur.
:::

::: solution exr:glaw-j-zero-f7
@alg:glaw-short-form gereğince her eğri kısa biçime getirilebilir ve $j = 0$ olması $a = 0$ ve $b \neq 0$ demektir. Kısa biçimler arasındaki bir dönüşüm bir ölçeklemedir ve $\mathbb{F}_7^\times$'te $u^6 = 1$ olduğundan $b' = u^{-6}b = b$ olur. Böylece $y^2 = x^3 + b$ biçimindeki altı eğrinin hiçbir ikisi izomorf değildir. Nokta sayıları 12, 9, 13, 3, 7 ve 4'tür.
:::

::: solution exr:glaw-order-f5
Katlar @sec:glaw-fields kısmında listelenmiştir: $P = (0, 1)$, $2P = (4, 2)$, $3P = (2, 1)$, $4P = (3, 4)$, $5P = (3, 1)$, $6P = (2, 4)$, $7P = (4, 3)$, $8P = (0, 4)$ ve $9P = O$. $(2, 1) = 3P$ noktasının mertebesi $9/\gcd(3, 9) = 3$, $(3, 4) = 4P$ noktasının mertebesi $9/\gcd(4, 9) = 9$ olur.
:::

::: solution exr:glaw-flex-order-three
@exr:glaw-collinear-sum gereğince $P * P = -2P$ olur. $P$ noktası ancak ve ancak $P$'deki teğet $E$'yi yalnızca $P$'de kesiyorsa, yani $P * P = P$ ise bir bükümdür. Bu, $-2P = P$ yani $3P = O$ demektir. $y^2 = x^3 + 1$ eğrisinde, @prop:glaw-e1-z6 içindeki $\mathbb{Z}/6\mathbb{Z}$ grubunda mertebesi 3 olan noktalar $2P = (0, 1)$ ve $4P = (0, -1)$ noktalarıdır. Oradaki teğet $y = \pm 1$ olur ve eğriyi $x^3 = 0$ olduğu yerde, üç kez keser. $O$ noktası her zaman bir bükümdür, bu yüzden rasyonel bükümler $O$, $(0, 1)$ ve $(0, -1)$ olur.
:::

::: solution exr:glaw-sum-cubes-26
$k = 26$ ile $(3, -1)$ noktası, $Y^2 = X^3 - 292032$ üzerinde $X = 12 \cdot 26/2 = 156$ ve $Y = 36 \cdot 26 \cdot 4/2 = 1872$ noktasına gider. Oradaki teğetin eğimi $39/2$ olur, bu yüzden $2P = (273/4, -1287/8)$ bulunur. Ters dönüşüm şunu verir:
$$ u = \frac{936 - 1287/8}{6 \cdot 273/4} = \frac{53}{28} , \qquad v = \frac{936 + 1287/8}{6 \cdot 273/4} = \frac{75}{28} . $$
Gerçekten de $53^3 + 75^3 = 148877 + 421875 = 570752 = 26 \cdot 28^3$. Böylece $26 = (53/28)^3 + (75/28)^3$ olur.
:::

::: solution exr:glaw-assoc-thousand
`examples/T4/ellcurve/ellcurve_test.go` içindeki `TestAssociativityThousand` testi bunu sabit bir tohumla yapar. 1000 üçlünün hepsi testi geçer. En büyük toplam olan $30P$'nin $x$ koordinatının kesir çizgisinin üstünde 528, altında 526 basamağı vardır. Test yasayı değil, kodu test eder (@pit:glaw-assoc-numbers).
:::

::: solution exr:glaw-cayley-bacharach-distinct
(a) $L = 0$ doğrusu noktalardan dördünü içerseydi $F_1$ ve $F_2$ onun dört noktasında sıfır olurdu. $d = 3$ ile @lem:glaw-line-divides gereğince $L$ ikisini de bölerdi ve bu ortak bir çarpan olurdu.

(b) $Q$, noktalardan yedisinden geçen bir konik olsun. $Q$, $K$ üzerinde iki doğrunun çarpımıysa bu doğrulardan biri noktalardan dördünü içerir ve bu (a) ile çelişir. $\bar K$ üzerinde iki eşlenik doğru en çok bir $K$-noktasını paylaşır. Bu yüzden $Q$, $\bar K$ üzerinde indirgenemezdir ve $2 \neq 0$ olduğundan simetrik matrisi tersinirdir. $\bar K$ üzerinde @prop:cubc-bezout-conic, ortak bileşeni olmayan bir kübikle en çok altı noktada kesiştiğini gösterir. Böylece $Q$, $F_1$ ve $F_2$'yi böler ve bu ortak bir çarpandır.

(c) $F_1$ ve $F_2$'nin ortak çarpanı olmadığından birbirinin katı değildir. (a) ve (b) ile, dokuz noktanın her sıralaması için @thm:glaw-cayley-bacharach teoreminin varsayımları sağlanır.
:::

::: solution exr:glaw-delta-scale
(a) Kaydırma, sonra kayma, sonra ölçekleme bileşke olarak $x = u^2x' + r$, $y = u^3y' + su^2x' + t$ verir.

(b) Ölçeklemede @eq:glaw-change-a eşitliği $a_i' = u^{-i}a_i$ verir ve $b_i$'nin ağırlığı $i$ olduğundan $b_i' = u^{-i}b_i$ olur. Kaymada doğrudan açılım $b_i' = b_i$ verir. Kaydırmada $b_2' = b_2 + 12r$, $b_4' = b_4 + rb_2 + 6r^2$, $b_6' = b_6 + 2rb_4 + r^2b_2 + 4r^3$ ve $b_8' = b_8 + 3rb_6 + 3r^2b_4 + r^3b_2 + 3r^4$ olur.

(c) Ölçekleme, ağırlıklarına göre $c_4$, $c_6$ ve $\Delta$'yı sırasıyla $u^{-4}$, $u^{-6}$ ve $u^{-12}$ ile çarpar. Kayma hiçbir şeyi değiştirmez. Kaydırma için $c_4 = b_2^2 - 24b_4$ ifadesinde yerine koyun:
$$ (b_2 + 12r)^2 - 24(b_4 + rb_2 + 6r^2) = b_2^2 - 24b_4 . $$
Aynı yerine koyma $c_6$'da ve @eq:glaw-delta içinde $c_6' = c_6$ ve $\Delta' = \Delta$ verir. Bunlar tam sayı katsayılı özdeşliklerdir, bu yüzden her cisimde geçerlidir.
:::

::: solution exr:glaw-j-classifies
Eşit j-değişmezleri, @thm:glaw-j-classifies ispatındaki gibi $a^3b'^2 = a'^3b^2$ verir. $K$ cebirsel kapalı olduğundan $u^4 = a/a'$ olacak şekilde bir $u$ vardır. Sonra şu eşitlik sağlanır:
$$ (u^6)^2 = u^{12} = \frac{a^3}{a'^3} = \frac{b^2}{b'^2} , $$
yani $u^6 = \pm b/b'$ bulunur. İşaret $-$ ise $u$ yerine $iu$ alın; burada $i^2 = -1$ olur. Bu, $u^4$'ü korur ve $u^6$'nın işaretini değiştirir. Şimdi $a' = u^{-4}a$ ve $b' = u^{-6}b$ olur, bu yüzden $[u, 0, 0, 0]$ ölçeklemesi, @eq:glaw-short-scaling gereğince birinci eğriyi ikinciye götürür.

$\mathbb{Q}$ üzerinde $y^2 = x^3 + x + 1$ ve $y^2 = x^3 + 4x + 8$ eğrilerini alın. İkisinde de $4a^3/(4a^3 + 27b^2) = 4/31$ olur, yani $j$ aynıdır. $\mathbb{Q}$ üzerinde bir izomorfizma, $u^4 = 1/4$ ve $u^6 = 1/8$ olan bir ölçekleme olurdu. Bu yüzden $u^2 = \tfrac12$ olurdu. Hiçbir rasyonel sayının karesi $\tfrac12$ değildir.
:::

::: solution exr:glaw-real-circles
(a) Serinin eşleniğini almak, $\bar\Lambda$ kafesinin gerçek $g_2$ ve $g_3$ değişmezlerine sahip olduğunu gösterir. İki kafesin $j$ değeri aynıdır, bu yüzden @thm:ell-uniformization ve @prop:ell-similar-lattices gereğince bir $c \neq 0$ için $\bar\Lambda = c\Lambda$ olur. @eq:ell-scaling gereğince $g_2 \neq 0$ ise $c^4 = 1$, $g_3 \neq 0$ ise $c^6 = 1$ olur. $g_2g_3 \neq 0$ ise $c = \pm 1$ olur. $g_3 = 0$ ya da $g_2 = 0$ ise $\Lambda$, $\Lambda_i$ ya da $\Lambda_\rho$ kafesine benzerdir ve bu kafes dördüncü ya da altıncı dereceden birim köklerle çarpma altında kararlıdır. Her durumda $c\Lambda = \Lambda$ olur, yani $\bar\Lambda = \Lambda$.

(b) Seriden $\Phi(\bar z) = \overline{\Phi(z)}$ olur. Bu yüzden $\Phi(z)$ ancak ve ancak $\Phi(\bar z) = \Phi(z)$ ise, yani $\bar z - z \in \Lambda$ ise gerçektir.

(c) $\omega_1 > 0$, $\Lambda \cap \mathbb{R}$'yi üretsin ve $\omega_2 > 0$ olmak üzere $i\omega_2$, $\Lambda \cap i\mathbb{R}$'yi üretsin. $2\omega = (\omega + \bar\omega) + (\omega - \bar\omega)$ olduğundan ya $\Lambda = \mathbb{Z}\omega_1 + \mathbb{Z}i\omega_2$ olur, bu dikdörtgen durumdur, ya da $\Lambda$ ayrıca $(\omega_1 + i\omega_2)/2$ noktasını içerir. $\bar z - z = -2i \operatorname{Im} z \in \Lambda$ koşulu, $\operatorname{Im} z \in \tfrac{\omega_2}{2}\mathbb{Z}$ demektir. Dikdörtgen durumda $\Lambda$ modülünde çözümler $\mathbb{R}/\mathbb{Z}\omega_1$ ve $\tfrac{i\omega_2}{2} + \mathbb{R}/\mathbb{Z}\omega_1$ olmak üzere iki çemberdir ve grup $\mathbb{R}/\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$ olur. Diğer durumda $\Lambda$ modülünde $\tfrac{i\omega_2}{2} \equiv -\tfrac{\omega_1}{2}$ olur, bu yüzden ikinci çember birinci çemberdir ve grup $\mathbb{R}/\mathbb{Z}$ olur.

(d) $\mathbb{R}/\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$ grubunun mertebesi 2 olan üç elemanı, $\mathbb{R}/\mathbb{Z}$ grubunun ise tek bir elemanı vardır. Mertebesi 2 olan gerçek $(e, 0)$ noktaları $\Delta > 0$ iken üç, $\Delta < 0$ iken bir tanedir.
:::

::: solution exr:glaw-poincare
(a) ve (b) Her $A$ ve $B$ için @exr:glaw-collinear-sum, $A * B = -(A + B)$ verir. Böylece şu eşitlik sağlanır:
$$ P \oplus Q = T * (P * Q) = -\big( T - (P + Q) \big) = P + Q - T . $$
$\varphi(P) = P - T$ birebir örten dönüşümü $\varphi(P \oplus Q) = \varphi(P) + \varphi(Q)$ eşitliğini sağlar. Bu yüzden $\oplus$, sıfırı $T$ olan bir grup işlemidir ve $\varphi$ bir izomorfizmadır.

(c) $(E(\mathbb{Q}), \oplus)$ ve $(E(\mathbb{Q}), +)$ grupları izomorftur, bu yüzden aynı yapıya sahiptir ve aynı sayıda üretece ihtiyaç duyar.
:::

::: solution exr:glaw-nagell
(a) $P$'deki teğetin üçüncü noktası $Q$, @sec:glaw-group kısmındaki olgu 2 gereğince rasyoneldir ve $P$ bir büküm olmadığından $Q \neq P$ olur.

(b) $Q = [0 : 1 : 0]$ ile $y^3$'ün katsayısı $F(0, 1, 0) = 0$ olur. Bu yüzden $F = y^2L + yM + N$ yazılır; burada $L$, $M$, $N$, $x$ ve $z$ cinsinden dereceleri sırasıyla 1, 2 ve 3 olan formlardır.

(c) Açarsak $(2Ly + M)^2 = 4L^2y^2 + 4LMy + M^2 = 4L(F - N) + M^2$ olur. Böylece $G = M^2 - 4LN$ ile $4LF = (2Ly + M)^2 - G$ bulunur. $Q$'dan geçen doğrular $\beta x = \alpha z$ biçimindedir ve böyle bir doğrunun diğer iki noktası ancak ve ancak diskriminant $G(\alpha, \beta)$ sıfırsa çakışır. $Q$ ve $P$'den geçen doğru $P$'deki teğettir, bu yüzden $G$ orada sıfırdır. Kök basittir. $P$'yi $z = 1$ haritasında alın ve $f = F(x, y, 1)$ koyun. $P$'de $f = 0$ ve $f_y = 2Ly + M = 0$ olur. Bu yüzden $4Lf = (2Ly + M)^2 - G$ eşitliğinin $x$'e göre türevi $4Lf_x = -G_x$ verir. Burada $P$ tekil olmadığından $f_x \neq 0$ olur ve $P$'de $L \neq 0$ olur; çünkü aksi hâlde $Q$'daki teğet olan $L = 0$ doğrusu aynı zamanda $P$'deki teğet de olurdu. Böylece $P$'de $G_x \neq 0$ olur.

(d) $g(x) = g_1(x - r) + g_2(x - r)^2 + g_3(x - r)^3 + g_4(x - r)^4$ yazın; burada $g_1 = g'(r) \neq 0$ olur. $x = r + 1/t$ ve $w = \eta t^2$ koyun. Sonra şu eşitlik elde edilir:
$$ w^2 = g_1t^3 + g_2t^2 + g_3t + g_4 . $$
$g_1^2$ ile çarpın ve $W = g_1t$, $V = g_1w$ koyun:
$$ V^2 = W^3 + g_2W^2 + g_1g_3W + g_1^2g_4 , $$
bu bir Weierstrass denklemidir. $x = r$ kökü $t = \infty$ noktasına, yani $O$ noktasına gider.
:::
