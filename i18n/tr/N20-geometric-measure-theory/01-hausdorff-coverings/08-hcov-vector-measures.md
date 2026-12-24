---
title: Vektör ölçüler ve limitleri
source: content/N20-geometric-measure-theory/01-hausdorff-coverings/08-hcov-vector-measures.md
source_hash: "59d5f7b7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım bir Radon ölçüsüne bir yön ekler. Amaç kompaktlıktır: böyle ölçülerden oluşan sınırlı bir dizinin yakınsak bir alt dizisi vardır. Bölüm 6, 9 ve 10 bu adımla başlar.

## Yönü olan ölçüler

::: definition def:hcov-vector-measure (Vektör Radon ölçüsü)
$\Omega \subset \mathbb{R}^n$ açık olsun. $\Omega$ üzerinde değerleri $\mathbb{R}^N$ içinde olan bir **vektör Radon ölçüsü** (vector Radon measure), $\Omega$ içinde kapanışı kompakt olan her $B$ Borel kümesine bir $\nu(B) \in \mathbb{R}^N$ vektörü veren bir $\nu$ dönüşümüdür. $B$, ayrık $B_1, B_2, \dots$ Borel kümelerinin birleşimi ise $\nu(B) = \sum_j \nu(B_j)$ olur. Bu ölçünün *toplam değişimi* şu fonksiyondur:
$$ |\nu|(B) = \sup \sum_j |\nu(B_j)| $$ {#eq:hcov-variation}
Bu fonksiyon $B \subset \Omega$ Borel kümeleri üzerinde tanımlıdır. Supremum, $\Omega$ içinde kapanışı kompakt olan ayrık $B_j \subset B$ Borel kümelerinin bütün sayılabilir aileleri üzerinden alınır.
:::

Örneğin her kompakt $K \subset \Omega$ için $\int_K |g| \, dx < \infty$ ise $\nu(B) = \int_B g \, dx$ bir vektör Radon ölçüsüdür. Doğru üzerinde $g(x) = \operatorname{sign} x$ için bir $\nu(\mathbb{R})$ değeri yoktur. $B$'nin kapanışının kompakt olması bu yüzden gerekir.

::: proposition prop:hcov-polar (Kutupsal biçim)
$\nu$, $\Omega$ üzerinde bir vektör Radon ölçüsü olsun. O zaman $|\nu|$ bir Radon ölçüsüdür ve öyle bir $\sigma \colon \Omega \to \mathbb{R}^N$ Borel fonksiyonu vardır ki $|\sigma| = 1$ olur ve şu eşitlik sağlanır:
$$ \nu(B) = \int_B \sigma \, d|\nu| $$ {#eq:hcov-polar}
Bu eşitlik, $\Omega$ içinde kapanışı kompakt olan her $B$ Borel kümesi için geçerlidir. Böyle iki fonksiyon $|\nu|$'ye göre hemen her yerde eşittir.
:::

::: proof
$\Omega' \subset \Omega$ açık ve $\Omega$ içinde kapanışı kompakt olsun. $\nu^1, \dots, \nu^N$ bileşenleri $\Omega'$ üzerinde sonlu işaretli ölçülerdir. $\lambda$, bunların değişimlerinin toplamı olsun (@thm:radn-jordan). $\lambda$ sonlu bir ölçüdür ve @thm:radn-radon-nikodym gereğince $\nu(B) = \int_B g \, d\lambda$ ve $\int_{\Omega'} |g| \, d\lambda < \infty$ olacak şekilde bir $g$ Borel fonksiyonu vardır. Her $B \subset \Omega'$ Borel kümesi için $|\nu|(B) = \int_B |g| \, d\lambda$ olduğunu iddia ediyoruz. $\le$ eşitsizliği $|\nu(B_j)| \le \int_{B_j} |g| \, d\lambda$ eşitsizliğinden çıkar. Öbürü için $\varepsilon > 0$ olsun ve $\mathbb{R}^N$'yi çapları en çok $\varepsilon$ olan sayılabilir sayıda $Q_j$ Borel kümesine bölelim. $B_j = B \cap g^{-1}(Q_j)$ üzerinde $g$ fonksiyonu bir $q_j \in Q_j$ sabitinden en çok $\varepsilon$ kadar farklıdır. Böylece $|\nu(B_j)| \ge |q_j| \, \lambda(B_j) - \varepsilon \lambda(B_j) \ge \int_{B_j} |g| \, d\lambda - 2 \varepsilon \lambda(B_j)$ olur. $j$ üzerinden toplayalım ve $\varepsilon \to 0$ alalım. Demek ki $|\nu|$, $\Omega'$ üzerinde sonlu bir ölçüdür ve $\sigma = g / |g|$ fonksiyonu @eq:hcov-polar özelliğini taşır. $|\nu|$'nün $\{ g = 0 \}$ sıfır kümesi üzerinde $\sigma$ sabit bir birim vektör olsun.

Şimdi $\Omega_1 \subset \Omega_2 \subset \dots$, birleşimi $\Omega$ olan bu türden açık kümeler olsun ve $\Omega_0 = \varnothing$ olmak üzere $R_m = \Omega_m \setminus \Omega_{m-1}$ olsun. @eq:hcov-variation içindeki bir $B_j$ kümesini $R_m$'ler boyunca kesersek toplam azalmaz. Böylece $|\nu|(B) = \sum_m |\nu|(B \cap R_m)$ olur ve $|\nu|$ bir Radon ölçüsüdür. $R_m$ üzerinde $\Omega_m$'nin $\sigma$ fonksiyonunu alalım. $\sigma'$ ikinci bir fonksiyon ise bütün $B$'ler için $\int_B (\sigma - \sigma') \, d|\nu| = 0$ olur, dolayısıyla hemen her yerde $\sigma = \sigma'$ olur.
:::

Kompakt destekli sürekli bir dönüşüm olan $\varphi \in C_c(\Omega; \mathbb{R}^N)$ için $\int \varphi \cdot d\nu = \int \varphi \cdot \sigma \, d|\nu|$ olsun. Bu, $\varphi$'nin doğrusal bir fonksiyonudur ve en çok $\sup |\varphi| \cdot |\nu|(\operatorname{supp} \varphi)$ olur.

## Her sınırlı fonksiyonel bir ölçüdür

::: theorem thm:hcov-vector-riesz (Bir vektör ölçüyle temsil)
$L \colon C_c(\Omega; \mathbb{R}^N) \to \mathbb{R}$ doğrusal olsun. Her kompakt $K \subset \Omega$ için öyle bir $C_K$ sayısı olduğunu varsayalım ki desteği $K$ içinde olan bütün $\varphi$'ler için $|L(\varphi)| \le C_K \sup |\varphi|$ olsun. O zaman bütün $\varphi$'ler için $L(\varphi) = \int \varphi \cdot d\nu$ olan tek bir $\nu$ vektör Radon ölçüsü vardır. Her $V \subset \Omega$ açık kümesi için şu eşitlik sağlanır:
$$ |\nu|(V) = \sup \big\{ L(\varphi) : \varphi \in C_c(V; \mathbb{R}^N) , \ |\varphi| \le 1 \big\} . $$ {#eq:hcov-variation-sup}
:::

::: proof
*Adım 1: büyüklük için bir ölçü.* $f \ge 0$ olan $f \in C_c(\Omega)$ için $\lambda(f) = \sup \{ L(\varphi) : \varphi \in C_c(\Omega; \mathbb{R}^N) , \ |\varphi| \le f \}$ olsun. Bu sonludur, çünkü bütün bu $\varphi$'lerin desteği $\operatorname{supp} f$ içindedir. $c \ge 0$ için $\lambda(cf) = c \lambda(f)$ olur. $\lambda(f_1 + f_2) = \lambda(f_1) + \lambda(f_2)$ olduğunu iddia ediyoruz. $\ge$ eşitsizliği sağlanır, çünkü $|\varphi_i| \le f_i$ olması $|\varphi_1 + \varphi_2| \le f_1 + f_2$ verir. Tersine, $|\varphi| \le f_1 + f_2$ olsun. Paydanın $0$ olmadığı yerde $\varphi_i = f_i \varphi / (f_1 + f_2)$, başka yerlerde $\varphi_i = 0$ alalım. Bu dönüşümler $|\varphi_i| \le |\varphi|$ olduğu için süreklidir ve $|\varphi_i| \le f_i$ olur. Böylece $L(\varphi) = L(\varphi_1) + L(\varphi_2) \le \lambda(f_1) + \lambda(f_2)$ olur.

*Adım 2: temsil.* $\mathbb{R}^N$'nin bir $e_\alpha$ birim vektörü için $\Lambda_\alpha(f) = \lambda(f) + L(f e_\alpha)$ olsun. Bu en az $0$'dır, çünkü $|-f e_\alpha| \le f$ olur. Hem $\lambda$ hem $\Lambda_\alpha$ negatif olmayan fonksiyonlar üzerinde toplamsaldır. Bu yüzden $f = f^+ - f^-$ yoluyla $C_c(\Omega)$ üzerinde pozitif doğrusal fonksiyonellere genişlerler. @thm:rmk-riesz gereğince $\lambda(f) = \int f \, d\mu$ ve $\Lambda_\alpha(f) = \int f \, d\mu_\alpha$ olacak şekilde $\mu$ ve $\mu_\alpha$ Radon ölçüleri vardır. $\nu$'nün bileşenleri $\nu^\alpha = \mu_\alpha - \mu$ olsun. $\varphi = \sum_\alpha \varphi^\alpha e_\alpha$ için $L(\varphi) = \sum_\alpha \int \varphi^\alpha \, d\nu^\alpha = \int \varphi \cdot d\nu$ buluruz.

*Adım 3: formül.* @eq:hcov-variation-sup içindeki $\ge$ eşitsizliği $\varphi \cdot \sigma \le 1$ olmasından çıkar. Öbürü için $K \subset V$ kompakt olsun, $V' \supset K$ açık ve $V$ içinde kapanışı kompakt olsun ve $\varepsilon > 0$ olsun. @thm:rmk-cc-dense gereğince $\int_{V'} |\psi - 1_K \sigma| \, d|\nu| < \varepsilon$ olan bir $\psi \in C_c(V'; \mathbb{R}^N)$ vardır. $\varphi = \psi / \max(1, |\psi|)$ olsun. Bu, kapalı birim yuvarda $\psi$'ye en yakın noktadır. En yakın noktaya götüren dönüşüm uzaklıkları artırmaz, bu yüzden $\int_{V'} |\varphi - 1_K \sigma| \, d|\nu| < \varepsilon$ de olur ve $L(\varphi) = \int_{V'} \varphi \cdot \sigma \, d|\nu| \ge \int_K \sigma \cdot \sigma \, d|\nu| - \varepsilon = |\nu|(K) - \varepsilon$ elde edilir. $\varepsilon \to 0$ alalım ve $K$ üzerinden supremuma geçelim. $|\nu|$ ölçüsü düzenlidir, bu yüzden bu işlem $|\nu|(V)$ verir.

*Adım 4: biriciklik.* $\nu$ ve $\nu'$ ölçülerinin her ikisi de $L$'yi temsil ediyorsa $\nu - \nu'$ ölçüsü $0$'ı temsil eder. Adım 3 gereğince bunun toplam değişimi $0$'dır.
:::

## Zayıf yıldız limitleri

::: definition def:hcov-weak-star (Zayıf yıldız yakınsama)
$\nu_j$ ve $\nu$, $\Omega$ üzerinde değerleri $\mathbb{R}^N$ içinde olan vektör Radon ölçüleri olsun. $\nu_j \to \nu$ biçimindeki **ölçülerin zayıf yıldız yakınsaması** (weak-star convergence of measures) şu demektir:
$$ \lim_{j \to \infty} \int \varphi \cdot d\nu_j = \int \varphi \cdot d\nu \qquad \text{her dönüşüm için: } \varphi \in C_c(\Omega; \mathbb{R}^N) . $$ {#eq:hcov-weak-star}
Değerleri $[0, \infty]$ içinde olan Radon ölçüleri için koşul, $\varphi \in C_c(\Omega)$ alınarak aynıdır.
:::

Limit @thm:hcov-vector-riesz gereğince biriciktir. N6'nın @def:rmk-weak-convergence içindeki zayıf yakınsaması daha güçlüdür, çünkü bütün sınırlı sürekli fonksiyonlarla test eder. Örneğin doğru üzerindeki $\delta_j$ nokta kütleleri @eq:hcov-weak-star anlamında $0$'a yakınsar ama N6'daki anlamda yakınsamaz. Kütle sonsuza ya da $\partial \Omega$'ya kaçabilir.

::: theorem thm:hcov-weak-compactness (Kompaktlık)
$\nu_j$, $\Omega$ üzerinde vektör Radon ölçüleri olsun ve her kompakt $K \subset \Omega$ için $\sup_j |\nu_j|(K) < \infty$ olsun. O zaman bir alt dizi, $\Omega$ üzerinde bir vektör Radon ölçüsüne zayıf yıldız yakınsar.
:::

::: proof
$K_1 \subset K_2 \subset \dots$ öyle kompakt kümeler olsun ki $\Omega$'nın her kompakt alt kümesi bir $K_m$ içinde bulunsun. $X_m$, desteği $K_m$ içinde olan $\varphi \in C_c(\Omega; \mathbb{R}^N)$ dönüşümlerinin $\sup |\varphi|$ normuyla uzayı olsun. Bu uzay tamdır. @cor:sw-separable gereğince $C(K_m)$ uzayı ayrılabilirdir, bu yüzden $C(K_m; \mathbb{R}^N)$ ve onun alt kümesi $X_m$ ayrılabilirdir. $X_m$ üzerindeki $\varphi \mapsto \int \varphi \cdot d\nu_j$ fonksiyonellerinin normları en çok $\sup_j |\nu_j|(K_m)$ olur. @prop:wtop-sequential gereğince bunların bir alt dizisi her $\varphi \in X_m$ için yakınsar.

Bunu $m = 1$ için, sonra seçilen alt dizinin içinde $m = 2$ için yapalım, böyle devam edelim ve köşegen dizisini alalım. Bu dizi boyunca $\int \varphi \cdot d\nu_j$ her $\varphi \in C_c(\Omega; \mathbb{R}^N)$ için yakınsar ve $L(\varphi)$ limiti doğrusaldır; ayrıca $\varphi \in X_m$ için $|L(\varphi)| \le \sup_j |\nu_j|(K_m) \cdot \sup |\varphi|$ olur. @thm:hcov-vector-riesz gereğince bu limit bir vektör Radon ölçüsüdür.
:::

::: proposition prop:hcov-weak-limits (Limitte ne kalır)
$\nu_j \to \nu$, $\Omega$ üzerinde zayıf yıldız yakınsak olsun.

1. Toplam değişim *alttan yarı süreklidir*: her açık $V \subset \Omega$ için $|\nu|(V) \le \liminf_j |\nu_j|(V)$ olur.
2. Değerleri $[0, \infty]$ içinde olan Radon ölçüleri için $\mu_j \to \mu$ olsun. O zaman kompakt $K \subset \Omega$ için $\limsup_j \mu_j(K) \le \mu(K)$ olur. $B$, $\Omega$ içinde kapanışı kompakt olan bir Borel kümesi ve $\mu(\partial B) = 0$ ise $\mu_j(B) \to \mu(B)$ olur.
3. Ayrıca $|\nu_j| \to \lambda$ olduğunu varsayalım. O zaman $|\nu| \le \lambda$ olur. $B$, $\Omega$ içinde kapanışı kompakt olan bir Borel kümesi ve $\lambda(\partial B) = 0$ ise $\nu_j(B) \to \nu(B)$ olur.
:::

::: proof
*Madde 1.* $|\varphi| \le 1$ olan bir $\varphi \in C_c(V; \mathbb{R}^N)$ alalım. O zaman $\int \varphi \cdot d\nu = \lim_j \int \varphi \cdot d\nu_j \le \liminf_j |\nu_j|(V)$ olur. $\varphi$ üzerinden supremum alalım ve @eq:hcov-variation-sup eşitliğini kullanalım.

*Madde 2.* $U \supset K$, $\Omega$ içinde açık olsun. @thm:rmk-urysohn-lch gereğince $0 \le f \le 1$ ve $K$ üzerinde $f = 1$ olan bir $f \in C_c(U)$ vardır. Böylece $\limsup_j \mu_j(K) \le \lim_j \int f \, d\mu_j = \int f \, d\mu \le \mu(U)$ olur. $U$ üzerinden infimum alalım. $B$ için bunu $B$'nin kapanışına, madde 1'i de $B$'nin içine uygulayalım. Her ikisinin de ölçüsü $\mu(B)$'dir.

*Madde 3.* $V$ açık ve $\Omega$ içinde kapanışı kompakt olsun. Madde 1 ve 2 gereğince $|\nu|(V) \le \liminf_j |\nu_j|(V) \le \lambda(\overline{V})$ olur. Bir $W$ açık kümesi, $W$ içinde kapanışları kompakt olan artan $V_i$ açık kümelerinin birleşimidir, bu yüzden $|\nu|(W) \le \lambda(W)$ olur. Düzenlilik gereğince bütün Borel kümeleri üzerinde $|\nu| \le \lambda$ olur.

Şimdi $\varepsilon > 0$ olsun. $\partial B$ kümesi kompakttır ve $\lambda(\partial B) = 0$ olur, bu yüzden $\Omega$ içinde kapanışı kompakt olan ve $\lambda(\overline{W}) < \varepsilon$ koşulunu sağlayan bir $W$ açık komşuluğu vardır. $0 \le \chi \le 1$ ve $\partial B$ üzerinde $\chi = 1$ olan bir $\chi \in C_c(W)$ alalım. $f = (1 - \chi) 1_B$ fonksiyonu sürekli ve kompakt desteklidir, çünkü $1 - \chi$, $\partial B$'de $0$'a yaklaşır. Böylece $\int f \, d\nu_j \to \int f \, d\nu$ ve $|\nu_j(B) - \nu(B)| \le | \int f \, d\nu_j - \int f \, d\nu | + |\nu_j|(W) + |\nu|(W)$ olur. Madde 2 gereğince sağ tarafın üst limiti en çok $\lambda(\overline{W}) + \lambda(W) < 2\varepsilon$ olur.
:::

::: example ex:hcov-oscillation (Birbirini götüren kütle)
Doğru üzerinde, @fig:hcov-oscillation içindeki gibi, $\nu_j = \sin(jx) \, dx$ olsun. $\frac\pi j$ kadar bir kaydırma $\sin(jx)$'in işaretini değiştirir. Böylece $\varphi \in C_c(\mathbb{R})$ için şu elde edilir:
$$ 2 \int \varphi(x) \sin(jx) \, dx = \int \Big( \varphi(x) - \varphi \big( x + \tfrac\pi j \big) \Big) \sin(jx) \, dx \to 0 , $$
çünkü $\varphi$ düzgün süreklidir. Dolayısıyla $\nu_j \to 0$ olur. Ama $|\nu_j| = |\sin(jx)| \, dx$ ölçüleri $\lambda = \frac2\pi \, dx$ ölçüsüne yakınsar, çünkü $\frac2\pi$, $|\sin|$ fonksiyonunun her periyot üzerindeki ortalamasıdır. Demek ki $|\nu| = 0$, $\lambda$'dan kesin olarak küçüktür.
:::

::: figure fig:hcov-oscillation {fig=n20-hcov-oscillation width=0.95}
(a) $\nu_j$ ölçülerinin $\sin(jx)$ yoğunlukları, $j = 2$ ve $j = 8$ için, $[0, \pi]$ üzerinde. (b) $\nu_j([0, x])$ fonksiyonları $0$'a yaklaşır. $|\nu_j|([0, x])$ fonksiyonları kesikli doğruya, yani $\frac{2x}{\pi}$'ye yaklaşır.
:::

::: check chk:hcov-vector-measures
1. Doğru üzerinde $\nu = 3 \delta_0 - 2 \delta_1$ için $|\nu|$ ve $\sigma$'yı bulun.
2. Doğru üzerinde $\mu_j = \delta_{1/j}$ olsun. $\mu$ limitini bulun. $[0, 1]$, $(0, 1]$ ve $[-1, 1]$ kümelerinden hangileri için $\mu_j(B) \to \mu(B)$ olur?
3. $\nu_j = \delta_{1/j} - \delta_0$ için $\nu_j \to \nu$ sağlanır mı? $|\nu|$ ile $|\nu_j|$'nin limitini karşılaştırın.
:::
