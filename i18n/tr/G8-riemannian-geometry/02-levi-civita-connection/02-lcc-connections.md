---
title: "Koneksiyonlar"
source: content/G8-riemannian-geometry/02-levi-civita-connection/02-lcc-connections.md
source_hash: "3aa2ec89"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 2.1'in iki kuralı, herhangi bir vektör demetinin kesitleri için anlamlıdır.

$\pi \colon E \to M$, rankı $r$ olan bir vektör demeti (@def:vbd-vector-bundle) ve $\Gamma(E)$ onun pürüzsüz kesitlerinin uzayı olsun. Lifleri $r$ boyutlu karmaşık vektör uzayları olan ve yerel aşikârlaştırmaları lifler üzerinde karmaşık doğrusal olan karmaşık vektör demetlerine de izin veriyoruz.

::: definition def:lcc-connection (Koneksiyon)
Bir $E \to M$ demeti için **vektör demeti üzerinde koneksiyon** (connection on a vector bundle), $(X, s) \mapsto \nabla_X s$ diye yazılan, $X$'e ve $s$'ye göre toplamsal olan ve her pürüzsüz $f$ fonksiyonu için aşağıdaki kuralları sağlayan bir $\nabla \colon \mathfrak{X}(M) \times \Gamma(E) \to \Gamma(E)$ dönüşümüdür:
$$ \nabla_{fX} s = f \, \nabla_X s , \qquad \nabla_X(fs) = (Xf) \, s + f \, \nabla_X s . $$ {#eq:lcc-connection}
$\nabla_X s$ kesiti, $s$'nin $X$ boyunca kovaryant türevidir. Karmaşık bir demet için $\nabla_X$, $\mathbb{C}$ üzerinde doğrusaldır ve ikinci kuralda $f$ karmaşık değerler alabilir.
:::

::: example ex:lcc-trivial (Aşikâr demet)
$M \times \mathbb{R}^r$'nin bir kesiti, fonksiyonlardan oluşan bir $s = (s^1, \dots, s^r)$ vektörüdür. $\nabla_X s = Xs = (Xs^1, \dots, Xs^r)$ dönüşümü bir koneksiyondur: aşikâr koneksiyon. $A$, $M$ üzerindeki $1$-formlardan oluşan bir $r \times r$ matris olsun. O zaman $\nabla_X s = Xs + A(X) s$ de bir koneksiyondur, çünkü ek terim hem $X$'e hem $s$'ye göre fonksiyonlar üzerinde doğrusaldır.
:::

::: example ex:lcc-projection (İzdüşüm)
$M$, $\mathbb{R}^N$'nin bir altmanifoldu olsun. $M$ üzerindeki bir $Y$ vektör alanı, $Y_p \in T_pM$ olan bir $M \to \mathbb{R}^N$ dönüşümüdür. $\nabla_X Y = (XY)^\top$ koyun; bu, alışılmış türevin teğet uzaya ortogonal izdüşümüdür. $f Y$ teğet olduğundan $(X(fY))^\top = (Xf) Y + f (XY)^\top$'tür. Demek ki $\nabla$, $TM$ üzerinde bir koneksiyondur. Aynısı, normal demet gibi, $M \times \mathbb{R}^N$'nin her altdemeti için de işler. Buna izdüşümle koneksiyon deriz.
:::

## Bir koneksiyon yereldir

::: lemma lem:lcc-local (Yerellik)
$\nabla$, $E$ üzerinde bir koneksiyon ve $p \in M$ olsun. $(\nabla_X s)_p$ değeri yalnızca $X_p$ vektörüne ve $s$'nin, $p$'nin ne kadar küçük olursa olsun bir komşuluğundaki değerlerine bağlıdır.
:::

::: proof
Toplamsallık nedeniyle, hem $p$'nin yakınında $s = 0$ olduğunda hem de $X_p = 0$ olduğunda $(\nabla_X s)_p = 0$ olduğunu göstermeliyiz.

Açık bir $U \ni p$ üzerinde $s = 0$ olsun. $f(p) = 1$ olan ve desteği $U$ içinde olan pürüzsüz bir $f$ fonksiyonu alın. O zaman $fs = 0$'dır, dolayısıyla $0 = \nabla_X(fs)_p = (Xf)(p) \, s_p + f(p) (\nabla_X s)_p = (\nabla_X s)_p$'dir.

$X_p = 0$ olsun. $p$'de, $U$ üzerinde $X = X^i \partial_i$ olan bir $(U, (x^i))$ haritası ve $\chi(p) = 1$ olan, desteği $U$ içinde olan bir $\chi$ fonksiyonu alın. $\chi \partial_i$ alanları ve $\chi X^i$ fonksiyonları, onları $0$ ile genişletirsek, $M$'nin tamamında tanımlıdır. Şimdi $\chi^2 X = (\chi X^i)(\chi \partial_i)$'dir, dolayısıyla $(\nabla_X s)_p = (\nabla_{\chi^2 X} s)_p = X^i(p) \, (\nabla_{\chi \partial_i} s)_p = 0$'dır.
:::

Demek ki tek bir $v \in T_pM$ vektörü ve yalnızca $p$'nin yakınında tanımlı bir $s$ kesiti için $\nabla_v s \in E_p$ anlamlıdır. Özel olarak, $E$ üzerindeki bir koneksiyon her açık kümeye kısıtlanır.

## Bir demet üzerindeki bütün koneksiyonlar

İspatın ikinci yarısı genel bir olgu verir. $A \colon \mathfrak{X}(M) \times \Gamma(E) \to \Gamma(E)$ iki değişkenine göre de fonksiyonlar üzerinde doğrusal olsun. O zaman $A(X, s)_p$ yalnızca $X_p$'ye ve $s_p$'ye bağlıdır. Demek ki $A$, $M$ üzerinde, değerleri $\operatorname{End} E$ demetinde olan bir $1$-formdur; bu demetin $p$'deki lifi, $E_p \to E_p$ doğrusal dönüşümlerinin uzayıdır. Kısaca, fonksiyonlar üzerinde doğrusal olan bir dönüşüm bir tensördür.

::: proposition prop:lcc-affine (Koneksiyonların uzayı)
1. Her vektör demetinin bir koneksiyonu vardır.
2. $\nabla$ ve $\nabla'$, $E$ üzerinde koneksiyonlar ise $A = \nabla' - \nabla$, değerleri $\operatorname{End} E$'de olan bir $1$-formdur. Tersine, böyle her $A$ için $\nabla + A$ bir koneksiyondur.
:::

::: proof
Madde 2 için, $\nabla'$'nün ikinci kuralından $\nabla$'nınkini çıkarın. $(Xf) s$ terimleri birbirini götürür, dolayısıyla $A(X, fs) = f A(X, s)$'dir. İkisi de $X$'e göre fonksiyonlar üzerinde doğrusaldır, dolayısıyla $A$ bir tensördür. Karşıtı aynı hesaptır.

Madde 1 için, $M$'yi, üzerlerinde $E$'nin bir çatısı olan $U_\alpha$ açık kümeleriyle örtün. Çatı, @ex:lcc-trivial örneğindeki gibi, $E|_{U_\alpha}$ üzerinde bir $\nabla^\alpha$ aşikâr koneksiyonu verir. $(\chi_\alpha)$ örtüye bağlı bir birimin ayrışımı olsun (@thm:pou-partition-exists) ve $\nabla_X s = \sum_\alpha \chi_\alpha \nabla^\alpha_X s$ koyun. $\nabla$'nın çarpım kuralındaki terim $\sum_\alpha \chi_\alpha (Xf) s = (Xf) s$'dir, çünkü $\sum_\alpha \chi_\alpha = 1$'dir. Öbür kurallar her terim için geçerlidir.
:::

Demek ki $E$ üzerindeki koneksiyonlar, doğal bir orijini olmayan bir afin uzay oluşturur. Bu uzayın ötelemeleri, değerleri $\operatorname{End} E$'de olan $1$-formlardır.

## Bir koneksiyonun matrisi

$s_1, \dots, s_r$, $E$'nin bir $U$ açık kümesi üzerindeki bir çatısı olsun. Her $\nabla_X s_j$, katsayıları $X$'e göre fonksiyonlar üzerinde doğrusal olan, $s_i$'lerin bir bileşimidir. Demek ki $U$ üzerinde, şunu sağlayan $\omega^i_j$ $1$-formları vardır:
$$ \nabla_X s_j = \omega^i_j(X) \, s_i . $$ {#eq:lcc-connection-forms}
$\omega^i_j$ formlarının her birine $\nabla$'nın bu çatıdaki **koneksiyon formu** (connection form) denir ve $\omega = (\omega^i_j)$ bunların matrisidir. Üst indis satırdır, dolayısıyla $j$ sütununda $s_j$'nin türevi bulunur. Bir $s = y^j s_j$ kesiti için çarpım kuralı, bileşenlerin $y$ sütunu ile şunu verir:
$$ \nabla_X s = \big( X y^i + \omega^i_j(X) \, y^j \big) s_i , \qquad \text{kısaca} \quad \nabla s = dy + \omega y $$ {#eq:lcc-local-formula}
Teğet demet üzerinde, bir haritanın $\partial_1, \dots, \partial_n$ çatısıyla şöyle yazılır:
$$ \nabla_{\partial_i} \partial_j = \Gamma^k_{ij} \, \partial_k , \qquad \omega^k_j = \Gamma^k_{ij} \, dx^i . $$ {#eq:lcc-gamma}
$\Gamma^k_{ij}$ fonksiyonları $\nabla$'nın haritadaki Christoffel sembolleridir. Birinci alt indis, türevin yönüdür. O zaman
$$ \nabla_X Y = \big( X Y^k + \Gamma^k_{ij} X^i Y^j \big) \partial_k . $$ {#eq:lcc-nabla-chart}

::: proposition prop:lcc-connection-matrix (Çatı değişimi)
$s'_j = a^i_j s_i$, fonksiyonlardan oluşan tersinir bir $a$ matrisiyle, $U$ üzerinde ikinci bir çatı olsun. O zaman $\nabla$'nın yeni çatıdaki matrisi şudur:
$$ \omega' = a^{-1} \, da + a^{-1} \omega \, a . $$ {#eq:lcc-change-of-frame}
:::

::: proof
Çarpım kuralına göre $\nabla s'_j = da^i_j \, s_i + a^k_j \, \omega^i_k \, s_i = (da + \omega a)^i_j \, s_i$'dir. Eski çatı $s_i = (a^{-1})^l_i \, s'_l$'dir. Demek ki $\nabla s'_j = \big( a^{-1}(da + \omega a) \big)^l_j \, s'_l$'dir ve parantez içindeki matris $\omega'$'dür.
:::

$a^{-1} \, da$ terimi, $a$'nın bir Jacobi matrisi olduğu @eq:lcc-second-derivatives içindeki, ikinci türevli düzeltmedir.

::: example ex:lcc-polar (Düzlemde kutupsal koordinatlar)
$\mathbb{R}^2 \setminus \{0\}$ üzerinde aşikâr koneksiyon için $\partial_x, \partial_y$ çatısında $\omega = 0$'dır. $e_1 = \partial_r$ ve $e_2 = \frac{1}{r} \partial_\theta$ birim vektörlerinin bileşenleri şunlardır:
$$ a = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix} , \qquad \omega' = a^{-1} \, da = \begin{pmatrix} 0 & -d\theta \\ d\theta & 0 \end{pmatrix} . $$
Demek ki $\nabla e_1 = d\theta \, e_2$ ve $\nabla e_2 = -d\theta \, e_1$'dir.
:::

::: example ex:lcc-sphere-frame (Küre)
Kutupları çıkarılmış birim küre üzerinde, güneyi gösteren $e_1 = \partial_\varphi$'yi ve doğuyu gösteren $e_2 = \frac{1}{\sin\varphi} \partial_\theta$'yı alın. Kısım 2.1 izdüşümle koneksiyonu hesapladı: bir enlem çemberi boyunca $\nabla_{\partial_\theta} e_2 = -\cos\varphi \, e_1$'dir. Aynı yolla $\mathbb{R}^3$ içinde $\partial_\theta e_1 = \cos\varphi \, e_2$'dir. Bir meridyen boyunca $e_2$ sabittir ve $e_1$'in türevi küreye normaldir. Demek ki
$$ \omega = \begin{pmatrix} 0 & -\cos\varphi \, d\theta \\ \cos\varphi \, d\theta & 0 \end{pmatrix} . $$ {#eq:lcc-sphere-forms}
:::

::: pitfall pit:lcc-not-tensor
Christoffel sembolleri bir tensörün bileşenleri değildir. Hatta her $p$ noktası için $\omega_p = 0$ olan bir çatı vardır: @eq:lcc-change-of-frame içinde $a(p) = I$ ve $da_p = -\omega_p$ olan bir $a$ alın.
:::

::: check chk:lcc-connections
1. $\nabla$, bir $M$ Riemann manifoldu için $TM$ üzerinde bir koneksiyon olsun. Sabit tutulan bir $Z$ vektör alanıyla $\nabla'_X Y = \nabla_X Y + \langle X, Y \rangle Z$ bir koneksiyon mudur? $\nabla'_X Y = 2 \nabla_X Y$ öyle midir?
2. Gerçek bir doğru demetinin $U$ üzerinde, $\nabla s = \omega s$ olan ve hiçbir yerde sıfır olmayan bir $s$ kesiti vardır. $e^h s$ çatısındaki koneksiyon formu nedir?
3. Düzlemin aşikâr koneksiyonunun $(r, \theta)$ koordinatlarındaki Christoffel sembollerini @ex:lcc-polar örneğinden hesaplayın.
:::
