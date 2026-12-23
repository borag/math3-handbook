---
title: "Küçük ölçekli karışımlar"
source: content/N11-elliptic-equations/09-de-giorgi-nash-moser/08-edg-homogenization.md
source_hash: "331c6e50"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Gizli bir deseni olan bir malzeme

Beton, kemik ve karbon elyafı karışımlardır. Uzaktan bakıldığında homojen görünürler ve bir mühendis iletkenlik için yalnızca bir sayı ister. @prop:ewk-harmonic-mean ince tabakalar için bu sayıyı verdi: tabakalara dik yönde o, harmonik ortalamadır. Düzlemde ve uzayda nedir?

$A$'nın her değişkende periyodu $1$ olsun ve $Y = (0, 1)^n$ olsun. $\varepsilon > 0$ için şu denkleme bakarız:
$$ -\operatorname{div} \big( A(\tfrac x\varepsilon) \nabla u_\varepsilon \big) = f \quad \text{şurada: } U , \qquad u_\varepsilon \in H_0^1(U) . $$ {#eq:edg-periodic}
**Periyodik homojenleştirme** (periodic homogenization), böyle bir denklem için $\varepsilon \to 0$ limitinin incelenmesidir. $H_{\mathrm{per}}^1$, $\mathbb{R}^n$ üzerinde her değişkende periyodu $1$ olan ve her yuvarın $H^1$'inde olan fonksiyonların uzayı olsun.

Malzemenin, desene göre büyük ve $U$'ya göre küçük bir parçasına bakın. Orada $\nabla u_\varepsilon$'un bir $e$ ortalama değeri vardır. Hücrede çözüm, $e \cdot y$ artı periyodik bir düzeltmedir. Bu yüzden $e \in \mathbb{R}^n$ için $\chi_e \in H_{\mathrm{per}}^1$, $Y$ üzerinde ortalaması $0$ olan ve şunu sağlayan fonksiyon olsun:
$$ \int_Y A (e + \nabla \chi_e) \cdot \nabla \varphi \, dy = 0 \qquad \text{şunların hepsi için: } \varphi \in H_{\mathrm{per}}^1 . $$ {#eq:edg-cell}
@thm:hilb-lax-milgram gereğince vardır ve biriciktir, çünkü @thm:esm-poincare-wirtinger, ortalaması $0$ olan fonksiyonlar üzerinde normu $\lVert \nabla \chi \rVert$ ile sınırlar. Ortalama akı
$$ \bar A e = \int_Y A (e + \nabla \chi_e) \, dy $$ {#eq:edg-homogenized}
$e$'ye göre doğrusaldır. $\bar A$ matrisi $A$'nın **homojenleştirilmiş katsayı**sıdır (homogenized coefficient). Sabittir.

::: proposition prop:edg-homogenization (Homojenleştirme)
$U$ sınırlı, $f \in L^2(U)$ olsun ve $A$, @eq:ewk-elliptic koşulunu sağlasın ve her değişkende periyodu $1$ olsun. $\varepsilon \to 0$ iken @eq:edg-periodic probleminin $u_\varepsilon$ çözümleri $L^2(U)$'da ve $H_0^1(U)$'da zayıf olarak, şunun $u \in H_0^1(U)$ çözümüne yakınsar:
$$ -\operatorname{div}(\bar A \nabla u) = f \quad \text{şurada: } U . $$ {#eq:edg-limit}
$A(\frac x\varepsilon) \nabla u_\varepsilon$ akıları $L^2(U)$'da zayıf olarak $\bar A \nabla u$'ya yakınsar.
:::

::: proof
*Plan.* Yalnızca zayıf yakınsayan iki dizi çarpılamaz. $A(\frac x\varepsilon)$ ile $\nabla u_\varepsilon$'un çarpımı bu türdendir. Kendileri de salınan ve $A$'nın kendisinden kurulan fonksiyonlarla test ederiz. O zaman kötü çarpımlar birbirini götürür. Bu, Tartar'ın fikridir.

*Ortalamalar.* $\psi \in L^2(Y)$, $1$ periyoduyla genişletilirse $L^2(U)$'da zayıf olarak $\psi(\frac x\varepsilon) \rightharpoonup \int_Y \psi \, dy$'dir. Normlar sınırlıdır ve bir küpün gösterge fonksiyonu için iki taraf, küpün sınırıyla kesişen hücreler dışında, uyuşur.

*$\bar A$ matrisi.* @eq:edg-cell içinde $\varphi = \chi_e$ ile
$$ \bar A e \cdot e = \int_Y A (e + \nabla \chi_e) \cdot (e + \nabla \chi_e) \, dy \ge a_0 \int_Y |e + \nabla \chi_e|^2 \, dy \ge a_0 |e|^2 , $$
elde ederiz, çünkü $\nabla \chi_e$'nin ortalaması $0$'dır. $\chi_e'$, $A^{\mathsf T}$ devrik matrisi için olan fonksiyonlar olsun. $A$ ve $A^{\mathsf T}$ için @eq:edg-cell gereğince
$$ \int_Y A^{\mathsf T} (e' + \nabla \chi_{e'}') \, dy \cdot e = \int_Y A (e + \nabla \chi_e) \cdot (e' + \nabla \chi_{e'}') \, dy = \bar A e \cdot e' . $$
Demek ki $A^{\mathsf T}$'nin homojenleştirilmiş katsayısı $\bar A^{\mathsf T}$'dir.

*Zayıf limitler.* $u_\varepsilon$ test fonksiyonu, $u_\varepsilon$'un $H_0^1(U)$'da sınırlı olduğunu gösterir. Demek ki $\sigma_\varepsilon = A(\frac x\varepsilon) \nabla u_\varepsilon$ akıları $L^2(U)$'da sınırlıdır. @thm:wtop-reflexive-ball ve @thm:esm-rellich-kondrachov gereğince, $H_0^1(U)$'da zayıf olarak $u_\varepsilon \rightharpoonup u$, $L^2(U)$'da $u_\varepsilon \to u$ ve $L^2(U)$'da zayıf olarak $\sigma_\varepsilon \rightharpoonup \sigma$ olan bir $\varepsilon \to 0$ dizisi vardır. Limit, bütün $v \in H_0^1(U)$ için $\int_U \sigma \cdot \nabla v \, dx = \int_U f v \, dx$'i sağlar. $\sigma = \bar A \nabla u$ olduğunu göstermeliyiz.

*Salınan test fonksiyonları.* $e \in \mathbb{R}^n$ ve $w_\varepsilon(x) = e \cdot x + \varepsilon \chi_e'(\frac x\varepsilon)$ olsun. O zaman $L^2(U)$'da $w_\varepsilon \to e \cdot x$'tir. $\tau_\varepsilon = A^{\mathsf T}(\frac x\varepsilon) \nabla w_\varepsilon$ alanı, desteği kompakt olan bütün $v \in H_0^1(U)$ için $\int \tau_\varepsilon \cdot \nabla v \, dx = 0$'ı sağlar. Bunu görmek için $A^{\mathsf T}$ için @eq:edg-cell denklemini kullanın; orada $\varphi$, $v(\varepsilon y)$'nin tam sayı vektörleriyle ötelemelerinin toplamıdır. Üstelik zayıf olarak $\tau_\varepsilon \rightharpoonup \bar A^{\mathsf T} e$'dir. $\varphi \in C_c^\infty(U)$ olsun. $\varphi w_\varepsilon$'u $u_\varepsilon$ için olan denkleme, $\varphi u_\varepsilon$'u $w_\varepsilon$ için olan denkleme koyarız:
$$ \int_U \varphi \, \sigma_\varepsilon \cdot \nabla w_\varepsilon + \int_U w_\varepsilon \, \sigma_\varepsilon \cdot \nabla \varphi = \int_U f \varphi w_\varepsilon , \qquad \int_U \varphi \, \tau_\varepsilon \cdot \nabla u_\varepsilon + \int_U u_\varepsilon \, \tau_\varepsilon \cdot \nabla \varphi = 0 . $$ {#eq:edg-tartar}
Birinci integraller aynıdır: ikisi de $\int \varphi \, A(\frac x\varepsilon) \nabla u_\varepsilon \cdot \nabla w_\varepsilon$'dur. Çıkarırız ve yok olurlar. Öteki bütün integrallerde bir çarpan zayıf, öteki normda yakınsar. Limitte
$$ \int_U (e \cdot x) \, \sigma \cdot \nabla \varphi \, dx - \int_U u \, \bar A^{\mathsf T} e \cdot \nabla \varphi \, dx = \int_U f \varphi \, (e \cdot x) \, dx = \int_U \sigma \cdot \nabla \big( \varphi \, (e \cdot x) \big) \, dx . $$
Demek ki $\int \varphi \, \sigma \cdot e \, dx = - \int u \, \bar A^{\mathsf T} e \cdot \nabla \varphi \, dx = \int \varphi \, \bar A \nabla u \cdot e \, dx$'tir. Bu, bütün $\varphi$ ve $e$ için geçerlidir, dolayısıyla $\sigma = \bar A \nabla u$'dur. @eq:edg-limit probleminin çözümü biriciktir. Demek ki her $\varepsilon \to 0$ dizisinin aynı limitleri olan bir alt dizisi vardır ve bütün aile yakınsar.
:::

$A(\frac x\varepsilon)$'un zayıf limiti aritmetik ortalamadır ve bu genel olarak $\bar A$ değildir. Şimdi bu kısım ana teoremle buluşur. $A(\frac x\varepsilon)$ matrislerinin hepsinin $a_0$ ve $a_1$ sabitleri aynıdır. $q > n$ ile $f \in L^2(U) \cap L^{q/2}(U)$ olsun ve $U$'nun kalın bir tümleyeni olsun. @thm:edg-boundary gereğince $u_\varepsilon$ fonksiyonları, bütün $\varepsilon$'lar için aynı $\gamma$ ile, $C^{0,\gamma}(\bar U)$'da sınırlıdır. @thm:asc-arzela-ascoli gereğince $u$'ya *düzgün* yakınsarlar (@fig:edg-homogenization). $A$'nın pürüzsüzlüğünü kullanan bir kestirim bunu gösteremez, çünkü $A(\frac x\varepsilon)$'un türevleri $\frac1\varepsilon$ gibi büyür.

::: figure fig:edg-homogenization {fig=n11-edg-homogenization width=0.95}
Birim karede $f = 1$ ile @eq:edg-periodic probleminin çözümleri, $x_2 = 0.45$ doğrusu üzerinde. Malzeme, iletkenlikleri $1$ ve $9$ olan bir dama tahtasıdır. Kalın eğri, $\bar A = 3$ için limittir. (a) $\varepsilon = \frac14$. (b) $\varepsilon = \frac1{16}$.
:::

## Sınırlar ve kesin bir değer

$k$ skaler bir fonksiyon olmak üzere $A = k(y) I$ olsun. @eq:edg-cell gereğince $\bar A e \cdot e$ sayısı, $\int_Y k \, |e + \nabla \varphi|^2 \, dy$'nin bütün $\varphi \in H_{\mathrm{per}}^1$ üzerindeki minimumudur. $\varphi = 0$ seçimi üstten bir sınır verir. Cauchy ve Schwarz eşitsizliği $|e|^2 = \big| \int_Y (e + \nabla \varphi) \, dy \big|^2 \le \int_Y \frac{dy}{k} \int_Y k \, |e + \nabla \varphi|^2 \, dy$ verir. Demek ki
$$ \Big( \int_Y \frac{dy}{k} \Big)^{-1} |e|^2 \le \bar A e \cdot e \le \int_Y k \, dy \; |e|^2 . $$ {#eq:edg-means}
Tabakalar için iki uç da ortaya çıkar: tabakalara dik yönde ve tabakalar boyunca (@ex:ewk-means).

::: proposition prop:edg-checkerboard (Dama tahtası)
Düzlemi, dama tahtası gibi boyanmış, kenarı $\frac12$ olan karelere bölün ve $a, b > 0$ ile beyaz karelerde $A = a I$, siyah karelerde $A = b I$ olsun. O zaman $\bar A = \sqrt{ab} \, I$'dır.
:::

@exr:edg-turn ispatı ister. $90$ derecelik bir dönme, bir gradyanı diverjansı $0$ olan bir alana dönüştürür. Böylece $A$ için olan problemi $A^{-1}$ için olan probleme dönüştürür ve bu, $ab$ çarpanı dışında, renkleri değiş tokuş edilmiş aynı dama tahtasıdır.

::: example ex:edg-checkerboard (İletkenlikler 1 ve 4)
$1$ ve $4$'ün dama tahtası, iletkenliği $2$ olan homojen bir levha gibi iletir. Harmonik ortalama $1.6$, aritmetik ortalama $2.5$'tir ve $2$ bunların arasındadır. Malzemelerin oranı belirleyici değildir. Aynı iki malzemenin yarı yarıya tabakalarının iletkenliği bir yönde $1.6$, ötekinde $2.5$'tir.
:::

@fig:edg-opening içindeki taneler periyodik değildir. Her tane malzemesini bir yazı tura atışıyla alır. Her yerde aynı dağılımı olan ve birbirinden uzak parçaları hemen hemen bağımsız olan rastgele desenler için de sabit bir $\bar A$ matrisi vardır. Hücrenin yerini büyük bir kutu alır. Kutu üzerindeki ortalama rastgeledir ve soru, onun ne hızla durulduğudur. Armstrong, Kuusi ve Mourrat'nın kitabı [@armstrong2019] keskin cevaplar verir. Yola çıktıkları fikir bu bölüme yakındır: büyük ölçeklerde çözümler, sabit katsayılı çözümler gibi davranır. Demek ki büyük ölçeklerde küçük ölçeklerdekinden *daha* düzenlidirler. @exr:edg-random kenarı $16$, $32$ ve $64$ olan kutular için yayılmayı ölçer.

::: check chk:edg-homogenization
1. $n = 1$ için @eq:edg-cell denkleminden $\chi_e$ ve $\bar A$'yı hesaplayın.
2. @eq:edg-tartar içindeki her denklemde hangi iki dizi yalnızca zayıf yakınsar ve çarpımları neden limitte ortaya çıkmaz?
3. Bir dama tahtasının iletkenlikleri $1$ ve $100$'dür. $\bar A$'yı @eq:edg-means içindeki sınırlarla karşılaştırın.
4. $\nabla u_\varepsilon \to \nabla u$, $L^2(U)$ normunda geçerli midir?
:::
