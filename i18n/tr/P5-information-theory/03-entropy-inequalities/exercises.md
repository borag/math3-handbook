---
title: Alıştırmalar
source: content/P5-information-theory/03-entropy-inequalities/exercises.md
source_hash: "90a5a428"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:shea-ball {level=1}
Bir $R > 0$ gerçek sayısı için $A$, $x^2 + y^2 + z^2 \le R^2$ olan bütün $(x, y, z) \in \mathbb{Z}^3$ noktalarının kümesi olsun.

1. Önce $R^2 = 2$, sonra $R^2 = 3$ alın. $A$'nın ve üç gölgesinin noktalarını sayın ve $\sqrt{|A_{12}| \, |A_{13}| \, |A_{23}|}$ sınırını hesaplayın.
2. $R \to \infty$ olsun. $|A|$'nın sınıra oranının $\frac4{3 \sqrt\pi} = 0.752$'ye yakınsadığını gösterin.
:::

::: exercise exr:shea-equal-bits {level=1}
$X_1 = X_2 = X_3$, üç kez yazılmış bir hilesiz bit olsun.

1. @eq:shea-han eşitsizliğinin iki tarafını ve $k = 1, 2, 3$ için $h_k$ ve $g_k$ sayılarını hesaplayın.
2. @eq:shea-han, üç değişkenin hangi dağılımları için eşitlikle geçerlidir?
:::

::: exercise exr:shea-family {level=1}
Beş değişken için $H(X_1, X_2, X_3) \le 3$, $H(X_3, X_4, X_5) \le 3$, $H(X_1, X_4) \le 2$ ve $H(X_2, X_5) \le 2$ olsun.

1. $H(X_1, \ldots, X_5)$'i @thm:shea-shearer ile sınırlayın. Sınıra ulaşılır mı?
2. Şimdi $(X_2, X_5)$ üzerindeki koşul kaldırılıyor. @cor:shea-weighted ile elde edilen en iyi sınırı ve bu sınıra ulaşan değişkenleri bulun.
:::

::: exercise exr:shea-hundred-edges {level=1}
Bir çizgenin 100 ayrıtı vardır. @prop:shea-triangles üçgenlerinin sayısı için hangi sınırı verir? 100 ayrıtı ve en az 400 üçgeni olan bir çizge bulun.
:::

::: exercise exr:shea-loomis-whitney {level=2}
$A \subset \mathbb{Z}^d$ sonlu olsun ve boş olmasın.

1. Bir $A = I_1 \times \cdots \times I_d$ kutusunun @eq:shea-loomis-whitney içinde eşitlik verdiğini gösterin.
2. $A$'nın her noktasının yerine bir birim hücre koyun. Bir hücrenin bir yüzünün öteki tarafında $A$'nın başka bir hücresi yoksa bu yüze *serbest* deriz. En az $2 d \, |A|^{(d-1)/d}$ serbest yüz olduğunu gösterin.
3. 3 boyutta 27 hücre için serbest yüzlerin en küçük sayısı nedir?
:::

::: exercise exr:shea-three-sums {level=2}
$A$, $B$ ve $C$, değişmeli bir grupta boş olmayan sonlu kümeler olsun. Bütün $a + b$ toplamlarının kümesi için $A + B$, bütün $a + b + c$ toplamlarının kümesi için $A + B + C$ yazın.

1. $|A + B + C|^2 \le |A + B| \, |A + C| \, |B + C|$ olduğunu ispatlayın. Üç kümenin her birini sabit bir sıraya koyun. Her $s \in A + B + C$ için, toplamı $s$ olan üçlülerden ilk gelen $(a, b, c)$ üçlüsünü alın; burada önce $a$, sonra $b$, sonra $c$ karşılaştırılır. Bu üçlülerin kümesinin izdüşümlerine bakın.
2. 2, 3 ve 4 elemanlı, eşitliğin geçerli olduğu kümeler bulun.
:::

::: exercise exr:shea-dual {level=2}
$S_1, \ldots, S_m \subseteq [n]$ olsun ve her $i \in [n]$ bu kümelerin *en çok* $t$ tanesinde bulunsun.

1. $\sum_{j=1}^m H(X_{S_j} \mid X_{[n] \setminus S_j}) \le t \, H(X_1, \ldots, X_n)$ olduğunu ispatlayın.
2. Bunu, iki hilesiz bit ile bunların 2 modülüne göre toplamı ve üç çift için kontrol edin.
3. Buradan, @thm:shea-han-averages kullanmadan, her $k$ için $g_k \le g_n$ olduğunu çıkarın.
:::

::: exercise exr:shea-cube-boundary {level=2}
$\{0, 1\}^n$ üzerindeki küp çizgesinde iki kelime, tam olarak bir yerde farklıysa komşudur. $A \subseteq \{0, 1\}^n$ boş olmasın ve $\partial A$, $A$ ile tümleyeni arasındaki ayrıtların kümesi olsun.

1. $|\partial A| \ge |A| \log \frac{2^n}{|A|}$ olduğunu ispatlayın. $A$'dan düzgün dağılımlı bir $X$ kelimesini ve $H(X_i \mid X_{\setminus i})$ sayılarını kullanın.
2. Bazı yerlerdeki bitleri sabitleyin ve $A$, bu bitlere sahip bütün kelimelerin kümesi olsun. Eşitliğin geçerli olduğunu gösterin.
:::

::: exercise exr:shea-triangle-families {level=2}
$n \ge 3$ olsun ve $\mathcal{F}$, köşeleri $1, \ldots, n$ olan ve ayrıt kümeleri olarak görülen çizgelerin bir kümesi olsun. Bütün $G, G' \in \mathcal{F}$ için $G \cap G'$'nün bir üçgen içerdiğini varsayalım.

1. Köşeleri, büyüklükleri en çok 1 farklı olan iki parçaya ayırın ve $E_0$, parçaların içindeki bütün çiftlerin kümesi olsun. $G \in \mathcal{F}$ olan $G \cap E_0$ kümelerinin en çok $2^{|E_0| - 1}$ farklı küme olduğunu gösterin.
2. Böyle bütün ayırmaları ve @cor:shea-projections kullanarak $|\mathcal{F}| \le 2^{\binom n2 - 2}$ olduğunu ispatlayın.
3. $2^{\binom n2 - 3}$ çizgeli bir $\mathcal{F}$ ailesi bulun.
:::

::: exercise exr:shea-derangements {level=2}
1. $K_{n,n}$'nin @thm:shea-bregman teoreminde eşitlik verdiğini gösterin.
2. $n \ge 2$ için $K_{n,n}$'den bir mükemmel eşlemeyi çıkarın. Geriye kalan çizgenin kaç mükemmel eşlemesi vardır? $n = 4$ için sınırla karşılaştırın.
3. Madde 2'deki sayının sınıra oranının $n \to \infty$ iken 1'e yakınsadığını gösterin.
:::

::: exercise exr:shea-four-cycles {level=2}
1. $m \ge 1$ ayrıtlı bir çizgenin, uzunluğu 4 olan en çok $\frac{m^2}2$ döngüsü olduğunu @thm:shea-friedgut-kahn ile gösterin.
2. $n \to \infty$ iken $K_n$ ile karşılaştırın.
3. Daha iyi olan $\frac{m (m-1)}2$ sınırını, entropi olmadan, karşılıklı ayrıt çiftleriyle ispatlayın.
:::

::: exercise exr:shea-sum-entropy {level=2}
$X$ ve $Y$ değişmeli bir grupta sonlu sayıda değer alsın. Bağımsız olmaları gerekmez.

1. $H(X + Y) \le H(X) + H(Y)$ olduğunu gösterin. Eşitlik ne zaman geçerlidir?
2. $H(X + Y) \ge H(X)$ eşitsizliğinin geçerli olmayabileceğini bir örnekle gösterin.
3. $X$ ve $Y$ bağımsız olsun. $H(X + Y) = H(X)$ eşitliğinin ancak ve ancak $X$'in $p$ dağılımı bütün $x$'ler ve $Y$'nin olasılığı pozitif olan bütün $y, y'$ değerleri için $p(x + y - y') = p(x)$ koşulunu sağlıyorsa geçerli olduğunu gösterin.
:::

::: exercise exr:shea-paths {level=3}
$G$, $n$ köşeli ve $m \ge 1$ ayrıtlı bir çizge olsun. $k$ adımlı bir *yürüyüş*, $x_{i-1}$ ile $x_i$'nin her zaman komşu olduğu bir $(x_0, \ldots, x_k)$ köşe listesidir.

1. $G$'nin en az $\frac{8 m^3}{n^2}$ tane 3 adımlı yürüyüşü olduğunu ispatlayın. Düzgün dağılımlı rastgele bir $(X_1, X_2)$ komşu köşe çiftiyle başlayın ve $X_0$ ile $X_3$'ü, $X_1$ ile $X_2$'nin rastgele komşuları olarak seçin.
2. Bunu $k \ge 1$ adıma genelleştirin ve bütün dereceleri eşit olan bir çizgenin sınırınıza ulaştığını gösterin.
3. $G$, 4 köşeli yol olsun. 3 adımlı yürüyüşlerin sayısını, alt sınırı ve @thm:shea-friedgut-kahn ile elde edilen üst sınırı hesaplayın.
:::

::: exercise exr:shea-kahn-weights {level=3}
$G$, @thm:shea-kahn içindeki gibi olsun ve $\lambda > 0$ olsun. Şunu ispatlayın:
$$ \sum_I \lambda^{|I|} \le \left( 2 (1 + \lambda)^d - 1 \right)^{N/(2d)} , $$
Burada toplam $G$'nin bütün $I$ bağımsız kümeleri üzerindendir. $K_{d,d}$'nin ayrık kopyalarının eşitlik verdiğini gösterin. $I$'yı $\lambda^{|I|}$ ile orantılı bir olasılıkla seçin.
:::

::: exercise exr:shea-latin {level=3}
$n$ mertebeli bir *Latin kare*, $1, \ldots, n$ sayılarının her birinin her satırda bir kez ve her sütunda bir kez bulunduğu, $n$ satırlı ve $n$ sütunlu bir tablodur. $L_n$ bu karelerin sayısı olsun.

1. Tabloyu satır satır doldurun ve @thm:shea-bregman ile $L_n \le \prod_{r=1}^n (r!)^{n/r}$ olduğunu gösterin. $L_4 = 576$ ile karşılaştırın.
2. Buradan, $\delta_n \to 0$ olmak üzere $\frac{\ln L_n}{n^2} \le \ln n - 2 + \delta_n$ olduğunu çıkarın. Demek ki $n^2$ yerin her birinin ortalama olarak en çok yaklaşık $\frac n{e^2}$ seçeneği vardır.
:::

::: exercise exr:shea-zhao {level=4 source=zhao2010}
$G$, her köşesinin derecesi $d \ge 1$ olan $N$ köşeli bir çizge olsun. $G \times K_2$ çizgesinde $G$'nin her $v$ köşesinin $v_1$ ve $v_2$ olmak üzere iki kopyası vardır. Ayrıtlar, $G$'nin her $uv$ ayrıtı için $u_1 v_2$ ve $u_2 v_1$'dir.

1. $G \times K_2$'nin @thm:shea-kahn koşullarını sağladığını gösterin.
2. $P$ ve $Q$, $G$'nin bağımsız kümeleri ve $W = P \cup Q$ olsun. $W$'nin $G$'nin iki bağımsız kümesine ayrılabileceğini gösterin.
3. Ayrılabilen her $W$ kümesi için bir $W = W_1 \cup W_2$ ayırması sabitleyin. $P' = (P \cap W_1) \cup (Q \cap W_2)$ ve $Q' = (Q \cap W_1) \cup (P \cap W_2)$ olsun. $v \in P'$ için $v_1$ kopyalarının ve $v \in Q'$ için $v_2$ kopyalarının $G \times K_2$'nin bir bağımsız kümesini oluşturduğunu ve $(P, Q)$'nun bu kümeden bulunabileceğini gösterin.
4. $i(G)^2 \le i(G \times K_2)$ sonucuna varın ve @thm:shea-zhao teoremini ispatlayın.
:::

::: exercise exr:shea-cubic-list {level=3 compute=true}
Her köşesinin derecesi 3 olan, en çok 12 köşeli bütün iki parçalı çizgeleri, her izomorf çizgeler sınıfından bir çizge olmak üzere listeleyin.

1. 6, 8, 10 ve 12 köşe için kaç sınıf vardır?
2. Bağımsız küme sayısı olarak hangi sayılar ortaya çıkar? En büyüğünü @thm:shea-kahn ile karşılaştırın.
:::

::: exercise exr:shea-lean-projections {level=3 lean=true}
$|A|^2 \le |A_{12}| \, |A_{13}| \, |A_{23}|$ eşitsizliğini Lean'de, entropi olmadan ispatlayın. $c(b)$, $A$'nın $b \in A_{12}$ üstündeki noktalarının sayısı olsun. Cauchy-Schwarz eşitsizliği (`sq_sum_le_card_mul_sum_sq`) $|A|^2 \le |A_{12}| \sum_b c(b)^2$ verir. Toplam, gölgesi aynı olan nokta çiftlerini sayar. Bu çiftlerden $A_{13} \times A_{23}$'e giden birebir bir dönüşüm bulun.

```lean
import Mathlib.Algebra.Order.Chebyshev
import Mathlib.Data.Finset.Prod
import Mathlib.Tactic

open Finset

theorem card_sq_le_projections {α β γ : Type*} [DecidableEq α] [DecidableEq β]
    [DecidableEq γ] (A : Finset (α × β × γ)) :
    A.card ^ 2 ≤ (A.image fun p => (p.1, p.2.1)).card *
      (A.image fun p => (p.1, p.2.2)).card *
      (A.image fun p => (p.2.1, p.2.2)).card := by
  sorry
```
:::

## Konuşalım

- **Bir sınıf arkadaşınıza öğretin.** Gölgeleri 4, 6 ve 9 olan bir hücre kümesinin neden 15 hücresi olamayacağını küp şekerlerle gösterin. Hangi adım entropi gerektirir, hangi adım gözle görülebilir?
- **Tartışın.** @ex:shea-tables içindeki gibi, her biri 1000 satırlı üç tablo birleştiriliyor. Sınır 31 622 satırdır, ama gerçek bir sonuç çoğu zaman çok daha kısadır. Gerçek tablolarda, en kötü durumda olmayan ne vardır?
- **Proje.** Çok sütunlu bir tablo, örneğin herkese açık bir anketin cevaplarını alın. Soruların 6'sı için $h_1, \ldots, h_6$ değerlerini hesaplayın. $h_1$'den $h_6$'ya düşüş sorular hakkında ne söyler?
