---
title: Tekil ve tekil olmayan kübikler
source: content/T4-elliptic-curves/01-plane-cubics/04-cubc-singular.md
source_hash: "64c30be2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:cubc-intersection kısmında gradyanın sıfır olduğu noktalar bulundu. Bu noktalardan geçen her doğru eğriyi iki kez keser. Kiriş-teğet kuralı böyle bir noktada işlemez. Bu kısımda bu noktaları buluyoruz ve $y^2 = f(x)$ kübiğinin ne zaman hiç tekil noktası olmadığını söylüyoruz.

## Tekil noktalar

::: definition def:cubc-singular (Tekil nokta)
$C : F = 0$, $K$ üzerinde bir projektif düzlem eğrisi olsun. $C$ eğrisinin, $K$'yi içeren bir cisim üzerindeki bir $R$ noktası için $F_X(R) = F_Y(R) = F_Z(R) = 0$ ise $R$ noktasına $C$ eğrisinin **tekil nokta**sı (singular point) denir. $K$'nin bir cebirsel kapanışı $\overline{K}$ üzerinde $C$ eğrisinin hiç tekil noktası yoksa $C$ eğrisine **tekil olmayan eğri** (nonsingular curve) denir.
:::

Her kısmi türev homojen olduğu için bu koşul $R$'nin koordinatlarının seçimine bağlı değildir. Tekil olmayan bir $R$ noktasında eğrinin tek bir teğet doğrusu vardır: $F_X(R)X + F_Y(R)Y + F_Z(R)Z = 0$. Bir tekil noktanın koordinatları $K$ dışında olabilir, bu yüzden $\overline{K}$ kullanılır. Haritada iki türev yeterlidir.

::: theorem thm:cubc-singular-test (Haritada gradyan testi)
$C : F = 0$ derecesi $d$ olan bir eğri ve $f(x, y) = F(x, y, 1)$ olsun. Haritanın bir $(a, b)$ noktası ancak ve ancak $f(a, b) = f_x(a, b) = f_y(a, b) = 0$ ise $C$ eğrisinin bir tekil noktasıdır. $(a, b)$ noktası $C$ eğrisinin tekil olmayan bir noktasıysa teğet doğrusu $f_x(a, b)(x - a) + f_y(a, b)(y - b) = 0$ doğrusudur.
:::

İspatta $F_Z$'yi bulmak için @lem:cubc-taylor içindeki Euler özdeşliği kullanılır (@exr:cubc-singular-test-proof). İkinci iddia analizdeki teğettir; $f_y \neq 0$ ise eğimi $-f_x/f_y$'dir.

::: example ex:cubc-singular-e1 (Küçük cisimler üzerinde ilk eğri)
$f = y^2 - x^3 + 2$ olsun. Bu durumda $f_x = -3x^2$ ve $f_y = 2y$ olur. $\mathbb{Q}$ üzerinde $f_y = 0$ koşulu $y = 0$ verir, $f_x = 0$ koşulu $x = 0$ verir. Ama $f(0, 0) = 2 \neq 0$ olur. $O$ noktası @ex:cubc-o-flex gereğince tekil değildir. Yani eğri $\mathbb{Q}$ üzerinde tekil değildir. Aynı argümanla $p \geq 5$ için $\mathbb{F}_p$ üzerinde de tekil değildir.

$\mathbb{F}_3$ üzerinde $f_x$ her yerde 0'dır, $f_y = 0$ koşulu $y = 0$ verir, $x^3 = 2$ koşulu $x = 2$ verir. Yani $(2, 0)$ tekildir. $\mathbb{F}_2$ üzerinde $f_y$ her yerde 0'dır, $f_x = x^2 = 0$ ve $f = 0$ koşulları $(0, 0)$ tekil noktasını verir. $x^3 - 2$ polinomunun $-108 = -2^2 \cdot 3^3$ diskriminantı bu iki asalı açıklar (@prop:cubc-weierstrass-smooth).
:::

## Düğüm ve sivri nokta

Bir düzlem kübiğinin tekil bir $R$ noktasını orijine taşıyın. Gradyan testine göre $f$ polinomunun sabit ve doğrusal terimi yoktur, yani $f = f_2 + f_3$ olur. Burada $f_i$, $i$ dereceli homojen polinomdur. $y = mx$ doğrusu $f(x, mx) = x^2(f_2(1, m) + x f_3(1, m))$ verir. Bu yüzden $f_2(1, m) = 0$ ise doğru $C$ eğrisini $R$ noktasında en az üç kez keser, değilse tam iki kez keser.

::: definition def:cubc-node-cusp (Düğüm ve sivri nokta)
$R$, bir $C$ düzlem kübiğinin orijine taşınmış tekil noktası olsun ve yukarıdaki gibi $f = f_2 + f_3$, $f_2 \neq 0$ olsun. $f_2$, $\overline{K}$ üzerinde orantılı olmayan iki doğrusal formun çarpımıysa $R$ bir **düğüm**dür (node). $f_2$ bir doğrusal formun karesinin bir sabitle çarpımıysa $R$ bir **sivri nokta**dır (cusp). $f_2$'nin doğrusal çarpanları $R$ noktasındaki teğet doğruları verir.
:::

$f_2 = 0$ ise $C$, $R$'den geçen üç doğrudan oluşur. Aksi halde $f_2$ polinomu $\overline{K}$ üzerinde çarpanlara ayrılır, yani $R$ bir düğüm ya da sivri noktadır.

::: proposition prop:cubc-node-cusp (Düğüm ve sivri nokta)
$K$, $2 \neq 0$ olan bir cisim olsun.

1. $y^2 = x^3 + x^2$ eğrisinin $(0, 0)$ noktasında bir düğümü vardır; teğet doğruları $y = x$ ve $y = -x$'tir. Başka tekil noktası yoktur. $t \mapsto (t^2 - 1, t^3 - t)$ dönüşümü $K$'yi eğrinin $K$ üzerindeki afin noktalarının üzerine gönderir. $1$ ve $-1$ değerlerini $(0, 0)$ noktasına gönderir, $t$'nin öbür değerlerinde birebirdir.
2. $y^2 = x^3$ eğrisinin $(0, 0)$ noktasında bir sivri noktası vardır; teğet doğrusu $y = 0$'dır. Başka tekil noktası yoktur. $t \mapsto (t^2, t^3)$ dönüşümü, $K$'den eğrinin $K$ üzerindeki afin noktalarına birebir örten bir fonksiyondur.
:::

::: proof
Madde 2'yi ispatlıyoruz; madde 1 @exr:cubc-node-param alıştırmasıdır. $f = y^2 - x^3$ olsun, yani $f_x = -3x^2$ ve $f_y = 2y$. Tekil bir noktada $f_y = 0$ koşulu $y = 0$ verir, sonra $f = 0$ koşulu $x = 0$ verir. Yani haritada tek tekil nokta $(0, 0)$'dır ve $O$ tekil değildir. Burada $f_2 = y^2$, yani $y$'nin karesidir. Bu yüzden orijin, teğeti $y = 0$ olan bir sivri noktadır.

$(t^2, t^3)$ noktası eğri üzerindedir. $(x, y) \neq (0, 0)$ noktası eğri üzerindeyse $x \neq 0$ olur. $t = y/x$ alın. O zaman $t^2 = x^3/x^2 = x$ ve $t^3 = tx = y$ olur. Böyle bir $t$ tektir: $t = t^3/t^2$. $(0, 0)$ noktasına yalnızca $t = 0$ gider.
:::

@fig:cubc-node-cusp içindeki resim iki eğriyi gösteriyor.

::: figure fig:cubc-node-cusp {fig=t4-cubc-node-cusp width=0.9}
Solda: orijinde $y = x$ ve $y = -x$ teğet doğruları olan $y^2 = x^3 + x^2$ düğümü. İlmek $-1 \leq x \leq 0$ üzerindedir. Sağda: orijinde tek teğet doğrusu $y = 0$ olan $y^2 = x^3$ sivri noktası.
:::

## Weierstrass kübikleri

Bu kitaptaki Weierstrass kübikleri için test, A5'teki diskriminanta (@def:cgal-discriminant) iner: $\Delta(f) = c^4\prod_{i<j}(\alpha_i-\alpha_j)^2$. Burada $\alpha_1, \alpha_2, \alpha_3$ sayıları $f$'nin $\overline{K}$ içindeki kökleridir ve $c$ onun baş katsayısıdır. $\Delta(f)$ ancak ve ancak $f$'nin katlı kökü varsa 0'dır.

::: proposition prop:cubc-weierstrass-smooth (Weierstrass kübikleri)
$K$, $2 \neq 0$ olan bir cisim olsun ve $f \in K[x]$ baş katsayısı 1 olan bir kübik olsun. $y^2 = f(x)$ eğrisi ancak ve ancak $f$ polinomunun $\overline{K}$ içinde katlı kökü yoksa, yani ancak ve ancak $\Delta(f) \neq 0$ ise tekil olmayan bir eğridir. $f = x^3 + ax + b$ için $\Delta(f) = -4a^3 - 27b^2$ olur.
:::

İspat @exr:cubc-weierstrass-smooth-proof alıştırmasıdır ve A5'teki @thm:sepn-multiple-root teoremini kullanır; formül @prop:cgal-cubic-formula önermesidir. Sürekli kullandığımız eğriler şu sayıları verir.

| eğri | $f(x)$ | $\Delta(f)$ |
|---|---|---|
| $y^2 = x^3 - 2$ | $x^3 - 2$ | $-108$ |
| $y^2 = x^3 + 1$ | $x^3 + 1$ | $-27$ |
| $y^2 = x^3 - x$ | $x^3 - x$ | $4$ |
| $y^2 + y = x^3 - x$ | $x^3 - x + 1/4$ | $37/16$ |

Dördüncü eğri $(y + 1/2)^2 = x^3 - x + 1/4$ eğrisidir. Dördü de $\mathbb{Q}$ üzerinde tekil değildir. $\Delta$'nın payını bölmeyen bir $p \geq 3$ asalı, eğriyi $\mathbb{F}_p$ üzerinde de tekil olmayan bir eğri olarak bırakır. İkinci eğri $\mathbb{F}_3$ üzerinde $(2, 0)$ noktasında tekildir, dördüncü eğri ise $\mathbb{F}_{37}$ üzerinde tekildir.

::: pitfall pit:cubc-char-two (Karakteristik 2)
$2 = 0$ olan bir cisim üzerinde her $y^2 = f(x)$ eğrisi tekildir. Orada $f_y = 0$ olur. $\overline{\mathbb{F}_2}$ içinde $f'(x_0) = 0$ olan bir $x_0$ alın ve $y_0$ olarak $f(x_0)$'ın karekökünü seçin. Üçüncü eğri $\mathbb{F}_2$ üzerinde $(1, 0)$ noktasında tekildir. Genel Weierstrass denkleminin $a_1xy$ ve $a_3y$ terimleri bunu önler. Dördüncü eğri $y^2 + y = x^3 - x$ için $\mathbb{F}_2$ üzerinde $f_y = 2y + 1 = 1$ olur, yani orada tekil değildir.
:::

## Sonlu bir cisim üzerinde tekil noktaları bulmak

::: algorithm alg:cubc-singular (Gradyanla tekil noktalar)
1. girdi: homojen bir kübik $F$ ve bir $p$ asalı
2. @alg:cubc-proj içindeki gibi sıralanmış $\mathbb{P}^2(\mathbb{F}_p)$ düzleminin her $[x : y : z]$ noktası için:
3. | $F$, $F_X$, $F_Y$ ve $F_Z$ polinomlarının hepsi $(x, y, z)$ noktasında $\mathbb{F}_p$ içinde sıfırsa $[x : y : z]$ noktasını çıktı olarak verin
:::

Paketin `SingularPoints` fonksiyonu bunu yapar. Testi, ilk eğri için $\mathbb{F}_3$ üzerinde $[2 : 0 : 1]$ noktasını, üçüncü eğri için $\mathbb{F}_2$ üzerinde $[1 : 0 : 1]$ noktasını bulur; dördüncü eğri için $\mathbb{F}_2$ üzerinde hiç nokta bulmaz. $y^2 = f(x)$ eğrileri ve tek sayı olan $p$ asalları için hiçbir nokta kaçmaz, çünkü $\mathbb{F}_p$ üzerinde bir kübiğin katlı kökü $\mathbb{F}_p$ içindedir (@exr:cubc-weierstrass-smooth-proof).

Diskriminant gerçek noktaların biçimini de verir. Gerçek noktalar $f(x) \geq 0$ kümesinin üzerindedir. Üç gerçek kök varsa $\Delta(f) > 0$ olur ve bu küme $[\alpha_1, \alpha_2] \cup [\alpha_3, \infty)$ kümesidir: bir oval ve sınırsız bir parça. Tek bir gerçek kök $\alpha$ ve $\beta$, $\bar\beta$ kökleri varsa $(\beta - \bar\beta)^2$ çarpanı negatiftir, yani $\Delta(f) < 0$ olur ve eğri tek parçadır (@fig:cubc-shapes).

::: figure fig:cubc-shapes {fig=t4-cubc-shapes width=1}
Sürekli kullandığımız dört eğrinin gerçek noktaları. $\Delta < 0$ olan ilk ikisi tek parçadır. $\Delta > 0$ olan üçüncü ve dördüncü eğrilerin bir ovali ve sınırsız bir parçası vardır. Dördüncü eğri, $y = -1/2$ doğrusuna göre simetrik olan $(y + 1/2)^2 = x^3 - x + 1/4$ biçiminde çizilmiştir.
:::

::: check chk:cubc-singular
1. $y^2 = x^3 - 3x + 2$ eğrisinin $\mathbb{Q}$ üzerindeki tekil noktalarını bulun ve her birinin düğüm mü sivri nokta mı olduğunu söyleyin.
2. $y^2 = x^3 - x$ eğrisi hangi $p$ asalları için $\mathbb{F}_p$ üzerinde tekildir?
3. $y^2 = x^3 + 1$ kübiğinin $\mathbb{F}_2$ üzerinde tekil noktası var mı? Gradyan testiyle bulun.
:::
