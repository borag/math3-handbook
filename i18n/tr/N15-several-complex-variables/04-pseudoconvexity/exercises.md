---
title: "Alıştırmalar"
source: content/N15-several-complex-variables/04-pseudoconvexity/exercises.md
source_hash: "23379b78"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:plsh-four {level=1}
Bu fonksiyonlardan hangileri $\mathbb{C}^2$ üzerinde çoklu alt harmoniktir?

1. $\lvert \operatorname{Re}(z + iw) \rvert$
2. $(\operatorname{Re} z)^2 - (\operatorname{Re} w)^2$
3. $\exp(\lvert z \rvert^2 + \operatorname{Re} w)$
4. $\lvert 1 + z \bar w \rvert^2$
:::

::: exercise exr:plsh-product-square {level=1}
$v(z, w) = \lvert zw \rvert^2$'nin Levi formunu bulun. Verilen bir noktada hangi vektörler için 0'dır? Bu vektörlerin $zw = c$ eğrileriyle ne ilgisi vardır?
:::

::: exercise exr:plsh-log-one {level=1}
$\log(1 + \lvert z \rvert^2)$'nin $\mathbb{C}^n$ üzerinde kesin çoklu alt harmonik olduğunu ve Levi formunun en az $\frac{\lvert w \rvert^2}{(1 + \lvert z \rvert^2)^2}$ olduğunu gösterin.
:::

::: exercise exr:plsh-product {level=1}
$u$ ve $v$, $\mathbb{C}^n$'deki bir açık küme üzerinde $C^2$ sınıfından gerçek fonksiyonlar olsun.

1. $L_{uv}$'yi $L_u$, $L_v$ ve birinci türevlerle ifade edin.
2. $n = 1$ ve $z = x + iy$ olsun. $x^2$ ve $(x - 1)^2$'nin alt harmonik olduğunu, ama çarpımlarının olmadığını gösterin.
3. $u > 0$ ve $v > 0$ olsun ve $\log u$ ile $\log v$ çoklu alt harmonik olsun. $uv$'nin çoklu alt harmonik olduğunu gösterin.
:::

::: exercise exr:plsh-sum-pluriharmonic {level=2}
$v, w \in \operatorname{PSH}(\Omega)$ olsun ve $v + w$'nin çoklu harmonik olduğunu varsayın. $v$ ve $w$'nin çoklu harmonik ve $C^\infty$ sınıfından olduğunu gösterin. İkinci iddia için yumuşatılmış fonksiyonları kullanın.
:::

::: exercise exr:plsh-liouville {level=2}
$v \in \operatorname{PSH}(\mathbb{C}^n)$ ve $v \le M < \infty$ olsun. $v$'nin sabit olduğunu gösterin.

1. $n = 1$ olsun, $m$ birim çember üzerinde $v \le m$ olan bir gerçek sayı olsun ve $R > 1$ olsun. $1 < \lvert z \rvert < R$ üzerinde $v$'yi bir $\alpha + \beta \log \lvert z \rvert$ fonksiyonuyla karşılaştırın ve $R \to \infty$ alın.
2. $n \ge 2$ durumunu 0'dan geçen doğrularla ele alın.
:::

::: exercise exr:plsh-real-part {level=2}
$v$, $\mathbb{C}^n$'de merkezi 0 olan bir yuvar üzerinde çoklu harmonik olsun. Yuvar üzerinde $v = \operatorname{Re} f$ olan holomorf bir $f$ fonksiyonu bulunduğunu gösterin. $g_j = 2 \partial_j v$ fonksiyonlarıyla başlayın. Sonra $\mathbb{C} \setminus \{0\}$ üzerindeki $\log \lvert z \rvert$ fonksiyonunun holomorf bir fonksiyonun gerçek kısmı olmadığını gösterin.
:::

::: exercise exr:plsh-minimum {level=2}
1. $\min(0, \operatorname{Re} z)$'nin $\mathbb{C}$ üzerinde alt harmonik olmadığını gösterin.
2. $\Omega$ bağlantılı olsun ve $u_1$ ile $u_2$, $\Omega$ üzerinde çoklu harmonik olsun. $\min(u_1, u_2)$'nin çoklu alt harmonik olduğunu varsayın. $\Omega$ üzerinde $u_1 \le u_2$ ya da $\Omega$ üzerinde $u_2 \le u_1$ olduğunu gösterin.
:::

::: exercise exr:plsh-siegel {level=2}
$D = \{ (z, w) \in \mathbb{C}^2 : \operatorname{Re} w > \lvert z \rvert^2 \}$ olsun.

1. $D$'nin her sınır noktasının güçlü sözde dışbükey olduğunu gösterin.
2. $-\log(\operatorname{Re} w - \lvert z \rvert^2)$, $D$'nin bir tüketme fonksiyonu mudur?
3. $(z, w) \mapsto \bigl( \frac{2z}{w + 1} , \frac{w - 1}{w + 1} \bigr)$'in $D$'den $B_2$'ye biholomorf bir dönüşüm olduğunu gösterin. Onunla $D$'nin kesin çoklu alt harmonik bir tüketme fonksiyonunu bulun.
:::

::: exercise exr:plsh-quartic {level=2}
$D = \{ (z, w) \in \mathbb{C}^2 : \operatorname{Im} w > \lvert z \rvert^4 \}$ olsun.

1. $D$'nin sözde dışbükey olduğunu gösterin ve güçlü sözde dışbükey olmayan bütün sınır noktalarını bulun.
2. Bu $p$ noktalarının her biri için, $\overline D$ ile yalnızca $p$ noktasında kesişen bir karmaşık doğru bulun. @eq:plsh-kohn-nirenberg ile karşılaştırın.
:::

::: exercise exr:plsh-change {level=2}
1. $\rho = \lvert z \rvert^2 - 1$, $n \ge 2$ olmak üzere $\mathbb{C}^n$'deki kürenin tanımlayıcı fonksiyonu olsun ve $A \in \mathbb{R}$ ile $\rho_A = \rho + A \rho^2$ olsun. $\lvert p \rvert = 1$ için $L_{\rho_A}(p; w)$'yi bulun. Hangi $A$'lar için negatif değerler alır? Karmaşık teğet vektörlerde ne olur?
2. $F \colon U \to U'$ biholomorf olsun ve $F(\Omega \cap U) = \Omega' \cap U'$ olmak üzere, $\Omega$ ve $\Omega'$'nün sınırı $p \in U$ ve $p' = F(p)$ yakınında $C^2$ sınıfından olsun. $\Omega$'nın $p$'de Levi koşulunu, ancak ve ancak $\Omega'$ onu $p'$'de sağlıyorsa sağladığını gösterin. Aynısını güçlü sözde dışbükey noktalar için gösterin.
:::

::: exercise exr:plsh-convex {level=2}
$\Omega \subset \mathbb{C}^n$ dışbükey ve sınırı $C^2$ sınıfından olsun ve $\rho$, $p \in \partial\Omega$ yakınında bir tanımlayıcı fonksiyon olsun. $v \in \mathbb{C}^n = \mathbb{R}^{2n}$ için, $t = 0$'da $H(v) = \frac{d^2}{dt^2} \rho(p + tv)$ olsun.

1. $p$'deki her $v$ gerçek teğet vektörü için, yani $d\rho(p) v = 0$ için, $H(v) \ge 0$ olduğunu gösterin.
2. $L_\rho(p; w) = \frac14 \bigl( H(w) + H(iw) \bigr)$ olduğunu gösterin. Bundan, @thm:plsh-levi olmadan, $p$'deki Levi koşulunu çıkarın.
3. Levi koşulunu sağlayan bir noktada, bir $v$ gerçek teğet vektörü için $H(v) < 0$ olan bir örnek verin.
:::

::: exercise exr:plsh-reinhardt {level=2}
$\Omega \subseteq \mathbb{C}^n$, $0 \in \Omega$ olan sözde dışbükey bir Reinhardt bölgesi olsun.

1. $\Omega$'nın logaritmik dışbükey olduğunu gösterin. $E(\zeta) = (e^{\zeta_1}, \ldots, e^{\zeta_n})$ dönüşümünü ve @thm:plsh-tube teoremini kullanın.
2. $\Omega$'nın tam olduğunu gösterin. Bir koordinatı 0 olan noktalar için diskleri kullanın. @thm:dhol-reinhardt, $\Omega$ hakkında ne söyler?
:::

::: exercise exr:plsh-compute {level=2 compute=true}
$a > -2$ için $D_a = \{ (z, w) \in \mathbb{C}^2 : \lvert z \rvert^4 + \lvert w \rvert^4 + a \lvert zw \rvert^2 < 1 \}$ olsun.

1. $D_a$'nın sınırlı, sınırının da $C^\infty$ sınıfından olduğunu gösterin ve tanımlayıcı fonksiyonun Levi formunu bulun.
2. $a = 1$, $a = 0$ ve $a = -\frac12$ için, Levi formunun birim karmaşık teğet vektörlerdeki en küçük değerini, sınır noktalarından oluşan bir ızgara üzerinde hesaplayın. Simetri gereğince $z \ge 0$ ve $w \ge 0$ almak yeter. En küçük değer nerede ortaya çıkar?
3. $D_a$ hangi $a > -2$ için sözde dışbükey, hangi $a$ için güçlü sözde dışbükeydir? Cevabınızı ispatlayın.
:::

::: exercise exr:plsh-removable {level=3}
$\Omega \subseteq \mathbb{C}^n$ açık olsun, $g \in \mathcal{O}(\Omega)$ hiçbir bileşen üzerinde özdeş olarak 0 olmasın ve $E = \{ g = 0 \}$ olsun. $v \in \operatorname{PSH}(\Omega \setminus E)$ olsun ve $E$'nin her noktasının, $v$'nin $N \setminus E$ üzerinde üstten sınırlı olduğu bir $N$ komşuluğu bulunduğunu varsayın. $\Omega \setminus E$ üzerinde $V = v$ koyun ve $a \in E$ için $V(a)$, $z \in \Omega \setminus E$ ile $z \to a$ iken $v(z)$'nin üst limiti olsun.

1. $V \in \operatorname{PSH}(\Omega)$ olduğunu gösterin. $a \notin E$ noktaları için $v + \frac1j \log \lvert g \rvert$ fonksiyonlarını, $a \in E$ noktaları için bir $a_k \to a$ limitini kullanın.
2. $\operatorname{PSH}(\Omega)$'da, $\Omega \setminus E$ üzerinde $v$'ye eşit olan başka bir fonksiyon bulunmadığını gösterin.
3. Üstten sınırın gerekli olduğunu bir örnekle gösterin.
:::

::: exercise exr:plsh-disc-boundary {level=3}
$\Omega \subset \mathbb{C}^2$'nin sınırı $C^2$ sınıfından olsun ve $\varphi \colon \Delta \to \mathbb{C}^2$, $\varphi(\Delta) \subset \partial\Omega$ olan, sabit olmayan holomorf bir dönüşüm olsun.

1. $\varphi(\Delta)$'nın hiçbir noktasının güçlü sözde dışbükey olmadığını gösterin.
2. $h \in C^\infty(\mathbb{R})$, $t \le 1$ için $h(t) = 0$ ve $t > 1$ için $h'(t) > 0$ ve $h''(t) > 0$ olan bir fonksiyon olsun. $\{ (z, w) : \lvert z \rvert^2 + h(\lvert w \rvert^2) < 1 \}$'in, sınırı $C^\infty$ sınıfından olan, sınırlı ve sözde dışbükey bir bölge olduğunu gösterin ve sınırında diskler bulun.
:::

::: exercise exr:plsh-worm {level=4 source=krantzpeloso2007}
*Diederich ve Fornaess'in solucan bölgesi.* $\mu > 0$ olsun ve $\eta \colon \mathbb{R} \to [0, \infty)$, $C^\infty$ sınıfından, çift ve dışbükey bir fonksiyon olsun ve ancak ve ancak $\lvert x \rvert \le \mu$ için $\eta(x) = 0$ olsun. Şunu tanımlayın:
$$ W = \Bigl\{ (z, w) \in \mathbb{C}^2 : w \ne 0 , \ \bigl\lvert z - e^{i \log \lvert w \rvert^2} \bigr\rvert^2 < 1 - \eta \bigl( \log \lvert w \rvert^2 \bigr) \Bigr\} . $$
Sabit $w$ için bu, $z$ düzleminde bir disktir ve $\lvert w \rvert$ büyürken merkezi 0'ın çevresinde döner.

1. $W$'nin sınırlı olduğunu ve sınırının $C^\infty$ sınıfından olduğunu gösterin.
2. $W$'nin sözde dışbükey olduğunu gösterin. *İpucu.* Bir sınır noktasının yakınında tanımlayıcı fonksiyonu, $\arg w$'nin sürekli bir dalıyla, $e^{2 \arg w}$ ile çarpın ve çarpımı $z$ ile $\log w^2$'nin holomorf fonksiyonlarıyla yazın.
3. $\partial W$'nin $z = 0$ doğrusunda bir dairesel halka içerdiğini gösterin. Hangi sınır noktaları kesinlikle güçlü sözde dışbükey değildir?
:::

::: exercise exr:plsh-lean {level=2 lean=true}
$\log \lvert z \rvert$'nin her $a \ne 0$ noktasında ve her $r > 0$ yarıçapı için ortalama değer eşitsizliğini sağladığını Lean'de ispatlayın. Mathlib'de `Real.circleAverage f c R`, merkezi $c$ ve yarıçapı $R$ olan çember üzerindeki ortalamadır. `circleAverage_log_norm_sub_const_eq_log_radius_add_posLog` teoremi @eq:plsh-log-mean formülünün bir biçimidir. Sonra $a \ne 0$ varsayımının Lean'de neden gerekli olduğunu, ama metnimizde neden gerekli olmadığını söyleyin.

```lean
import Mathlib.Analysis.SpecialFunctions.Integrals.PosLog

open Real

theorem log_norm_le_circleAverage {a : ℂ} (ha : a ≠ 0) {r : ℝ} (hr : 0 < r) :
    log ‖a‖ ≤ circleAverage (fun z => log ‖z‖) a r := by
  sorry
```
:::

## Konuşalım

- Bir gerçek değişkenin dışbükey bir fonksiyonunun kirişi grafiğinin üstündedir. Alt harmonik bir fonksiyonda kirişin yerini ne alır? @prop:plsh-calculus önermesinin kurallarını tek tek inceleyin. Her kuralın dışbükey fonksiyonlar için biçimi nedir ve holomorf dönüşümlerin yerini hangi dönüşümler alır?
- Bir arkadaşınız şöyle diyor: “Sözde dışbükeylik dışbükeylikten zayıftır, dolayısıyla Levi koşulu $\rho$'nun ikinci türevleri üzerinde daha zayıf bir koşuldur.” Levi koşulu hangi ikinci türevleri, hangi vektörlerde kullanır?
- @thm:plsh-pseudoconvex içinde (1)-(4) ifadeleri bir fonksiyondan, bir tüketmeden, kompakt kümelerden ve disklerden söz eder. Bir kümenin sözde dışbükey olmadığını ispatlamak için hangisini kullanırdınız? Bir birleşim için hangisini, bir kesişim için hangisini?
