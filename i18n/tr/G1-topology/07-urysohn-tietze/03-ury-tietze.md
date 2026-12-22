---
title: Tietze genişleme teoremi
source: content/G1-topology/07-urysohn-tietze/03-ury-tietze.md
source_hash: "6b63e6f1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Urysohn lemması tek bir özel fonksiyonu genişletir: kapalı $A \cup B$ kümesinde verilen, $A$ üzerinde $0$ ve $B$ üzerinde $1$ olan fonksiyonu. Tietze teoremi ise kapalı bir küme üzerindeki her sınırlı sürekli fonksiyonu genişletir. Metrik uzaylar için bu @exr:mcont-tietze alıştırmasıdır. Uzaklık formülünün yerine Urysohn lemması konunca aynı ispat normal bir uzayda da çalışır.

Kümenin kapalı olması gerekir. $(0, 1]$ üzerinde $\sin(1/x)$ fonksiyonu sürekli ve sınırlıdır ama $[0, 1]$ üzerinde sürekli bir genişlemesi yoktur, çünkü $0$ yakınındaki değerlerinin limiti yoktur.

::: example ex:ury-line (Doğrunun kapalı kümeleri)
$A$, $\mathbb{R}$ içinde kapalı bir küme olsun ve $f \colon A \to [-1, 1]$ sürekli olsun. $A$'nın tümleyeni açıktır, bu yüzden ayrık açık aralıkların birleşimidir. Bu aralıklara $A$'nın boşlukları denir. $A$ üzerinde $F = f$ alın. Sınırlı bir $(a, b)$ boşluğunda iki uç $A$ içindedir ve $F$, $f(a)$ değerinden $f(b)$ değerine giden doğrusal fonksiyondur. Sınırlı olmayan bir boşlukta $F$ sabittir ve tek ucundaki değere eşittir. O zaman $F$, $[-1, 1]$ içinde değer alır. Bir boşluğun her noktasında süreklidir. $A$'nın bir noktasında da süreklidir, çünkü bir boşlukta noktaya yakın $F$ değerleri, noktaya yakın $f$ değerleri arasında kalır. @fig:ury-tietze-1d sonsuz sayıda boşluğu olan bir durumu gösteriyor.
:::

::: figure fig:ury-tietze-1d {fig=g1-ury-tietze-1d width=0.8}
$A = \{ 0 \} \cup \{ 1/n : n \ge 1 \} \cup [\tfrac32, \tfrac52]$ kapalı kümesi, $A$ üzerinde $f(1/n) = (-1)^n/n$ olan bir $f$ fonksiyonu ve her boşlukta doğrusal olan $F$ genişlemesi. Boşluklar $0$'da yığılır ama $F$'nin $[0, 1/n]$ üzerindeki değerleri $0$'dan en çok $1/n$ uzakta kalır, bu yüzden $F$, $0$'da süreklidir.
:::

Genel bir normal uzayda boşluk da doğrusal fonksiyon da yoktur. İspat $F$'yi Urysohn fonksiyonlarının toplamı olarak kurar. Her fonksiyon bir önceki hatanın üçte biri büyüklüğündedir.

::: theorem thm:ury-tietze (Tietze genişleme teoremi)
$A$, normal bir $X$ uzayında kapalı bir küme olsun ve $f \colon A \to [-1, 1]$ sürekli olsun. O zaman $A$ üzerinde $F = f$ olan sürekli bir $F \colon X \to [-1, 1]$ vardır.
:::

::: proof
Önce bir adım. $u \colon A \to [-c, c]$ sürekli olsun, $c > 0$ olsun. $A_- = \{ x \in A : u(x) \le -c/3 \}$ ve $A_+ = \{ x \in A : u(x) \ge c/3 \}$ kümeleri $A$ içinde kapalıdır. $A$ kapalı olduğu için bunlar $X$ içinde de kapalıdır. Ayrıktırlar. İkisi de boş değilse @thm:ury-urysohn teoremi $A_-$ üzerinde $g = 0$ ve $A_+$ üzerinde $g = 1$ olan sürekli bir $g \colon X \to [0, 1]$ verir ve $v = \tfrac{c}{3} (2g - 1)$ alırız. $A_-$ boşsa $v = c/3$, $A_+$ boşsa $v = -c/3$, ikisi de boşsa $v = 0$ alırız. Her durumda $v \colon X \to [-c/3, c/3]$ süreklidir ve
$$ |u(x) - v(x)| \le \tfrac{2c}{3} \qquad \text{şu değerler için: } x \in A . $$
$x \in A_-$ için $u(x)$ ve $v(x)$ ikisi de $[-c, -c/3]$ içindedir. $x \in A_+$ için ikisi de $[c/3, c]$ içindedir. $A$'nın diğer noktaları için $|u(x)| < c/3$ ve $|v(x)| \le c/3$ olur.

Şimdi adımı önce $c = 1$ ile $u = f$ üzerine, sonra $c = \tfrac23$ ile $f - v_1$ hatası üzerine uygulayın ve böyle sürdürün. Şu özelliklere sahip sürekli $v_n \colon X \to \mathbb{R}$ fonksiyonlarını elde ederiz:
$$ |v_n| \le \tfrac13 \big( \tfrac23 \big)^{n-1} \quad \text{şurada: } X, \qquad |f - S_n| \le \big( \tfrac23 \big)^n \quad \text{şurada: } A, $$
burada $S_n = v_1 + \dots + v_n$ olur. $\sum_n v_n$ serisi her noktada yakınsar, çünkü terimleri bir geometrik seriyle sınırlanır. $F$ bu serinin toplamı olsun. O zaman $|F| \le \tfrac13 \sum_n (\tfrac23)^{n-1} = 1$ olur ve $A$ üzerinde $|f - S_n| \to 0$ olduğundan orada $F = f$ olur. $N$ terimden sonraki kuyruk, $X$'in her noktasında $|F - S_N| \le (\tfrac23)^N$ verir.

Geriye $F$'nin bir $x$ noktasında sürekli olduğunu göstermek kalır. $\varepsilon > 0$ olsun ve $(\tfrac23)^N < \varepsilon/3$ olacak şekilde $N$ seçin. $S_N$ fonksiyonu sürekli olduğundan, $y \in W$ için $|S_N(y) - S_N(x)| < \varepsilon/3$ olan, $x$'i içeren bir açık $W$ vardır. Böyle $y$ için
$$ |F(y) - F(x)| \le |F(y) - S_N(y)| + |S_N(y) - S_N(x)| + |S_N(x) - F(x)| < \varepsilon . $$
:::

::: lean thm:ury-tietze
:::

@fig:ury-tietze-steps iki aralık üzerindeki bir fonksiyon için ilk üç kısmi toplamı gösteriyor. Her adım Urysohn lemmasını, hatanın büyük olduğu iki kapalı küme için bir kez kullanır.

::: figure fig:ury-tietze-steps {fig=g1-ury-tietze-steps width=0.95}
@thm:ury-tietze ispatının $S_1$, $S_2$ ve $S_3$ kısmi toplamları. $f(x) = \sin 2x$ fonksiyonu kalın çizilen $A = [0, \tfrac32] \cup [\tfrac52, 4]$ kapalı kümesi üzerindedir. Burada her $v_n$, metrik Urysohn fonksiyonundan gelir. $A$ üzerinde $S_n$'nin hatası en çok $(\tfrac23)^n$ olur. $A$'nın dışında her $S_n$, bütün doğru üzerinde sürekli bir fonksiyondur.
:::

Sınır kaldırılabilir. $\mathbb{R}$'ye giden bir fonksiyon için $\mathbb{R}$'nin $(-1, 1)$ üzerine bir homeomorfizmasını kullanırız, sonra genişlemeyi $\pm 1$ değerlerinden uzaklaştırırız.

::: theorem thm:ury-tietze-unbounded (Gerçek değerli fonksiyonların genişlemesi)
$A$, normal bir $X$ uzayında kapalı bir küme olsun ve $f \colon A \to \mathbb{R}$ sürekli olsun. O zaman $A$ üzerinde $F = f$ olan sürekli bir $F \colon X \to \mathbb{R}$ vardır. $f$, $(-1, 1)$ içinde değer alıyorsa $F$'yi $(-1, 1)$ içinde değer alacak biçimde seçebiliriz.
:::

::: proof
Önce ikinci iddiayı ispatlayalım. @thm:ury-tietze gereğince $f$'nin sürekli bir $G \colon X \to [-1, 1]$ genişlemesi vardır. $D = G^{-1}(\{ -1, 1 \})$ kümesi kapalıdır ve $A$ ile kesişmez, çünkü $A$ üzerinde $|G| = |f| < 1$ olur. $D$ boşsa $F = G$ alın. Değilse @thm:ury-urysohn teoremi $A$ üzerinde $\varphi = 1$ ve $D$ üzerinde $\varphi = 0$ olan sürekli bir $\varphi \colon X \to [0, 1]$ verir. $F = \varphi G$ alın. O zaman $A$ üzerinde $F = G = f$ olur. $D$'nin bir noktasında $F = 0$ olur. Başka bir noktada $|F| \le |G| < 1$ olur.

Birinci iddia için $h \colon \mathbb{R} \to (-1, 1)$, $h(t) = t/(1 + |t|)$ homeomorfizması olsun. İkinci iddia gereğince $h \circ f$ fonksiyonunu $F' \colon X \to (-1, 1)$ olarak genişletin ve $F = h^{-1} \circ F'$ alın.
:::

::: lean thm:ury-tietze-unbounded
:::

$\mathbb{R}^n$'ye ya da bir $[0, 1]^J$ küpüne giden bir dönüşüm, @thm:spq-product-universal gereğince her seferinde bir koordinat olacak biçimde genişler. Bazı hedef uzaylar için bu doğru değildir. Düzlemin kapalı bir kümesi olan $S^1$ çemberinin birim dönüşümünün, kapalı diskten $S^1$ üzerine sürekli bir genişlemesi yoktur. Bu olgunun ispatı cebirsel topolojinin araçlarını kullanır.

::: check chk:ury-tietze
1. $A = \{ 0, 1 \} \subseteq \mathbb{R}$ olsun ve $f(0) = 1$, $f(1) = -1$ olsun. $f$'nin $\mathbb{R} \to [-1, 1]$ biçiminde bir genişlemesini verin.
2. @thm:ury-tietze ispatı $A$'nın kapalı olduğunu nerede kullanır?
3. İspatta $S_N$ kısmi toplamının $A$ üzerinde $f$'ye eşit olması gerekmez. $F$ neden orada $f$'ye eşittir?
:::
