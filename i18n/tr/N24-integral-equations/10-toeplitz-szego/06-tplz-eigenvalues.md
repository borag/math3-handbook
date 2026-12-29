---
title: Özdeğerler nerededir
source: content/N24-integral-equations/10-toeplitz-szego/06-tplz-eigenvalues.md
source_hash: "c7423682"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$a \in L^\infty(\mathbb{T})$ gerçek değerli olsun. O zaman $a_{-k} = \overline{a_k}$'dir, dolayısıyla $T_n(a)$ matrisi öz-eşleniktir ve, katlılıkları kadar yinelenen, $n$ tane gerçek özdeğeri vardır. Onları artan sırada yazarız:
$$ \lambda_1^{(n)} \le \lambda_2^{(n)} \le \dots \le \lambda_n^{(n)} . $$
Sonsuz $T(a)$ operatörünün spektrumu tam bir aralıktır (@cor:tplz-real-symbol). Matrisler için daha fazlasını söyleyebiliriz. Büyük $n$ için özdeğerleri, $a$'nın çember üzerindeki değerleri gibi dağılır (@fig:tplz-histogram).

::: figure fig:tplz-histogram {fig=n24-tplz-histogram width=0.85}
$a(e^{i\theta}) = 2\cos\theta + \cos 2\theta$ için $T_{60}(a)$'nın 60 özdeğeri, $\frac{j - 1/2}{60}$ üzerinde çizilmiştir. Eğri, $a$'nın artan sıradaki grafiğidir: $t$'deki değeri, ölçüsü $t$ olan bir küme üzerinde $a \le c$ olan $c$ sayısıdır.
:::

## Bir çarpımın köşeleri

@pit:tplz-sections gereğince köşeler $T_n(ab) = T_n(a) T_n(b)$ kuralına uymaz. Sıradaki lemma, hatanın matrisin boyutuna göre küçük olduğunu gösterir. Bir matrisi Hilbert-Schmidt normuyla, yani elemanlarının mutlak değerlerinin kareleri toplamının köküyle ölçeriz. $n$ boyutlu birim matrisin normu $\sqrt n$'dir.

::: lemma lem:tplz-corner-error (Köşeler için hata) {lean="none: the library has no Toeplitz matrices of a symbol"}
$a, b \in L^\infty(\mathbb{T})$ olsun. O zaman
$$ \lVert T_n(ab) - T_n(a) T_n(b) \rVert_{\mathrm{HS}}^2 \le \lVert a \rVert_\infty^2 \sum_{l \in \mathbb{Z}} \min(|l|, n) \, |b_l|^2 , $$ {#eq:tplz-corner-error}
ve sağ tarafın $n$'ye bölümü $n \to \infty$ için 0'a yakınsar.
:::

::: proof
$\Pi_n$, $L^2(\mathbb{T})$'nin $1, z, \dots, z^{n-1}$'in gerdiği uzay üzerine ortogonal izdüşümü olsun. O zaman $T_n(a)$, bu uzayda $f \mapsto \Pi_n (af)$'nin matrisidir. @prop:tplz-product önermesinin ispatındaki gibi $bf = \Pi_n(bf) + (I - \Pi_n)(bf)$ diye ayırır ve şunu elde ederiz:
$$ T_n(ab) f - T_n(a) T_n(b) f = \Pi_n \, a \, (I - \Pi_n) (bf) . $$
$a$ ile çarpmanın normu $\lVert a \rVert_\infty$'dur ve $\lVert \Pi_n \rVert = 1$'dir. Demek ki Hilbert-Schmidt normunun karesi en çok, $\lVert a \rVert_\infty^2$ çarpı şu sayıdır:
$$ \sum_{k=0}^{n-1} \lVert (I - \Pi_n)(b z^k) \rVert_2^2 = \sum_{k=0}^{n-1} \ \sum_{j < 0 \text{ ya da } j \ge n} |b_{j-k}|^2 . $$
$l = j - k$ için, $k + l$'nin $\{0, \dots, n-1\}$'in dışında olduğu $k \in \{0, \dots, n-1\}$ sayılarını sayarız. Bunlardan $\min(|l|, n)$ tane vardır. Bu, @eq:tplz-corner-error eşitsizliğini verir.

$n$'ye bölünce toplamın terimleri $\min(\frac{|l|}{n}, 1) |b_l|^2$ olur. Her terim 0'a yakınsar ve en çok $|b_l|^2$'dir; ayrıca $\sum_l |b_l|^2 < \infty$'dur. Demek ki baskın yakınsaklık gereğince toplam 0'a yakınsar.
:::

::: lemma lem:tplz-traces (Kuvvetlerin izleri) {lean="none: the library has no Toeplitz matrices of a symbol"}
$a \in L^\infty(\mathbb{T})$ olsun, gerçek değerli olması gerekmez, ve $k \ge 1$ olsun. O zaman
$$ \frac1n \operatorname{tr} T_n(a)^k \longrightarrow \int a^k \, dm \qquad (n \to \infty) . $$
:::

::: proof
$T_n(a^k)$ matrisinin köşegen elemanları $(a^k)_0 = \int a^k \, dm$'dir, dolayısıyla her $n$ için $\frac1n \operatorname{tr} T_n(a^k) = \int a^k \, dm$'dir. $T_n(a)^k$'yi $T_n(a^k)$ ile adım adım karşılaştırırız. $1 \le i < k$ için $E_i = T_n(a^{i+1}) - T_n(a^i) T_n(a)$ olsun. Şu toplam
$$ \sum_{i=1}^{k-1} E_i \, T_n(a)^{k-1-i} = \sum_{i=1}^{k-1} \Big( T_n(a^{i+1}) \, T_n(a)^{k-(i+1)} - T_n(a^i) \, T_n(a)^{k-i} \Big) $$
$T_n(a^k) - T_n(a)^k$'ye eşittir, çünkü öteki terimler birbirini götürür. @lem:tplz-corner-error gereğince $\lVert E_i \rVert_{\mathrm{HS}} / \sqrt n \to 0$'dır. $T_n(a)$'nın normu en çok $\lVert a \rVert_\infty$'dur. Demek ki $X_n = T_n(a^k) - T_n(a)^k$ için $\lVert X_n \rVert_{\mathrm{HS}} / \sqrt n \to 0$'dır. Cauchy-Schwarz eşitsizliği gereğince $n$ boyutlu bir $X$ matrisinin izi $|\operatorname{tr} X| \le \sqrt n \, \lVert X \rVert_{\mathrm{HS}}$'yi sağlar. Demek ki $\frac1n \operatorname{tr} X_n \to 0$'dır.
:::

## Teorem

::: theorem thm:tplz-distribution (Özdeğerlerin dağılımı) {lean="none: the library has no Toeplitz matrices of a symbol"}
$a \in L^\infty(\mathbb{T})$ gerçek değerli olsun; $\alpha$ ve $\beta$, esas görüntüsündeki en küçük ve en büyük sayı olsun. O zaman $T_n(a)$'nın bütün $\lambda_j^{(n)}$ özdeğerleri $[\alpha, \beta]$'dadır ve $[\alpha, \beta]$ üzerindeki her sürekli $F$ fonksiyonu için
$$ \lim_{n \to \infty} \frac1n \sum_{j=1}^{n} F \big( \lambda_j^{(n)} \big) = \int F(a) \, dm . $$ {#eq:tplz-distribution}
:::

::: proof
$p$, derecesi $n$'den küçük olan ve $\int |p|^2 \, dm = 1$'i sağlayan, katsayıları $\lambda$ özdeğeri için bir özvektör oluşturan bir polinom olsun. @eq:tplz-quadratic-form gereğince $\lambda = \int |p|^2 a \, dm$'dir. Bu, $a$'nın değerlerinin $|p|^2$ ağırlığıyla bir ortalamasıdır, dolayısıyla $\alpha \le \lambda \le \beta$'dır.

$k \ge 1$ ile $F(x) = x^k$ için $\sum_j F(\lambda_j^{(n)})$ toplamı $\operatorname{tr} T_n(a)^k$'dir (@thm:trace-det-eigenvalues) ve @eq:tplz-distribution, @lem:tplz-traces lemmasıdır. $F = 1$ için iki taraf da 1'dir. Demek ki ifade her $F$ polinomu için geçerlidir.

$F$ sürekli ve $\varepsilon > 0$ olsun. Weierstrass teoremi (@thm:sw-weierstrass) gereğince $[\alpha, \beta]$ üzerinde $|F - Q| \le \varepsilon$ olan bir $Q$ polinomu vardır. $F$ yerine $Q$ koyarsak hem özdeğerler üzerinden ortalama hem de integral en çok $\varepsilon$ kadar değişir. Demek ki büyük $n$ için @eq:tplz-distribution eşitliğinin iki tarafı en çok $3\varepsilon$ kadar farklıdır.
:::

Teorem özdeğerleri sayar.

::: corollary cor:tplz-count (Özdeğerleri saymak) {lean="none: the library has no Toeplitz matrices of a symbol"}
$a$ teoremdeki gibi olsun ve $c$, $m\{a = c\} = 0$ olan bir gerçek sayı olsun. O zaman $T_n(a)$'nın en çok $c$ olan özdeğerlerinin sayısının $n$'ye bölümü $m\{a \le c\}$'ye yakınsar.
:::

::: proof
$\delta > 0$ için $F$, $(-\infty, c]$ üzerinde 1, $[c + \delta, \infty)$ üzerinde 0 ve bunların arasında doğrusal olan sürekli fonksiyon olsun. Söz konusu oran en çok $\frac1n \sum_j F(\lambda_j^{(n)})$'dir. Bu, $\int F(a) \, dm \le m\{a < c + \delta\}$'ya yakınsar. $(-\infty, c - \delta]$ üzerinde 1 ve $[c, \infty)$ üzerinde 0 olan fonksiyonla $m\{a \le c - \delta\}$ alt sınırını elde ederiz. $\delta \to 0$ için iki sınır $m\{a \le c\}$'ye ve $m\{a < c\}$'ye yakınsar ve bunlar eşittir.
:::

$a \ge \delta > 0$ sınırlıysa $F = \log$ alabiliriz. Özdeğerlerin çarpımı $D_n(a)$'dır, dolayısıyla $\frac1n \log D_n(a) \to \int \log a \, dm$'dir. Bu, birinci limit teoremindeki $D_n(a)^{1/n}$ limitinin ikinci bir yolla ispatıdır. Yeni ispat oranların limitini vermez ve $a$ için bir alt sınır gerektirir.

::: example ex:tplz-second-difference (İkinci fark)
$a = 2 - z - \frac1z$ olsun; o zaman $a(e^{i\theta}) = 2 - 2\cos\theta$'dır. $1 \le j \le n$ için $\varphi = \frac{j\pi}{n+1}$ olsun ve $x$, $k = 1, \dots, n$ için elemanları $x_k = \sin(k\varphi)$ olan vektör olsun. $x_0 = 0$ ve $x_{n+1} = \sin(j\pi) = 0$ koyarız. O zaman $1 \le k \le n$ için
$$ - x_{k-1} + 2x_k - x_{k+1} = 2x_k - 2 \sin(k\varphi) \cos\varphi = (2 - 2\cos\varphi) \, x_k . $$
Demek ki $x$, $T_n(a)$'nın bir özvektörüdür ve $n$ özdeğer şunlardır:
$$ \lambda_j^{(n)} = 2 - 2\cos\frac{j\pi}{n+1} = 4 \sin^2 \frac{j\pi}{2(n+1)} , \qquad j = 1, \dots, n . $$ {#eq:tplz-second-difference}
Bunlar $a$'nın, çemberin üst yarısının eşit aralıklı noktalarındaki değerleridir. Bu sembol için @eq:tplz-distribution, bir Riemann toplamının $\frac1\pi \int_0^\pi F(2 - 2\cos\theta) \, d\theta$'ya yakınsadığını söyler. Simetri gereğince bu, $F(a)$'nın bütün çember üzerindeki ortalamasıdır.

En büyük özdeğer $4 - 4\sin^2 \frac{\pi}{2(n+1)}$'dir. Sembolün maksimumu olan 4'e uzaklığı yaklaşık $\frac{\pi^2}{n^2}$'dir. Maksimumu pürüzsüz olan başka semboller için uzaklık aynı mertebededir (@exr:tplz-largest-eigenvalue).
:::

::: pitfall pit:tplz-complex (Karmaşık semboller)
Teorem karmaşık semboller için yanlıştır. $T_n(z)$'nin bütün özdeğerleri 0'dır, çünkü matris, köşegeninde sıfırlar olan bir üçgensel matristir. $F(w) = |w|^2$ için @eq:tplz-distribution eşitliğinin sol tarafı 0'dır, ama $|z|^2$'nin ortalaması 1'dir. @lem:tplz-traces yine doğrudur: kuvvetlerin izleri 0'dır, $k \ge 1$ için $z^k$'nin ortalaması da 0'dır. İspat Weierstrass teoreminde durur, çünkü $w$'nin polinomları bir disk üzerinde $|w|^2$ gibi bir fonksiyona yaklaşmaz.
:::

::: check chk:tplz-eigenvalues
1. Ölçüsü $\frac14$ olan bir yay üzerinde $a = 1$ ve başka yerde $a = 0$ olsun. $T_{1000}(a)$'nın yaklaşık kaç özdeğeri $\frac12$'den büyüktür?
2. $a(e^{i\theta}) = 2\cos\theta$ için $T_n(a)$'nın özdeğerlerinin karelerinin ortalaması hangi sayıya yakınsar? $\operatorname{tr} T_n(a)^2$'nin kesin değeriyle karşılaştırın.
3. Dağılım teoreminin ispatında $a$'nın gerçek değerli olması nerede kullanılır?
:::
