---
title: "Eski sistemlerden yeni sistemler"
source: content/N16-ergodic-theory/01-measure-preserving/06-mps-constructions.md
source_hash: "2dc5ac70"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki $(X, \mathcal{B}, \mu, T)$ ve $(Y, \mathcal{C}, \nu, S)$ sisteminin bir çarpımı vardır: $X \times Y$ üzerinde, N6'nın $\mu \otimes \nu$ olarak yazdığı $\mu \times \nu$ çarpım ölçüsüyle birlikte $(x, y) \mapsto (Tx, Sy)$ dönüşümü. Her $A \times B$ dikdörtgeninin ölçüsünü korur ve dikdörtgenler bir π-sistemi oluşturur. Şimdi $Y$ üzerindeki dönüşüm $x$'e bağlı olsun.

::: definition def:mps-skew (Çarpık çarpım)
$(X, \mathcal{B}, \mu, T)$ bir sistem ve $(Y, \mathcal{C}, \nu)$ bir olasılık uzayı olsun. Her $x \in X$ için $S_x : Y \to Y$, $\nu$'yü koruyan bir dönüşüm olsun ve $(x, y) \mapsto S_x y$ ölçülebilir olsun. $X \times Y$'nin $F(x, y) = (Tx, S_x y)$ dönüşümüne, $T$'nin $S_x$ dönüşümleriyle **çarpık çarpım**ı (skew product) denir.
:::

::: proposition prop:mps-skew (Çarpık çarpımlar çarpım ölçüsünü korur)
$F$ çarpık çarpımı $\mu \times \nu$'yü korur.
:::

::: proof
$f \ge 0$, $X \times Y$ üzerinde ölçülebilir olsun. @thm:fub-tonelli gereğince önce $y$ üzerinden integral alırız. $S_x$ dönüşümü $\nu$'yü korur, dolayısıyla
$$ \int_X \int_Y f(Tx, S_x y) \, d\nu(y) \, d\mu(x) = \int_X \int_Y f(Tx, y) \, d\nu(y) \, d\mu(x) = \int_X \int_Y f(x, y) \, d\nu(y) \, d\mu(x) . $$
Son adım, $T$'nin $\mu$'yü korumasını kullanır. Şimdi @prop:mps-integral önermesini uygulayın.
:::

::: example ex:mps-skew (Bir yörüngede kareler)
$\mathbb{T}^2$ üzerindeki $F(x, y) = (x + \alpha, y + x)$ dönüşümü, bir dönmenin dönmelerle bir çarpık çarpımıdır, dolayısıyla $m$'yi korur. $F^n(x, y)$'nin ikinci koordinatı $y + n x + \frac{n(n-1)}{2} \alpha$'dır (@fig:mps-skew). Bölüm 5 böyle dönüşümleri, $n^2 \alpha$ sayılarını $1$ modülünde incelemek için kullanır.
:::

::: figure fig:mps-skew {fig=n16-mps-skew width=0.95}
$\alpha = \sqrt 2 - 1$ ile $(x, y) \mapsto (x + \alpha, y + x)$ çarpık çarpımı. Solda: $(0, 0)$'ın yörüngesinin ilk $12$ noktası, sıralarıyla. Sağda: ilk $1200$ nokta.
:::

::: definition def:mps-factor (Çarpan)
$(X, \mathcal{B}, \mu, T)$ ve $(Y, \mathcal{C}, \nu, S)$ sistemler olsun. Birinciden ikinciye bir çarpan dönüşümü, $\mu(X') = 1$ ve $TX' \subseteq X'$ olan bir $X' \in \mathcal{B}$ kümesi üzerinde, $\varphi_* \mu = \nu$ olan ve şu eşitliği sağlayan ölçülebilir bir $\varphi : X' \to Y$ dönüşümüdür:
$$ \varphi(Tx) = S \varphi(x) \qquad \text{şu noktalar için: } x \in X' . $$ {#eq:mps-factor}
Bir çarpan dönüşümünün hedefine **sistemin çarpanı** (factor of a system) denir: $Y$, $X$'in bir çarpanıdır ve $X$, $Y$'nin bir genişlemesidir deriz.
:::

$Y$ standartsa ve $\varphi$, $X$ üzerinde $\varphi_*\mu = \nu$ olacak biçimde ölçülebilirse @eq:mps-factor eşitliğinin hemen her yerde geçerli olması yeter. O zaman $D = \{ x : \varphi(Tx) = S\varphi(x) \}$ kümesi ölçülebilirdir ve $X' = \bigcap_{n \ge 0} T^{-n} D$ alırız. Birinci koordinat, her çarpımın ve her çarpık çarpımın bir çarpan dönüşümüdür. @prop:mps-digits içindeki basamak dönüşümü, para atışı kaydırmasından ikiye katlama dönüşümüne bir çarpan dönüşümüdür.

## Bir sistemi tersinir yapmak

İkiye katlama dönüşümünün bir adımından sonra $x$'in ilk basamağı kaybolur. $x$ noktasının yerine noktaların bütün bir geçmişini koyarsak geçmişi koruyabiliriz.

::: theorem thm:mps-natural-extension (Doğal genişleme)
$(X, \mathcal{B}, \mu, T)$ standart bir sistem olsun. $\widehat{X}$, her $i \ge 0$ için $T x_{i+1} = x_i$ olan $\widehat{x} = (x_0, x_1, x_2, \dots) \in X^{\mathbb{N}}$ geçmişlerinin kümesi olsun. $\widehat{T}(x_0, x_1, \dots) = (T x_0, x_0, x_1, \dots)$ ve $\varphi(\widehat{x}) = x_0$ olsun.

1. $\widehat{X}$'in Borel kümeleri üzerinde, her $n \ge 0$ ve her $B \in \mathcal{B}$ için $\widehat{\mu} \{ \widehat{x} : x_n \in B \} = \mu(B)$ olan tek bir $\widehat{\mu}$ olasılığı vardır.
2. $(\widehat{X}, \widehat{\mu}, \widehat{T})$ sistemi standarttır ve tersinirdir; $\varphi$, $X$'e bir çarpan dönüşümüdür.
3. $n \ge 0$ ve $B \in \mathcal{B}$ olmak üzere $\widehat{T}^n \varphi^{-1}(B)$ kümeleri, $\widehat{X}$'in Borel kümelerini üreten bir π-sistemi oluşturur.
4. $\psi$, tersinir bir $(Z, \lambda, S)$ sisteminden $X$'e bir çarpan dönüşümü olsun. O zaman $Z$'den $\widehat{X}$'e, hemen her yerde $\varphi \circ \Psi = \psi$ olan bir $\Psi$ çarpan dönüşümü vardır.
:::

$\widehat{X}$ sistemi, $X$'in **doğal genişleme**sidir (natural extension). Madde 4 gereğince $X$'in üstündeki en küçük tersinir sistemdir.

::: proof
$X$, kompakt $K$ metrik uzayının bir Borel kümesi olsun. $K^{\mathbb{N}}$ çarpımı kompakt ve metriktir.

*Teklik ve madde 3.* $n \le l$ için $\widehat{X}$ üzerinde $x_n = T^{l-n} x_l$'dir. Demek ki $\{ x_n \in B \} \cap \{ x_l \in C \} = \{ x_l \in T^{-(l-n)}B \cap C \}$'dir ve $\{ x_n \in B \}$ kümeleri bir π-sistemi oluşturur. Bu, $\widehat{X}$'in Borel kümelerini üretir, çünkü bunlar koordinatlardan gelir. @thm:salg-uniqueness gereğince en çok bir $\widehat{\mu}$ vardır. $\widehat{T}$'nin tersi birinci koordinatı siler, dolayısıyla $\widehat{T}^n \varphi^{-1}(B) = \{ x_n \in B \}$'dir.

*Varlık.* $F$, $K^{\mathbb{N}}$ üzerinde yalnızca $x_0, \dots, x_n$ koordinatlarına bağlı sürekli bir fonksiyon olsun. Şunu tanımlayın:
$$ \Lambda F = \int_X F(T^n x, T^{n-1} x, \dots, Tx, x) \, d\mu(x) . $$ {#eq:mps-lambda}
$F$'yi $x_0, \dots, x_{n+1}$'in bir fonksiyonu olarak görürsek integralin içindeki fonksiyonun $T$ ile bileşkesi alınır ve $T$, $\mu$'yü koruduğundan integral aynıdır. Demek ki $\Lambda F$ iyi tanımlıdır. Bu türden $F$ fonksiyonları, bütün $n$'ler için, sabitleri içeren ve noktaları ayıran bir cebir oluşturur. @thm:sw-stone-weierstrass gereğince bu cebir $C(K^{\mathbb{N}})$'de yoğundur. $\Lambda$ fonksiyoneli doğrusal ve pozitiftir, $\Lambda 1 = 1$ ve $\lvert \Lambda F \rvert \le \lVert F \rVert_\infty$'dur, dolayısıyla $C(K^{\mathbb{N}})$ üzerinde pozitif bir fonksiyonele genişler. @thm:rmk-riesz gereğince bu, $K^{\mathbb{N}}$ üzerindeki bir $\widehat{\mu}$ olasılığının integralidir.

Her $n$ için $(x_0, \dots, x_n)$ koordinatlarının $\widehat{\mu}$ altındaki dağılımı, $(T^n x, \dots, Tx, x)$'in $\mu$ altındaki dağılımıyla aynıdır, çünkü $K^{n+1}$ üzerindeki iki dağılım sürekli fonksiyonlar için aynı integralleri verir. Demek ki hemen hemen kesin olarak bütün $i$'ler için $x_i \in X$'tir. $\{ (u, v) \in X \times X : u = Tv \}$ kümesi bir Borel kümesidir, çünkü $u$ ile $Tv$'nin uzaklığı bir Borel fonksiyonudur. Demek ki hemen hemen kesin olarak bütün $i$'ler için $x_i = T x_{i+1}$'dir. Bu, $\widehat{X}$'in ölçüsü $1$ olan bir Borel kümesi olduğu anlamına gelir. $x_n$'nin dağılımı $\mu$'dür ve madde 1 ispatlanmıştır.

*Madde 2.* $\widehat{T}$ dönüşümü ve tersi ölçülebilirdir. $n \ge 1$ için $\{ x_n \in B \}$'nin $\widehat{T}$ altındaki ters görüntüsü $\{ x_{n-1} \in B \}$'dir, $n = 0$ için ise $\{ x_0 \in T^{-1}B \}$'dir. İkisinin de ölçüsü $\mu(B)$'dir. @prop:mps-pi-system gereğince $\widehat{T}$, $\widehat{\mu}$'yü korur. $\varphi \circ \widehat{T} = T \circ \varphi$ ve $\varphi_*\widehat{\mu} = \mu$ bağıntıları tanım gereğince geçerlidir.

*Madde 4.* $\psi$, $Z'$ üzerinde tanımlı olsun ve $S$, ölçüsü $1$ olan $Z_1$ kümesinin birebir örten bir dönüşümü olsun. $Z'' = \bigcap_{n \in \mathbb{Z}} S^n(Z' \cap Z_1)$ kümesinin ölçüsü $1$'dir ve $SZ'' = Z''$'dür. $z \in Z''$ için $\Psi(z) = (\psi(z), \psi(S^{-1}z), \psi(S^{-2}z), \dots)$ koyun. $T \psi(S^{-i-1}z) = \psi(S^{-i}z)$ eşitliğinden $\Psi(z) \in \widehat{X}$ ve $\Psi(Sz) = \widehat{T}\Psi(z)$ olduğunu görürüz. $\Psi_*\lambda$ ölçüsü $\{ x_n \in B \}$'ye $\lambda \{ \psi(S^{-n}z) \in B \} = \mu(B)$ değerini verir. Madde 1 gereğince bu ölçü $\widehat{\mu}$'dür.
:::

İkiye katlama dönüşümünün doğal genişlemesinin bir $\widehat{x}$ noktası, geçmişe doğru her adım için bir ikili basamakla birlikte bir $x_0$ noktasıdır, çünkü $x_{i+1}$, $\frac{x_i}{2}$ ya da $\frac{x_i + 1}{2}$'dir. Bu basamakları ikinci bir $y$ koordinatına koyun. Bu, $[0, 1)^2$'nin $B$ *fırıncı dönüşümü*nü verir (burada $B$ bir küme değil, bir dönüşümdür):
$$ B(x, y) = \left( 2x \bmod 1 , \ \frac{y + \lfloor 2x \rfloor}{2} \right) . $$ {#eq:mps-baker}
Kareyi genişliğinin iki katına uzatır, yüksekliğinin yarısına indirir, keser ve sağ yarıyı sol yarının üstüne koyar (@fig:mps-baker).

::: figure fig:mps-baker {fig=n16-mps-baker width=0.95}
Fırıncı dönüşümünün iki adımı. Karenin sol yarısı gölgelidir. Alanı $\frac12$ kalır.
:::

::: proposition prop:mps-baker (Fırıncı dönüşümü)
Fırıncı dönüşümü, $[0, 1)^2$'nin $m$'yi koruyan birebir örten bir dönüşümüdür. $z \in [0, 1)^2$ için $\Phi(z)_n$, $B^{-n}z$'nin birinci koordinatı olsun. O zaman $\Phi$, $[0, 1)^2$'den ikiye katlama dönüşümünün doğal genişlemesine birebir bir dönüşümdür, bir çarpan dönüşümüdür ve görüntüsü tam ölçülüdür. Demek ki fırıncı dönüşümü, sıfır ölçülü kümeler farkıyla, bu doğal genişlemedir.
:::

@exr:mps-baker ispatı ister.

::: check chk:mps-constructions
1. Bir sistemin bir çarpanının bir çarpanının, sistemin bir çarpanı olduğunu gösterin.
2. Zaten tersinir olan bir sistemin doğal genişlemesini betimleyin.
3. $p$'nin tek yönlü Bernoulli kaydırmasının doğal genişlemesi hangi sistemdir?
:::
