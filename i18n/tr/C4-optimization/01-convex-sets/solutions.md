---
title: Çözümler
source: content/C4-optimization/01-convex-sets/solutions.md
source_hash: "49666948"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cvxs-sets
1. $(2, 1) = \frac14 (0, 0) + \frac12 (4, 0) + \frac14 (0, 4)$.
2. İlk küme dışbükeydir: $y_1 \ge x_1^2$ ve $y_2 \ge x_2^2$ ise $(1 - t) y_1 + t y_2 \ge (1 - t) x_1^2 + t x_2^2 \ge ((1 - t) x_1 + t x_2)^2$ olur, çünkü $x \mapsto x^2$ dışbükeydir. İkincisi dışbükey değildir: $(-1, 1)$ ve $(1, 1)$ noktalarını içerir ama orta noktaları $(0, 1)$'i içermez.
3. $F(C) = \{ (u, v) : u^2/4 + v^2 \le 1 \}$, yarı eksenleri 2 ve 1 olan elipstir. $F^{-1}(C) = \{ x : 4x_1^2 + x_2^2 \le 1 \}$ ise yarı eksenleri $\frac12$ ve 1 olan elipstir. $F$ doğrusal olduğu için ikisi de @prop:cvxs-operations gereğince dışbükeydir.
:::

::: answer chk:cvxs-hulls
1. Örtü, köşeleri $(0, 0)$, $(2, 0)$ ve $(0, 2)$ olan üçgendir. $(1, 1)$ noktası üçgenin bir kenarı üzerindedir. $(\frac12, \frac12) = \frac12 (0, 0) + \frac14 (2, 0) + \frac14 (0, 2)$.
2. Afin örtü, $x_1 + x_2 + x_3 = 1$ düzlemidir. Bağıl iç, $x_1 + x_2 + x_3 = 1$ ve bütün $x_i > 0$ olan noktaların kümesidir. $\mathbb{R}^3$ içindeki iç boştur.
:::

::: answer chk:cvxs-cones
1. $\{ y \ge |x| \}$ bir dışbükey konidir. $\{ xy \ge 0 \}$ kümesi $t \ge 0$ ile çarpmaya göre kapalıdır ama dışbükey değildir: $(1, 0)$ ve $(0, -1)$ noktalarını içerir, orta noktalarını içermez. $\{ x \ge 0 , \ y = 0 \}$ ışını bir dışbükey konidir.
2. @eq:cvxs-dual-finite gereğince dual koni $\{ y : y_1 + 3y_2 \ge 0 , \ 3y_1 + y_2 \ge 0 \}$ olur. Bu, $(3, -1)$ ve $(-1, 3)$ ile üretilen konidir.
3. $(3, 1, 3) = (1, 1, 2) + (2, 0, 1)$ ve bu iki vektör doğrusal bağımsızdır. Başka bir cevap $(1, 0, 1) + (0, 1, 1) + (2, 0, 1)$'dir.
:::

::: answer chk:cvxs-projection
1. Kutu $(1, 2)$ verir. Noktanın normu $\sqrt{13}$'tür, bu yüzden disk $\frac{2}{\sqrt{13}} (2, 3) = (4/\sqrt{13}, 6/\sqrt{13}) \approx (1.109, 1.664)$ verir.
2. $a = (1, 1, 1)$ ile $\langle a, y \rangle = 6 > 3$ olduğundan izdüşüm $y - \frac{6 - 3}{3} a = (0, 1, 2)$'dir.
3. $(2, 0, -1)$ için: $u_1 - (S_1 - 1)/1 = 1 > 0$ ve $u_2 - (S_2 - 1)/2 = -\frac12$, yani $k^* = 1$, $\tau = 1$ ve izdüşüm $(1, 0, 0)$'dır. $(0.4, 0.3, 0.2)$ için: $k^* = 3$ ve $\tau = (0.9 - 1)/3 = -\frac{1}{30}$, yani izdüşüm $(\frac{13}{30}, \frac{10}{30}, \frac{7}{30})$'dir.
:::

::: answer chk:cvxs-separation
1. $(3, 0)$ noktasının diske izdüşümü $(1, 0)$'dır ve $a = (2, 0)$'dır. Orta nokta $(2, 0)$'dan geçen ve normali $a$ olan doğru $x = 2$'dir.
2. $(1, 1)$ noktasında destek doğruları, $a_1, a_2 \ge 0$ ve ikisi birden 0 olmamak üzere $a_1 x + a_2 y = a_1 + a_2$ doğrularıdır. Bunların arasında $x = 1$, $y = 1$ ve $x + y = 2$ vardır. $(1, \frac12)$ noktasında tek destek doğrusu $x = 1$'dir.
3. $y = -\frac12$ doğrusu: birinci kümenin her noktasında $y \ge 0$, ikincinin her noktasında $y \le -1$ olur.
:::

::: answer chk:cvxs-farkas
1. $A = (1 \ 2)$ ve $b = -1$ ile, $x \ge 0$ için sol taraf $\ge 0$ olur, dolayısıyla $-1$ olamaz. Sertifika $y = 1$'dir: $A^{\mathsf T} y = (1, 2) \ge 0$ ve $b^{\mathsf T} y = -1 < 0$.
2. $u = (1, 1)$: iki eşitsizliğin toplamı $0 \le -1$ olur. Sözle: $x$ hem en çok 1 hem de en az 2 olamaz.
3. $A$'nın satırları $(1, -1)$ ve $(-1, 1)$'dir ve $y = (1, 1)$ için $y \ge 0$, $y \ne 0$ ve $A^{\mathsf T} y = 0$ sağlanır. @cor:cvxs-gordan gereğince sistemin çözümü yoktur: iki sol tarafın toplamı 0'dır, iki negatif sayının toplamı ise 0 olamaz.
:::

::: answer chk:cvxs-polyhedra
1. $(0, 0)$ noktasında $x \ge 0$ ve $y \ge 0$ kısıtları, $(1, 0)$ noktasında $y \ge 0$ ve $x + y \le 1$ kısıtları aktiftir. İkisinde de doğrusal bağımsız iki aktif satır vardır ve ikisi de uç noktadır. $(\frac12, \frac12)$ noktasında yalnızca $x + y \le 1$ aktiftir, bu yüzden uç nokta değildir.
2. Birincisinin uç noktası $(1, 0)$'dır; orada $(1, 1)$ ve $(1, -1)$ satırlarının ikisi de aktiftir. Bunlar doğrusal bağımsızdır, bu yüzden küme hiçbir doğru içermez. $x + y \le 1$ yarı düzleminin uç noktası yoktur, çünkü $(1, -1)$ yönündeki doğruları içerir.
3. $[-1, 1]^4$ küpünün $2^4 = 16$ köşesi ve $2 \cdot 4 = 8$ yüzü vardır. $\mathbb{R}^4$ içindeki çapraz politopun 8 köşesi ve 16 yüzü vardır.
:::

## Alıştırmalar

::: solution exr:cvxs-hyperbola-region
1. $xy \ge 1$ ve $x > 0$ ise $y \ge 1/x > 0$ olur. Tersine, $x > 0$ ile $y \ge 1/x$ ise $xy \ge 1$ olur.
2. $f(t) = 1/t$ fonksiyonu için $(0, \infty)$ üzerinde $f''(t) = 2/t^3 > 0$ olduğundan bu fonksiyon orada dışbükeydir. $(x_1, y_1), (x_2, y_2) \in C$ ve $0 \le t \le 1$ alın, $x = (1 - t) x_1 + t x_2 > 0$ olsun. O zaman $(1 - t) y_1 + t y_2 \ge (1 - t) f(x_1) + t f(x_2) \ge f(x)$ olur, yani nokta $C$ içindedir.
3. Hayır. $(1, 1)$ ve $(-1, -1)$ noktalarını içerir ama orta noktaları $(0, 0)$'ı içermez.
:::

::: solution exr:cvxs-project-disc
1. $(3, 4)$ noktasının normu 5'tir, bu yüzden izdüşümü $(3, 4)/5 = (0.6, 0.8)$ ve uzaklık $5 - 1 = 4$'tür.
2. Kareye izdüşüm, koordinat koordinat $(1, 1)$'dir. $y - p = (2, 3)$ ve $z = (-1, -1)$ köşesi için $z - p = (-2, -2)$ ile iç çarpım $-4 - 6 = -10 \le 0$ olur.
3. Hayır. $(3, 4)$ için iki adım $(0.6, 0.8)$ yerine $(1, 1)/\sqrt2 \approx (0.707, 0.707)$ verir. $(3, 0.5)$ için $(1, 0.5)/\sqrt{1.25} \approx (0.894, 0.447)$ verir, diske izdüşüm ise $(3, 0.5)/\sqrt{9.25} \approx (0.986, 0.164)$'tür.
:::

::: solution exr:cvxs-simplex-example
1. Sıralı liste $1.5, 0.5, -1$'dir ve $S_1 = 1.5$, $S_2 = 2$, $S_3 = 1$'dir. Şimdi $u_1 = 1.5 > 0.5 = S_1 - 1$, $u_2 = 0.5$ için $u_2 > (S_2 - 1)/2 = 0.5$ sağlanmaz ve $u_3 = -1 < 0 = (S_3 - 1)/3$'tür. Yani $k^* = 1$ ve $\tau = 0.5$, izdüşüm $(\max(0, 0), \max(1, 0), \max(-1.5, 0)) = (0, 1, 0)$'dır.
2. $y - p = (0.5, 0.5, -1)$. $z = e_1$ için $z - p = (1, -1, 0)$ ve iç çarpım 0'dır. $z = e_2$ için de 0'dır. $z = e_3$ için $z - p = (0, -1, 1)$ olur ve $-0.5 - 1 = -1.5$ çıkar. $z \mapsto \langle y - p, z - p \rangle$ fonksiyonu afindir, bu yüzden $\Delta_3 = \operatorname{conv} \{ e_1, e_2, e_3 \}$ üzerindeki değerleri köşelerdeki değerlerin dışbükey bileşimleridir ve hepsi $\le 0$'dır. @thm:cvxs-projection gereğince $p = P_{\Delta_3}(y)$'dir.
:::

::: solution exr:cvxs-hull-five
1. Beş nokta da uç noktadır ve örtü, $y \ge -1$, $x \le 1$, $x \ge -1$, $x + y \le 2$, $y - x \le 2$ ile verilen beşgendir. `TestHull2D` testi bu beş nokta ve iki nokta daha ile çalışır ve köşeler olarak bu beşini verir.
2. $(0, 1.5) = \frac12 (0, 2) + \frac14 (1, 1) + \frac14 (-1, 1)$.
3. Yine beş. $(0, 2)$ noktası artık köşeleri $(0, 3)$, $(1, 1)$ ve $(-1, 1)$ olan üçgenin içindedir, bu yüzden uç nokta değildir. $(1, 1)$ noktası uç nokta kalır: $(0, 3)$'ten $(1, -1)$'e giden kenar $(\frac12, 1)$'den geçer, bu yüzden $(1, 1)$ diğer noktaların örtüsünün dışındadır. Uç noktalar $(0, 3)$ ve $(\pm 1, \pm 1)$'dir.
:::

::: solution exr:cvxs-dual-wedge
1. $|y| \le cx$ ise $x \ge 0$ olur ve $(x, y) = \alpha (1, c) + \beta (1, -c)$ yazılır; burada $\alpha = \frac12 (x + y/c) \ge 0$ ve $\beta = \frac12 (x - y/c) \ge 0$'dır. Tersine, böyle her bileşimde $x = \alpha + \beta$ ve $|y| = c |\alpha - \beta| \le cx$ olur.
2. @eq:cvxs-dual-finite gereğince ancak ve ancak $a + cb \ge 0$ ve $a - cb \ge 0$, yani $|b| \le a/c$ ise $(a, b) \in K_c^*$ olur. Demek ki $K_c^* = K_{1/c}$.
3. $K_c$ ancak ve ancak $c = 1/c$, yani $c = 1$ ise öz-dualdir: açısı $90°$ olan $|y| \le x$ konisi. $K_2$'nin yarı açısı $\arctan 2 \approx 63.4°$, $K_2^*$'ın yarı açısı $\arctan \frac12 \approx 26.6°$'dir. İkisinin toplamı $90°$'dir.
:::

::: solution exr:cvxs-psd-not-polyhedral
1. Matrisin özdeğerlerinin toplamı $a + c$, çarpımı $ac - b^2$'dir. İkisi de, ancak ve ancak iki özdeğer de $\ge 0$ ise $\ge 0$ olur. $ac \ge b^2$ ise $a$ ve $c$ zıt işaretli olamaz, bu yüzden $a + c \ge 0$ eşitsizliği ancak ve ancak $a, c \ge 0$ ise geçerlidir. Her $v$ için $\{ M : v^{\mathsf T} M v \ge 0 \}$ kümesi $\mathbb{R}^3$ içinde 0'dan geçen kapalı bir yarı uzaydır, çünkü $v^{\mathsf T} M v = a v_1^2 + 2 b v_1 v_2 + c v_2^2$ ifadesi $(a, b, c)$'de doğrusaldır. $\mathbb{S}^2_+$ bu yarı uzayların kesişimidir, bu yüzden kapalı bir dışbükey konidir.
2. Düzlemin üzerinde bir $u$ sayısı için $a = 1 + u$ ve $c = 1 - u$ olur ve $ac - b^2 = 1 - u^2 - b^2$ çıkar. Böylece $ac \ge b^2$ koşulu $u^2 + b^2 \le 1$ olur ve bundan $|u| \le 1$ çıkar, yani $a, c \ge 0$ sağlanır. $(u, b) \mapsto (1 + u, b, 1 - u)$ dönüşümü afin ve birebirdir.
3. $\mathbb{S}^2_+ = \{ z : Gz \le 0 \}$ olsaydı, kesit $\{ z : Gz \le 0 , \ a + c \le 2 , \ -a - c \le -2 \}$ çokyüzlüsü olurdu ve @prop:cvxs-extreme-active gereğince sonlu sayıda uç noktası bulunurdu. Ama birebir bir afin dönüşüm uç noktaları uç noktalara götürür ve $u^2 + b^2 = 1$ çemberinin her noktası, Öklid normunun kesin dışbükeyliği gereğince, diskin bir uç noktasıdır. Yani kesitin sonsuz sayıda uç noktası vardır. Bu bir çelişkidir.
:::

::: solution exr:cvxs-caratheodory-boundary
1. @thm:cvxs-caratheodory ispatında, $k \ge d + 2$ noktanın bir bileşiminde afin bağımlılık vardır, çünkü $k - 1 \ge d + 1$ tane $x_i - x_1$ fark vektörü, afin kümeye paralel $d$ boyutlu alt uzayda yer alır. Bağımlılık boyunca atılan adım bir noktayı eler. Böylece tümevarım $d + 1$ noktada durur.
2. @thm:cvxs-supporting gereğince öyle bir $a \ne 0$ vardır ki her $z \in \operatorname{conv} X$ için $\langle a, z \rangle \le \langle a, x \rangle$ olur. $x_i \in X$ ve $\lambda_i > 0$ için $x = \sum_i \lambda_i x_i$ olsun. O zaman $\langle a, x \rangle = \sum_i \lambda_i \langle a, x_i \rangle$ olur; bu, hepsi en çok $\langle a, x \rangle$ olan sayıların ağırlıklı ortalamasıdır. Yani hepsi ona eşittir ve her $x_i$, $H = \{ z : \langle a, z \rangle = \langle a, x \rangle \}$ içinde yer alır. Böylece $x \in \operatorname{conv}(X \cap H)$ olur ve $X \cap H$, $n - 1$ boyutlu $H$ içindedir. Madde 1 gereğince $n$ nokta yeter.
3. $X = \{ (0, 0), (1, 0), (0, 1) \}$ ve $x = (\frac13, \frac13)$, üçgenin bir iç noktası. İki noktanın örtüsü bir kenardır ve $x$ hiçbir kenar üzerinde değildir.
:::

::: solution exr:cvxs-farkas-inequality-form
İkisi birden doğru olamaz. $x \ge 0$, $Ax \le b$, $y \ge 0$ ve $A^{\mathsf T} y \ge 0$ ise $b^{\mathsf T} y \ge (Ax)^{\mathsf T} y = x^{\mathsf T} (A^{\mathsf T} y) \ge 0$ olur; birinci adımda $y \ge 0$ kullanılır.

Birinci sistemin çözümü olmasın. $K = \{ Ax + s : x \ge 0 , \ s \ge 0 \}$ kümesi, $A$'nın ve $I$'nın sütunlarının ürettiği konidir, bu yüzden @prop:cvxs-cone-closed gereğince kapalıdır ve $b \notin K$'dir. @thm:cvxs-separation gereğince öyle bir $a$ vardır ki her $z \in K$ için $\langle a, z \rangle \le \langle a, P_K(b) \rangle < \langle a, b \rangle$ olur. Bir $z \in K$ için $\langle a, z \rangle > 0$ olsaydı, her $t > 0$ için $tz \in K$ olurdu ve $\langle a, tz \rangle$ sınırsız olurdu. Yani $K$ üzerinde $\langle a, z \rangle \le 0$'dır ve $0 \in K$ olduğundan $\langle a, b \rangle > \langle a, P_K(b) \rangle \ge \langle a, 0 \rangle = 0$ olur. $y = -a$ alın. O zaman $K$ üzerinde $\langle y, z \rangle \ge 0$ olur: $A$'nın sütunları $A^{\mathsf T} y \ge 0$, $I$'nın sütunları $y \ge 0$ verir. Ayrıca $b^{\mathsf T} y < 0$'dır.
:::

::: solution exr:cvxs-farkas-1902
1. $M$, satırları $a_i^{\mathsf T}$ olan matris olsun. Farkas'ın biçimi şunu söyler: her $\lambda \ge 0$ için $c \ne M^{\mathsf T} \lambda$ ise, bir $x$ için $Mx \ge 0$ ve $c^{\mathsf T} x < 0$ olur. Bu, sütunları $a_i$ olan $A = M^{\mathsf T}$ matrisi, sağ taraf $b = c$ ve $y = x$ ile @thm:cvxs-farkas teoreminin ifadesidir. Diğer yarısı, yani ikisinin birden doğru olamayacağı, $c^{\mathsf T} x = \lambda^{\mathsf T} M x \ge 0$ hesabıdır.
2. Farkas'ın ispatı cebirseldir: doğrusal denklemlerle ve çözümlerinin işaretleriyle çalışır, limit kullanmaz. Yalnızca cisim işlemlerine ve sıralamaya ihtiyaç duyar, bu yüzden F4'teki yok etme ispatı gibi her sıralı cisim üzerinde geçerlidir. @sec:cvxs-farkas kısmındaki ispat en yakın noktaları ve bir koninin kapalılığını kullanır; bunlar $\mathbb{R}$'nin tamlığına dayanır. Bu ispat daha kısadır ve @fig:cvxs-farkas içindeki geometrik resmi verir.
:::

::: solution exr:cvxs-vertices-compute
Hesabı `convex` paketinin `TestExerciseCornerCut` testi yapar.

1. Köşeler $(0, 0, 0)$, $(1, 0, 0)$, $(0, 1, 0)$, $(0, 0, 1)$, $(1, 1, 0)$, $(1, 0, 1)$ ve $(0, 1, 1)$'dir. İlk dördünde 3 aktif kısıt vardır. Son üçü $x + y + z = 2$ düzlemi üzerindedir ve 4 aktif kısıta sahiptir: $(1, 1, 0)$ noktasında $x \le 1$, $y \le 1$, $-z \le 0$ ve $x + y + z \le 2$ satırları aktiftir.
2. $\binom73 = 35$ üçlüden 16'sı bir köşe verir. 3 aktif kısıtlı dört köşenin her biri bir üçlüden gelir. 4 aktif kısıtlı üç köşenin her birinde 4 satırdan herhangi 3'ü doğrusal bağımsızdır, bu yüzden her biri $\binom43 = 4$ üçlüden gelir: $4 + 3 \cdot 4 = 16$. Böyle köşelere dejenere denir ve Bölüm 5 bunlarla simpleks yönteminde yeniden karşılaşır.
3. $x = 1$, $y = 1$ ve $z = 1$ yüzleri 3'er köşeli üçgenlerdir, $x = 0$, $y = 0$ ve $z = 0$ yüzleri 4'er köşeli karelerdir. $x + y + z = 2$ kesimi, köşeleri $(1, 1, 0)$, $(1, 0, 1)$ ve $(0, 1, 1)$ olan üçgendir. Her yüzde köşeler tek bir doğru üzerinde değildir, bu yüzden her eşitsizlik bir yüz verir. Her yüz, köşe sayısı kadar kenarı olan bir çokgendir ve her ayrıt iki yüzde yer alır, bu yüzden $E = \frac12 (3 \cdot 3 + 3 \cdot 4 + 3) = 12$ ve $V - E + F = 7 - 12 + 7 = 2$ olur.
:::

::: solution exr:cvxs-farkas-compute
Hesabı `convex` paketinin `TestExerciseFarkasCertificate` testi yapar.

1. `NNLS` $x = (0, 0, \frac59, \frac19)$ verir, yani $p = \frac59 (0, -1, 1) + \frac19 (2, 0, -1) = (\frac29, -\frac59, \frac49)$ ve $b - p = -\frac29 (1, 2, 2)$'nin normu $\frac23$'tür.
2. $y = p - b = \frac29 (1, 2, 2)$. O zaman $A^{\mathsf T} y = \frac29 (5, 3, 0, 0) = (\frac{10}{9}, \frac23, 0, 0) \ge 0$ ve $b^{\mathsf T} y = -\frac49 < 0$ olur. $(1, 2, 2)$ katı, elemanları tam sayı olan bir sertifikadır.
3. Sütun 3 ve 4'ün ağırlıkları pozitiftir ve tam da onlar için $(A^{\mathsf T} y)_j = 0$'dır. Bu, @eq:cvxs-nnls sonrasındaki koşuldur: $r = b - p = -y$ ile $A^{\mathsf T} r \le 0$ olur ve $x_j > 0$ olan her sütunda $(A^{\mathsf T} r)_j = 0$'dır. Sütun 1 ve 2'de $x_j = 0$ ve $(A^{\mathsf T} r)_j < 0$ olur: onları eklemek $p$'yi $b$'den uzaklaştırırdı.
:::

::: solution exr:cvxs-lean-inter
```lean
import Mathlib

theorem triangle_eq :
    {p : ℝ × ℝ | 0 ≤ p.1 ∧ 0 ≤ p.2 ∧ p.1 + p.2 ≤ 1} =
      {p : ℝ × ℝ | 0 ≤ p.1} ∩ {p : ℝ × ℝ | 0 ≤ p.2} ∩ {p : ℝ × ℝ | p.1 + p.2 ≤ 1} := by
  ext p
  simp [and_assoc]

theorem convex_triangle :
    Convex ℝ {p : ℝ × ℝ | 0 ≤ p.1 ∧ 0 ≤ p.2 ∧ p.1 + p.2 ≤ 1} := by
  rw [triangle_eq]
  refine (Convex.inter (Convex.inter ?_ ?_) ?_)
  · exact convex_halfSpace_ge (LinearMap.fst ℝ ℝ ℝ).isLinear 0
  · exact convex_halfSpace_ge (LinearMap.snd ℝ ℝ ℝ).isLinear 0
  · exact convex_halfSpace_le ((LinearMap.fst ℝ ℝ ℝ) + (LinearMap.snd ℝ ℝ ℝ)).isLinear 1
```

Birinci teoremde `simp`, üç kümeye üyeliği üç eşitsizliğe çevirir. İkincisinde her yarı düzlem, bir $f$ doğrusal dönüşümü için (birinci ya da ikinci koordinat ya da toplamları) $\{ p : r \le f(p) \}$ ya da $\{ p : f(p) \le r \}$ kümesidir ve `convex_halfSpace_ge` ile `convex_halfSpace_le` böyle bir kümenin dışbükey olduğunu söyler.
:::
