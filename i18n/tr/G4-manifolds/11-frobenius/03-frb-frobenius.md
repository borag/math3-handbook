---
title: Frobenius teoremi
source: content/G4-manifolds/11-frobenius/03-frb-frobenius.md
source_hash: "2fde2346"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{R}^3$ üzerindeki $du = yu \, dx + xu \, dy$ düzlem alanı eğri görünür ama aslında düzdür. $w = u e^{-xy}$ alın. O zaman
$$ dw = e^{-xy} \big( du - yu \, dx - xu \, dy \big) , $$
yani düzlemler $\ker dw$ olur ve $(x, y, w)$ haritasında yatay düzlemlerdir. İntegral yüzeyleri $u = c \, e^{xy}$ yüzeyleridir. @fig:frb-flat-chart içindeki resim, yüzeyleri harita değişiminden önce ve sonra gösteriyor. Bu kısımda her involütif distribüsyonun böyle haritaları olduğunu ispatlayacağız.

::: figure fig:frb-flat-chart {fig=g4-frb-flat-chart width=1.0}
Düz bir harita. (a) $du = yu \, dx + xu \, dy$ düzlemlerinin $\lvert x \rvert, \lvert y \rvert \le 1$ karesi üzerindeki $u = c \, e^{xy}$ integral yüzeyleri, beş $c$ değeri için. (b) Aynı yüzeyler, $w = u e^{-xy}$ olan $(x, y, w)$ haritasında. Burada $w = c$ paralel düzlemleri olurlar.
:::

::: definition def:frb-flat-chart (Düz harita)
$\mathcal{D}$, $M$ üzerinde rankı $k$ olan bir distribüsyon olsun. Her $q \in U$ için $\mathcal{D}_q$, $q$ noktasında $\partial/\partial x^1, \dots, \partial/\partial x^k$ tarafından geriliyorsa $(U, (x^i))$ haritasına $\mathcal{D}$ için düz denir.
:::

::: lean def:frb-flat-chart
:::

Düz bir haritada $x^{k+1} = c^{k+1}, \dots, x^n = c^n$ dilimleri integral manifoldlarıdır. Bu yüzden her noktada düz haritası olan bir distribüsyon integrallenebilirdir. $\mathbb{R}^3 \setminus \{0\}$ üzerinde, küresel açılar ve yarıçap bu sırayla alındığında, $z$ ekseninden uzakta $p^\perp$ düzlemleri için, eksene yakın yerlerde ise bir dönmeden sonra, düz haritalar verir.

::: theorem thm:frb-frobenius (Frobenius teoremi) {lean="none: Mathlib has no Frobenius theorem"}
$M$ üzerinde rankı $k$ olan bir $\mathcal{D}$ distribüsyonu için aşağıdakiler denktir.

1. $\mathcal{D}$ involütiftir.
2. $\mathcal{D}$ integrallenebilirdir.
3. $M$'nin her noktasında $\mathcal{D}$ için düz bir harita vardır.
:::

Bu ifadeye **Frobenius teoremi** (Frobenius theorem) denir. Düz bir harita integral manifoldları verir, bu yüzden madde 3, madde 2'yi gerektirir. Madde 2 de @thm:frb-integrable-involutive gereğince madde 1'i gerektirir. Asıl iş parantezlerden haritalara geçmektir. İspat $k$ üzerinden tümevarımla yürür ve $k = 1$ durumu akış kutusu teoremidir. Tümevarım adımında $\mathcal{D}$'nin bir alanını düzleştiririz, $\mathcal{D}$'nin bu alanın akışı boyunca değişmediğini gösteririz ve bir dilim üzerinde rankı $k - 1$ olan bir distribüsyona geçeriz.

::: proof
Madde 1'in madde 3'ü gerektirdiğini $k$ üzerinden tümevarımla ispatlarız. Soru yereldir, bu yüzden $M$, $\mathbb{R}^n$'nin bir açık kümesi ve $p = 0$ olsun. $k = 1$ için $\mathcal{D}$'nin yerel bir çatısı olan $X$ için $X_0 \ne 0$ olur ve @thm:vff-flow-box, $X = \partial/\partial x^1$ olan bir harita verir. Bu harita düzdür.

$k \ge 2$ olsun ve sonucun $k - 1$ rankı için doğru olduğunu varsayalım. $0$ yakınında $\mathcal{D}$'nin yerel bir çatısı olan $X_1, \dots, X_k$ alın. @thm:vff-flow-box gereğince $0$ noktasında, $y(0) = 0$ olan ve $X_1 = \partial/\partial y^1$ olduğu bir $(y^i)$ haritası vardır. $j \ge 2$ için $X_j$ yerine $X_j - (X_j y^1) X_1$ alın. Yeni alanlar yine yerel bir çatı oluşturur ve artık $X_j y^1 = 0$ olur: $j \ge 2$ için $X_j$'nin $\partial/\partial y^1$ yönündeki bileşeni $0$'dır. Haritayı, $y$ koordinatlarında $U = (-\varepsilon, \varepsilon)^n$ küpüne küçültün.

Adım 1: $\mathcal{D}$, $y^1$ boyunca değişmez. Haritada $X_1$ sabittir, bu yüzden $[X_1, X_j] = \partial X_j / \partial y^1$ olur, yani her bileşenin türevidir. Bunun $\partial/\partial y^1$ yönündeki bileşeni $\partial(X_j y^1)/\partial y^1 = 0$'dır. İnvolütiflik gereğince pürüzsüz $c_j^l$ ile $[X_1, X_j] = \sum_l c_j^l X_l$ olur ve iki tarafı $y^1$'e uygulamak $c_j^1 = 0$ verir. Böylece $j \ge 2$ için
$$ \frac{\partial X_j}{\partial y^1} = \sum_{l \ge 2} c_j^l X_l . $$ {#eq:frb-frame-ode}
$u = (y^2, \dots, y^n)$ sabit olsun ve $W(t)$, $(t, u)$ noktasında sütunları $X_2, \dots, X_k$ olan $n \times (k-1)$ matris olsun. O zaman @eq:frb-frame-ode eşitliği $W' = W C$ der. Burada $C(t)$, $(c_j^l)$ matrisidir. $\Phi$, $\Phi(0) = I$ olacak biçimde $\Phi' = \Phi C$ denkleminin çözümü olsun. O zaman $\Phi(t)$ tersinirdir: $(\det\Phi)' = \operatorname{tr} C \det\Phi$ ve $\det\Phi(0) = 1$ olduğundan $\det\Phi(t)$, $\operatorname{tr} C$'nin integralinin üstelidir ve bu $0$ değildir. Ayrıca $W(0)\Phi(t)$, $W$ ile aynı doğrusal denklemi çözer ve $t = 0$ anında aynı değeri alır. Böylece $W(t) = W(0)\Phi(t)$ olur ve $W(t)$'nin sütunları $W(0)$'ın sütunlarıyla aynı uzayı gerer.

Adım 2: bir dilim üzerinde distribüsyon. $V = (-\varepsilon, \varepsilon)^{n-1}$ olsun ve koordinatları $u$ olsun. Adım 1 gereğince $X_2, \dots, X_k$'nın $(t, u)$ noktasındaki gerdiği $\mathcal{E}_u$ uzayı $t$'ye bağlı değildir. Bu uzay $\partial/\partial y^2, \dots, \partial/\partial y^n$ tarafından gerilen uzayın içindedir, bu yüzden $V$ üzerinde rankı $k - 1$ olan ve yerel çatısı $X_2(0, u), \dots, X_k(0, u)$ olan bir distribüsyondur. Bu distribüsyon involütiftir. $V$ üzerinde $\mathcal{E}$ içindeki $Y$, $Z$ alanları $U$ üzerine $y^1$'e bağlı olmadan genişler ve o zaman $\mathcal{D}$ içinde yer alırlar. Bunların $U$ içindeki paranteziyle $V$ içindeki parantezinin genişlemesi aynıdır. Bu parantez $\mathcal{D}$ içindedir ve $\partial/\partial y^1$ yönünde bileşeni yoktur, bu yüzden $X_2, \dots, X_k$'nın gerdiği uzayın, yani $\mathcal{E}$'nin içindedir.

Adım 3: harita. $k - 1$ rankı için yapılan varsayım gereğince $V$'nin $0$ noktasında $\mathcal{E}$ için düz olan bir $(z^2, \dots, z^n)$ haritası vardır. $x = (y^1, z^2(u), \dots, z^n(u))$ alın. Bunun $y$'ye göre Jacobi matrisi, blokları $1$ ve $\partial z / \partial u$ olan blok köşegen bir matristir, bu yüzden $x$, $0$ noktasında bir haritadır. Tersi $(x^1, x') \mapsto (x^1, z^{-1}(x'))$ dönüşümüdür. Böylece $\partial/\partial x^1 = \partial/\partial y^1 = X_1$ olur ve $j \ge 2$ için $\partial/\partial x^j$ alanı, $\partial/\partial z^j$'nin $y^1$'e bağlı olmayan genişlemesidir. Dolayısıyla $\partial/\partial x^1, \dots, \partial/\partial x^k$, $X_1$ ile $\mathcal{E}$'nin birlikte gerdiği uzayı, yani $\mathcal{D}$'yi gerer. $x$ haritası düzdür.
:::

## Değişmeli alanlar koordinat alanlarıdır

Koordinat alanları değişmelidir ve bağımsızdır. Kısım 5.7 bunun karşıtını vaat etmişti.

::: theorem thm:frb-commuting-frame (Değişmeli çatılar) {lean="none: the proof needs the theorem on commuting flows, which this library has not stated yet"}
$X_1, \dots, X_k$, $p \in M$ yakınında, bütün $i, j$ için $[X_i, X_j] = 0$ olan ve $p$ noktasında bağımsız olan pürüzsüz alanlar olsun. $p$ noktasında, $i \le k$ için $X_i = \partial/\partial x^i$ olan bir $(x^i)$ haritası vardır.
:::

::: proof
$p$ yakınında alanlar bağımsız kalır, bu yüzden rankı $k$ olan bir $\mathcal{D}$ distribüsyonunu gerer. Bütün parantezler $0$ olduğundan bu distribüsyon involütiftir. @thm:frb-frobenius gereğince $p$ noktasında, $y(p) = 0$ olan düz bir $(y^i)$ haritası vardır. Bu haritada her $X_i$'nın $a > k$ için $\partial/\partial y^a$ yönünde bileşeni yoktur, bu yüzden akışı $y^{k+1}, \dots, y^n$ değerlerini sabit tutar.

$\theta^i$, $X_i$'nın akışı olsun. Küçük $t \in \mathbb{R}^k$ ve $u \in \mathbb{R}^{n-k}$ için şunu alın:
$$ \psi(t, u) = \theta^1_{t_1} \circ \theta^2_{t_2} \circ \dots \circ \theta^k_{t_k} \big( y^{-1}(0, u) \big) . $$
@thm:vff-commuting-flows gereğince, @exr:vff-commuting-local içindeki yerel biçimde, akışlar $p$ yakınında değişmelidir. Bu yüzden $\theta^i_{t_i}$'yi öne alabiliriz ve o zaman $\partial\psi/\partial t_i = X_i \circ \psi$ olur. Orijinde $\partial\psi/\partial t_i = (X_i)_p$ ve $\partial\psi/\partial u^a = \partial/\partial y^{k+a}|_p$ olur. İlk $k$ vektör, $p$ noktasında $\partial/\partial y^1, \dots, \partial/\partial y^k$ tarafından gerilen $\mathcal{D}_p$ uzayını gerer. Böylece $n$ vektörün hepsi bir taban oluşturur ve ters fonksiyon teoremi gereğince $\psi$, $0$ yakınında bir difeomorfizmadır. Tersi $x = \psi^{-1}$, $i \le k$ için $x^i = t_i$ olan bir haritadır ve $\partial/\partial x^i = d\psi(\partial/\partial t_i) = X_i$ olur.
:::

$\psi$ dönüşümü için düz haritaya gerek yoktur: $p$ noktasından geçen ve $\mathcal{D}_p$'ye transversal olan her dilim işe yarardı. Yine de düz harita daha fazlasını gösterir: $\psi$, $u = \text{sabit}$ olan her düzlemi düz haritanın bir diliminin içine taşır. $k = 1$ için ispat, akış kutusu teoreminin ispatıdır.

Teoremin formlarla da bir sürümü vardır. Bir nokta yakınında rankı $k$ olan bir distribüsyonu, bağımsız $1$-formlar $\theta^{k+1}, \dots, \theta^n$ için ortak çekirdek olarak yazın. O zaman $\mathcal{D}$, ancak ve ancak bazı $\beta^a_b$ $1$-formları için şu eşitlikler sağlanıyorsa involütiftir:
$$ d\theta^a = \sum_{b > k} \beta^a_b \wedge \theta^b \qquad \text{şu değerler için: } a > k , $$ {#eq:frb-differential-ideal}
Yani $\theta^a$ formlarının ürettiği form ideali $d$ altında kapalıdır. Bunu ispatsız veriyoruz. Bir form için bu @prop:frb-form-criterion önermesidir ve iki formu @exr:frb-two-forms ele alır. Cartan dış diferansiyel sistemler teorisini bu sürüm üzerine kurdu [@cartan1945].

::: check chk:frb-frobenius
1. $\mathbb{R}^3$ üzerinde $\ker(dz - 2x \, dx)$ için düz bir harita bulun.
2. $\{x > 0\} \subseteq \mathbb{R}^3$ üzerinde $X = \partial/\partial x$ ve $Y = x \, \partial/\partial y$ olsun. Bunların involütif bir distribüsyonu gerdiğini, ama hiçbir haritanın ilk iki koordinat alanı olmadıklarını gösterin. Aynı distribüsyonun değişmeli bir çatısını bulun.
3. $\mathbb{R}^2 \setminus \{0\}$ üzerinde $X_1 = x \, \partial/\partial x + y \, \partial/\partial y$ ve $X_2 = -y \, \partial/\partial x + x \, \partial/\partial y$ alanlarının değişmeli olduğunu gösterin ve $(1, 0)$ yakınında $X_i = \partial/\partial x^i$ olan bir harita bulun.
:::
