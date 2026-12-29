---
title: Güçlü limit teoremi
source: content/N24-integral-equations/10-toeplitz-szego/08-tplz-strong-szego.md
source_hash: "0cd48ed7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birinci limit teoremi $D_{n+1}/D_n$'nin limitini verir. Determinantların kendileri daha ince bilgi taşır. Baştaki sembol için $D_n / 2^n$'nin limiti $\frac43$'tür, $|1 - z|^2$ için ise aynı $D_n / G^n = n + 1$ oranının limiti yoktur. Bu kısım, sembolün Fourier katsayıları yeterince küçük olan bir logaritması varsa $D_n / G^n$'nin limitini bulur.

## Logaritması olan semboller

$b$, $\mathbb{T}$ üzerinde şunları sağlayan bir fonksiyon olsun:
$$ \sum_{k \in \mathbb{Z}} |b_k| < \infty \qquad \text{ve} \qquad \sum_{k \in \mathbb{Z}} |k| \, |b_k|^2 < \infty . $$ {#eq:tplz-smooth}
Birinci koşul gereğince $b$ süreklidir (@thm:fser-absolute-convergence). İkinci türevi sürekli olan bir fonksiyon ikisini de sağlar, çünkü o zaman $|b_k| \le \frac{C}{k^2}$'dir. $\mathcal{W}$, böyle bütün fonksiyonların kümesi olsun; normu şudur:
$$ \lVert b \rVert_{\mathcal{W}} = \sum_k |b_k| + \Big( \sum_k |k| \, |b_k|^2 \Big)^{1/2} . $$

::: lemma lem:tplz-algebra (Bir sembol cebiri) {lean="none: the library does not have this algebra of functions on the circle"}
$b, c \in \mathcal{W}$ ise $bc \in \mathcal{W}$ ve $\lVert bc \rVert_{\mathcal{W}} \le \lVert b \rVert_{\mathcal{W}} \lVert c \rVert_{\mathcal{W}}$'dir. Ayrıca $e^b \in \mathcal{W}$'dir.
:::

::: proof
Çarpımın katsayıları $(bc)_k = \sum_l b_l c_{k-l}$'dir. Demek ki $\sum_k |(bc)_k| \le \sum_l |b_l| \cdot \sum_l |c_l|$'dir. $\sqrt{|k|} \le \sqrt{|l|} + \sqrt{|k - l|}$ olduğundan
$$ \sqrt{|k|} \, |(bc)_k| \le \sum_l \sqrt{|l|} \, |b_l| \, |c_{k-l}| + \sum_l |b_l| \, \sqrt{|k-l|} \, |c_{k-l}| . $$
Sağdaki her toplam, $\ell^1$'deki bir dizi ile $\ell^2$'deki bir dizinin evrişimidir. $\ell^2$'deki üçgen eşitsizliği gereğince $\ell^2$'deki normu en çok iki normun çarpımıdır. $\beta_1 = \sum_k |b_k|$ ve $\beta_2 = \big( \sum_k |k| |b_k|^2 \big)^{1/2}$, $c$ için de $\gamma_1$ ve $\gamma_2$ ile şunu elde ederiz:
$$ \lVert bc \rVert_{\mathcal{W}} \le \beta_1 \gamma_1 + \beta_2 \gamma_1 + \beta_1 \gamma_2 \le (\beta_1 + \beta_2)(\gamma_1 + \gamma_2) . $$
Demek ki $\lVert b^n \rVert_{\mathcal{W}} \le \lVert b \rVert_{\mathcal{W}}^n$'dir. $\mathcal{W}$ uzayı tamdır, çünkü ağırlıklı bir dizi uzayıdır. Buradan $\sum_n \frac{b^n}{n!}$ serisi $\mathcal{W}$'de yakınsar. Seri $e^b$'ye düzgün de yakınsar, dolayısıyla $e^b \in \mathcal{W}$'dir.
:::

Şimdi $b \in \mathcal{W}$ ile $a = e^b$ olsun. $b$'yi ortalamasına ve iki yarıya ayırır, sonra üstellerini alırız:
$$ b_+ = \sum_{k \ge 1} b_k z^k , \quad b_- = \sum_{k \ge 1} b_{-k} z^{-k} , \qquad a_+ = e^{b_+} , \quad a_- = e^{b_-} , \quad G = e^{b_0} , \qquad a = G \, a_- \, a_+ . $$ {#eq:tplz-factors}
$b_+$ ve $a_+^{\pm 1} = e^{\pm b_+}$ fonksiyonları $H^\infty$'dadır, çünkü $H^\infty$'daki fonksiyonların çarpımları $H^\infty$'dadır ve üstel seri düzgün yakınsar. Aynı biçimde $\overline{b_-}$ ve $\overline{a_-^{\pm 1}}$, $H^\infty$'dadır. Bütün bu fonksiyonların ortalaması 1 ya da 0'dır: $(a_\pm^{\pm 1})_0 = 1$ ve $(b_\pm)_0 = 0$.

::: pitfall pit:tplz-no-log (Sıfırı olmayan bir sembol bir üstel olmak zorunda değildir)
$z$ fonksiyonu çember üzerinde süreklidir ve sıfırı yoktur, ama sürekli bir $b$ ile $e^b$ değildir. Böyle bir $b$, $i\theta$ artı bir sabit olurdu ve bu, bir turdan sonra $2\pi i$ kadar sıçrar. Güçlü limit teoremi bu tür semboller için geçerli değildir. $a = z \big( \frac52 - z - \frac1z \big)$ için determinantlar $D_n(a) = (-1)^n$'dir (@exr:tplz-winding-one). $z$ çarpanının mutlak değeri 1'dir, ama $2^n$ gibi büyümeyi yok eder.
:::

## Teorem

::: theorem thm:tplz-strong-szego (Szegő'nün güçlü limit teoremi) {lean="none: the library has no Toeplitz determinants of a symbol and no determinants of operators"}
$\sum_k |b_k| < \infty$ ve $\sum_k |k| \, |b_k|^2 < \infty$ ile $a = e^b$ olsun. O zaman
$$ \lim_{n \to \infty} \frac{D_n(a)}{G^n} = \exp \Big( \sum_{k=1}^{\infty} k \, b_k \, b_{-k} \Big) , \qquad G = e^{b_0} . $$ {#eq:tplz-strong-szego}
:::

::: proof
Fikir şudur: $a_+$ ve $a_-$ çarpanları, köşegeninde 1 sayısı olan üçgensel matrisler verir. $T(a)$'nın matrisini bunların tersleriyle doğru yanlardan çarparsak çarpımın köşesi köşelerin çarpımıdır ve determinant değişmez. Yeni operatör, birim operatör artı iz sınıfı bir operatördür ve dört üstelin çarpımıdır.

*Adım 1: çarpanlar.* $X = T(b_+)$ ve $Y = T(b_-)$ olsun. $H^\infty$'daki fonksiyonlar için Toeplitz operatörü çarpmadır, dolayısıyla $T(b_+^n) = X^n$'dir. Üstel seri düzgün yakınsar, dolayısıyla $T(a_+^{\pm 1}) = e^{\pm X}$'tir. @prop:tplz-product önermesinin ikinci durumu gereğince ayrıca $T(b_-^n) = Y^n$ ve $T(a_-^{\pm 1}) = e^{\pm Y}$'dir. $a_-$, $1$ ve $a_+$ sembolleri için @eq:tplz-three-factors ile şunu elde ederiz:
$$ T(a) = G \, T(a_-) \, T(a_+) = G \, e^{Y} e^{X} . $$ {#eq:tplz-ul}
Şöyle olsun:
$$ A = \frac1G \, T(a_+^{-1}) \, T(a) \, T(a_-^{-1}) = e^{-X} e^{Y} e^{X} e^{-Y} . $$ {#eq:tplz-four}

*Adım 2: köşeler.* $\Pi_n$, $H^2$'nin, derecesi $n$'den küçük polinomlar üzerine izdüşümü olsun. $L = T(a_+^{-1})$'in matrisi, köşegeninde 1 olan bir alt üçgensel matristir. İlk $n$ satırında yalnızca ilk $n$ sütun sıfırdan farklıdır, dolayısıyla $\Pi_n L = \Pi_n L \Pi_n$'dir. $U = T(a_-^{-1})$'in matrisi, köşegeninde 1 olan bir üst üçgensel matristir ve $U \Pi_n = \Pi_n U \Pi_n$'dir. Buradan
$$ \Pi_n A \Pi_n = \frac1G \, (\Pi_n L \Pi_n) (\Pi_n T(a) \Pi_n) (\Pi_n U \Pi_n) . $$
Birinci ve üçüncü matrisin determinantı 1'dir. Demek ki
$$ \det (\Pi_n A \Pi_n) = \frac{D_n(a)}{G^n} , $$ {#eq:tplz-corner-det}
burada determinant, $n$ boyutlu bir matrisinkidir.

*Adım 3: komütatör.* $\overline{b_-} \in H^\infty$ ve $b_+ \in H^\infty$ olduğundan @prop:tplz-product şunu verir:
$$ T(b_-) T(b_+) = T(b_- b_+) , \qquad T(b_+) T(b_-) = T(b_+ b_-) - H(b_+) H(\tilde b_-) . $$
Demek ki $YX - XY = H(b_+) H(\tilde b_-)$'dir. @prop:tplz-hankel-compact ve @eq:tplz-smooth gereğince iki çarpan da Hilbert-Schmidt operatörüdür. İz, @eq:tplz-product-trace gereğince $\sum_{k \ge 1} k \, b_k b_{-k}$'dir.

*Adım 4: limit.* @thm:tplz-exponentials gereğince $A - I$ iz sınıfı bir operatördür ve $\det A = \exp \sum_{k \ge 1} k \, b_k b_{-k}$'dir. @thm:fdet-trace-class-determinant teoreminin 1. maddesi gereğince $\det(\Pi_n A \Pi_n) \to \det A$'dır. @eq:tplz-corner-det ile birlikte iddia budur.
:::

Bu teoreme **Szegő'nün güçlü limit teoremi** (strong limit theorem of Szegő) denir. $a$'nın sürekli iki logaritması, $m$ bir tam sayı olmak üzere, bir $2\pi i m$ sabiti kadar farklıdır. Demek ki $G$ ve limit, $b$'nin seçimine bağlı değildir. Teoremi operatörlerle ilk ispatlayan Harold Widom'dur [@widom1976]. Yukarıdaki ispat, [@deiftitskrasovsky2013] derlemesinin betimlediği, Estelle Basor ile William Helton'ın daha basit bir biçimini izler. @fig:tplz-triangular, adım 2'de üç çarpanlı bir çarpımın $n$ boyutlu köşesinin neden köşelerin çarpımı olduğunu gösterir.

::: figure fig:tplz-triangular {fig=n24-tplz-triangular width=0.95}
Adım 2'deki üç çarpan: $T(a_+^{-1})$'in alt üçgensel matrisi, $T(a)$'nın matrisi ve $T(a_-^{-1})$'in üst üçgensel matrisi. Kalın kareler $n$ boyutlu köşelerdir. Soldaki ilk $n$ satır ve sağdaki ilk $n$ sütun, ortadaki matrisin yalnızca köşesiyle karşılaşır.
:::

@eq:tplz-ul içindeki sıra çok önemlidir. Üst üçgensel $T(a_-)$ operatörü solda durur. Alt üçgensel çarpanın solda olduğu $T(a_+) T(a_-)$ çarpımında köşe, köşelerin çarpımıdır ve determinantı her $n$ için tam olarak 1'dir. Bu, bir matrisin yok etme yöntemiyle alışılmış çarpanlara ayrılmasıdır. Ama $G \, T(a_+) T(a_-)$, $T(a)$ değildir. Teoremdeki üs, sıranın ne kadar önemli olduğunu ölçer. Üs, iki çarpanın $X = T(b_+)$ ve $Y = T(b_-)$ logaritmalarının $YX - XY$ komütatörünün izidir.

::: algorithm alg:tplz-constants (Güçlü limit teoreminin sabitleri)
Girdi: $b = \log a$'nın $b_k$ Fourier katsayısını döndüren bir `b` fonksiyonu ve terim sayısı. Çıktı: $G = e^{b_0}$ ve @eq:tplz-strong-szego içindeki limit. Bu, `examples/N24/toeplitz` paketinin `Constants` fonksiyonudur.

```go file=examples/N24/toeplitz/toeplitz.go region=constants
sum := complex(0, 0)
for k := 1; k <= terms; k++ {
    sum += complex(float64(k), 0) * b(k) * b(-k)
}
return cmplx.Exp(b(0)), cmplx.Exp(sum)
```
:::

## Üç sembol

Baştaki $\frac52 - z - \frac1z$ sembolü için @sec:tplz-opening kısmında $b_0 = \log 2$ ve $b_k = - \frac{2^{-|k|}}{|k|}$ bulduk. İki koşul da sağlanır ve $D_n / 2^n$'nin limiti $\exp \sum_{k \ge 1} \frac{4^{-k}}{k} = \frac43$'tür. Demek ki baştaki iki sorunun da bir cevabı vardır.

::: example ex:tplz-exponential-symbol (Determinantların limiti olarak e sayısı)
$a(z) = e^{z + 1/z}$ olsun. Burada $b_1 = b_{-1} = 1$'dir ve öteki bütün $b_k$'ler 0'dır. Demek ki $G = 1$'dir ve $D_n(a)$'nın limiti $e^1 = 2.718281828\dots$'dir. İki üstel serinin çarpımı $a_k = \sum_{m \ge 0} \frac{1}{m! \, (m + |k|)!}$ elemanlarını verir. $A$ operatörü @ex:tplz-four-shifts içindeki operatördür.

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| $D_n(a)$ | 2.27959 | 2.66638 | 2.71486 | 2.71814 | 2.718278 | 2.7182817 |
| $e - D_n(a)$ | $4.4 \cdot 10^{-1}$ | $5.2 \cdot 10^{-2}$ | $3.4 \cdot 10^{-3}$ | $1.4 \cdot 10^{-4}$ | $4.1 \cdot 10^{-6}$ | $8.6 \cdot 10^{-8}$ |

Determinantlar, $0 < q < 1$ olan her $q^n$ kuvvetinden daha hızlı yakınsar.
:::

::: example ex:tplz-constant-determinants (Değişmeyen determinantlar)
$a = \frac{1}{|1 - z/2|^2}$ olsun. Geometrik seriden $a_k = \frac43 \, 2^{-|k|}$'dir; örneğin $a_0 = \sum_{k \ge 0} 4^{-k} = \frac43$'tür. Şimdi $k \ne 0$ için $b_k = \frac{2^{-|k|}}{|k|}$ ve $b_0 = 0$'dır. Demek ki $G = 1$'dir ve güçlü limit teoremi $\frac43$ limitini verir. Burada her $n \ge 1$ için determinantlar $D_n(a) = \frac43$'tür. Gerçekten, $n \ge 1$ için @lem:tplz-least içinde $q = 1 - \frac z2$ polinomu kullanılabilir ve $\int |q|^2 a \, dm = 1$'dir. $D_{n+1}/D_n$ oranı en az $G(a) = 1$'dir, dolayısıyla 1'dir. Ayrıca $D_1 = a_0 = \frac43$'tür.
:::

Gerçek değerli bir $b$ fonksiyonu için $b_{-k} = \overline{b_k}$'dir. O zaman $a > 0$'dır ve limit $\exp \sum_{k \ge 1} k |b_k|^2 \ge 1$'dir. @lem:tplz-least ve @thm:tplz-first-szego gereğince $D_{n+1}/D_n$ oranları en az $G$'dir. Demek ki $D_n / G^n$ sayıları hiç azalmaz ve, @fig:tplz-ratios içindeki gibi, limite yakınsar.

## Kesin bir formül

Alexei Borodin ile Andrei Okounkov, limit teoreminin sonlu $n$ için görünür olduğu bir özdeşlik buldu [@borodinokounkov2000]. Jeffrey Geronimo ile Kenneth Case'in onlardan önce bu türden bir formülü vardı [@geronimocase1979].

::: theorem thm:tplz-borodin-okounkov (Borodin ve Okounkov) {lean="none: the library has no Toeplitz determinants of a symbol, and the book states the theorem without a proof"}
$a = e^b$ @thm:tplz-strong-szego teoremindeki gibi olsun ve $E = \exp \sum_{k \ge 1} k \, b_k b_{-k}$ olsun. $c = \frac{a_-}{a_+}$ ve $d = \frac{a_+}{a_-}$ olsun ve $Q_n = I - \Pi_n$ olsun. O zaman her $n \ge 1$ için
$$ D_n(a) = G^n \, E \, \det \big( I - Q_n H(c) H(\tilde d) Q_n \big) . $$ {#eq:tplz-borodin-okounkov}
:::

Bunu ispatlamıyoruz, ama nereden geldiğini görebiliriz. $A$'nın tersi $e^{Y} e^{-X} \cdot e^{-Y} e^{X} = T(c) \, T(d)$'dir. @prop:tplz-product ve $cd = 1$ gereğince bu $I - H(c) H(\tilde d)$'dir. Tersinir bir $A$ matrisi için $A$'nın köşesi ile $A^{-1}$'in karşı köşesi, $\det \Pi_n A \Pi_n = \det A \cdot \det Q_n A^{-1} Q_n$ özdeşliğiyle bağlıdır. Bunu $A$ operatörümüze uygularsak sol taraf $D_n / G^n$'dir ve $\det A = E$'dir.

Formül hatanın büyüklüğünü de verir. $Q_n H(c) H(\tilde d) Q_n$ operatörü yalnızca $k > n$ olan $c_k$ ve $d_{-k}$ katsayılarını içerir. $e^{z + 1/z}$ sembolü için bunlar $\frac{1}{k!}$ gibi azalır. Bu, @ex:tplz-exponential-symbol içindeki tablonun son satırını açıklar. $H(c) H(\tilde d)$'nin bu parçadaki izinin en büyük terimi $c_{n+1} d_{-(n+1)}$'dir, dolayısıyla $e - D_n$ yaklaşık $\frac{e}{((n+1)!)^2}$'dir. $n = 5$ için bu $5.2 \cdot 10^{-6}$'dır, tabloda ise $4.1 \cdot 10^{-6}$ vardır.

::: check chk:tplz-strong-szego
1. Teorem, $x, y \in \mathbb{C}$ ile $a = e^{xz + y/z}$ için ne söyler? Hangi $x, y$ için limit 1'dir?
2. $T(a_+)$ ile $T(a_-)$'nin matrislerinden hangisi alt üçgenseldir? $a_+ = 1 - \frac z2$ ve $a_- = 1 - \frac{1}{2z}$ için 2 boyutlu iki köşenin çarpımını iki sırada da hesaplayın. Çarpımlardan biri, baştaki sembol için $\frac12 T_2(a)$'ya eşit midir?
3. Teorem $a = |1 - z|^2$'ye uygulanabilir mi?
:::
