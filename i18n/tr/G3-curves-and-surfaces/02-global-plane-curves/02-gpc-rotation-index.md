---
title: Dönme indeksi
source: content/G3-curves-and-surfaces/02-global-plane-curves/02-gpc-rotation-index.md
source_hash: "f5016346"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kapalı bir eğri boyunca bir kez yürüyün ve baktığınız yöne dikkat edin. Başlangıç noktasına döndüğünüzde aynı yöne bakarsınız, yani yön tam sayıda tam dönüş kadar dönmüştür. Bu sayıya dönme indeksi denir. Bu kısımda dönme indeksini bir açı fonksiyonuyla tanımlıyoruz, yapılan seçimlere bağlı olmadığını ispatlıyoruz ve eğri regüler eğriler üzerinden deforme edildiğinde değişmediğini gösteriyoruz.

## Kapalı eğriler ve indeksleri

$C^k$ sınıfından kapalı bir regüler eğri $\boldsymbol{\gamma} : [a, b] \to \mathbb{R}^2$, periyodik uzantısı $\mathbb{R}$ üzerinde, $b - a$ periyoduyla $C^k$ sınıfından olan eğridir. $k = 1$ için bu, $\boldsymbol{\gamma}(a) = \boldsymbol{\gamma}(b)$ ve $\boldsymbol{\gamma}'(a) = \boldsymbol{\gamma}'(b)$ demektir. Birim teğeti $\mathbf{T} = \boldsymbol{\gamma}'/\lVert \boldsymbol{\gamma}' \rVert$, $[a, b]$ üzerinde süreklidir, bu yüzden @thm:gpc-lifting gereğince onun bir $\theta$ açı fonksiyonu vardır. $\mathbf{e}(\theta(b)) = \mathbf{T}(b) = \mathbf{T}(a) = \mathbf{e}(\theta(a))$ olduğundan, $\theta(b) - \theta(a)$ farkı $2\pi$'nin bir katıdır.

::: definition def:gpc-rotation-index (Dönme indeksi)
$[a, b]$ üzerinde $C^1$ sınıfından kapalı bir regüler düzlem eğrisi $\boldsymbol{\gamma}$ için **dönme indeksi** (rotation index) şu tam sayıdır:
$$ n_{\boldsymbol{\gamma}} = \frac{\theta(b) - \theta(a)}{2\pi} , $$
burada $\theta$, $\boldsymbol{\gamma}$'nın bir açı fonksiyonudur.
:::

::: lean def:gpc-rotation-index
:::

::: theorem thm:gpc-rotation-integer (Dönme indeksinin özellikleri)
$\boldsymbol{\gamma}$, $[a, b]$ üzerinde $C^1$ sınıfından kapalı bir regüler düzlem eğrisi olsun.

1. $n_{\boldsymbol{\gamma}}$ tam sayısı, açı fonksiyonunun seçimine bağlı değildir.
2. $h' > 0$ olan bir $t = h(u)$ yeniden parametrizasyonunda değişmez ve $u \mapsto \boldsymbol{\gamma}(a + b - u)$ ters çevirmesinde işaret değiştirir.
3. Başlangıç noktasına bağlı değildir: aynı eğri $c$'den $c + (b - a)$'ya kadar dolaşıldığında indeksi aynıdır.
4. $\boldsymbol{\gamma}$, $C^2$ sınıfından ve $L$ uzunluğunda ise ve $\boldsymbol{\beta}$ onun yay uzunluğu parametrizasyonu ise
$$ n_{\boldsymbol{\gamma}} = \frac{1}{2\pi} \int_0^L \kappa_s(s)\,ds . $$ {#eq:gpc-index-integral}
:::

::: proof
1. İki açı fonksiyonu bir sabitle farklıdır ve bu sabit $\theta(b) - \theta(a)$ içinde sadeleşir.

2. $h' > 0$ olmak üzere $\tilde{\boldsymbol{\gamma}} = \boldsymbol{\gamma} \circ h$ ise $\tilde{\boldsymbol{\gamma}}' = h'\,(\boldsymbol{\gamma}' \circ h)$ ifadesinin birim teğeti $\mathbf{T} \circ h$'dir, dolayısıyla $\theta \circ h$, $\tilde{\boldsymbol{\gamma}}$'nın bir açı fonksiyonudur. Uç noktalarda aynı değerleri alır. Ters çevrilmiş eğrinin birim teğeti $-\mathbf{T}(a + b - u) = \mathbf{e}(\theta(a + b - u) + \pi)$'dir, bu yüzden açısı $\theta(a) - \theta(b)$ kadar değişir.

3. $\boldsymbol{\gamma}$'yı $\mathbb{R}$'ye periyodik olarak uzatın ve @thm:gpc-lifting sonrasındaki açıklama gereğince $\mathbb{R}$ üzerinde bir $\theta$ açı fonksiyonu alın. $t \mapsto \theta(t + b - a) - \theta(t)$ fonksiyonu süreklidir ve $2\pi\mathbb{Z}$ içinde değer alır, bu yüzden sabittir. $t = c$ için değeri, $c$'den başlayan indeksin $2\pi$ katıdır; $t = a$ için değeri ise $2\pi n_{\boldsymbol{\gamma}}$'dir.

4. Madde 2 gereğince $\boldsymbol{\beta}$'yı kullanabiliriz ve @prop:gpc-angle-derivative gereğince onun açı fonksiyonu için $\theta' = \kappa_s$'dir. $0$'dan $L$'ye integral alın.
:::

@eq:gpc-index-integral ile verilen integral, teğetin toplam işaretli dönmesidir. Bazı kitaplar bunu dönme indeksinin tanımı olarak alır. Bu yalnızca $C^2$ sınıfından eğriler için işe yarar. Açı fonksiyonuyla verilen tanım ise yalnızca $C^1$ ister.

## Dolanım sayısı olarak indeks

N2'de kapalı bir eğrinin bir noktanın etrafında kaç kez dolandığını @def:winding-number ile verilen dolanım sayısıyla ölçmüştük. Dönme indeksi de bir dolanım sayısıdır: $\boldsymbol{\gamma}'$ hız eğrisinin dolanım sayısıdır. $\boldsymbol{\gamma}$ regüler olduğu için bu eğri hiçbir zaman $\mathbf{0}$'dan geçmez.

::: proposition prop:gpc-winding-tangent (Dolanım sayısı olarak dönme indeksi)
$C^2$ sınıfından kapalı bir regüler düzlem eğrisi $\boldsymbol{\gamma}$ için $n_{\boldsymbol{\gamma}} = w(\boldsymbol{\gamma}', \mathbf{0})$ olur.
:::

::: proof
$\boldsymbol{\gamma}' = (x', y')$ eğrisi kapalıdır ve $C^1$ sınıfındandır. @eq:li-winding gereğince şu eşitlikler geçerlidir:
$$ w(\boldsymbol{\gamma}', \mathbf{0}) = \frac{1}{2\pi} \int_a^b \frac{x'y'' - y'x''}{x'^2 + y'^2}\,dt = \frac{1}{2\pi} \int_a^b \kappa_s\, \lVert \boldsymbol{\gamma}' \rVert\,dt , $$
son adımda @eq:gpc-signed-formula kullanıldı. $ds = \lVert \boldsymbol{\gamma}' \rVert\,dt$ ile son integral $\int_0^L \kappa_s\,ds$ olur ve @eq:gpc-index-integral ispatı tamamlar.
:::

N2'deki @thm:winding-integer ispatında, $\boldsymbol{\gamma}(t) - \mathbf{p}$ için bir açı fonksiyonu integral alarak kurulmuştu. Bu yöntem, üzerinde integral alınacak $C^1$ sınıfından bir eğri ister. Önermenin $\boldsymbol{\gamma}$'nın $C^2$ sınıfından olmasını istemesinin nedeni budur. Yükseltme teoremi ise yalnızca süreklilik ister.

::: example ex:gpc-index-examples (Çemberler, sekiz şekli ve limaçon)
$(\cos kt, \sin kt)$, $0 \le t \le 2\pi$ çemberi $k$ kez dolanır. Açı fonksiyonu $kt + \pi/2$'dir, bu yüzden indeksi $k$'dir. Bu, $k \ne 0$ olan her tam sayı için geçerlidir.

$\boldsymbol{\gamma}(t) = (\sin t, \sin t\cos t)$, $0 \le t \le 2\pi$ sekiz şeklinde $\boldsymbol{\gamma}'(t) = (\cos t, \cos 2t) \ne \mathbf{0}$'dır. $R(x, y) = (-x, y)$, $y$ eksenine göre yansıma olsun. O zaman $\boldsymbol{\gamma}(t + \pi) = R\boldsymbol{\gamma}(t)$'dir, yani ikinci halka birincinin ayna görüntüsüdür. $\theta$, $[0, \pi]$ üzerinde bir açı fonksiyonuysa, $R\,\mathbf{e}(\alpha) = \mathbf{e}(\pi - \alpha)$ eşitliği $\pi - \theta(t - \pi)$'nin $[\pi, 2\pi]$ üzerinde bir açı fonksiyonu olduğunu gösterir. İki parça $t = \pi$ noktasında $2\pi$'nin bir katı farkıyla uyuşur ve bu katı ikinciye ekleriz. O zaman ikinci yarı $-(\theta(\pi) - \theta(0))$ kadar, birinci yarı $\theta(\pi) - \theta(0)$ kadar döner ve indeks $0$ olur.

@fig:li-winding-number içindeki $\boldsymbol{\gamma}(t) = (\tfrac12 + \cos t)(\cos t, \sin t)$ limaçonu, $\boldsymbol{\gamma} = \tfrac12 e^{it} + \tfrac12(e^{2it} + 1)$ karmaşık gösterimiyle en kolay incelenir. O zaman
$$ \boldsymbol{\gamma}'(t) = i e^{2it}\big(1 + \tfrac12 e^{-it}\big) . $$
Bir çarpımın açısı, çarpanların açılarının toplamıdır. Birinci çarpanın açı fonksiyonu $2t + \pi/2$'dir. İkinci çarpan, $1$ merkezli ve $\tfrac12$ yarıçaplı dairede yer alır, bu yüzden esas argümanı süreklidir ve $t = 0$ ile $t = 2\pi$ için aynı değere sahiptir. Böylece indeks $2$ olur. @exr:gpc-epicycle-proof aynı yöntemi bütün bir eğri ailesi için kullanır. @fig:gpc-rotation sekiz şeklini, basit bir eğriyi, limaçonu ve dördüncü bir eğriyi indeksleriyle gösteriyor.
:::

::: figure fig:gpc-rotation {fig=g3-gpc-rotation width=1.0}
Dönme indeksleri $0$, $1$, $2$ ve $-1$ olan dört kapalı eğri: sekiz şekli, dışbükey olmayan basit bir eğri, $r = \frac12 + \cos t$ limaçonu ve saat yönünde dolaşan $e^{-it} + 0.4\,e^{2it}$ eğrisi. Oklar parametrenin yönünü gösterir.
:::

## Regüler homotopiler

Eğri deforme edilirken, deformasyonun tamamı boyunca kapalı ve regüler kaldığı sürece dönme indeksi aynı kalır.

$[a, b]$ üzerinde iki kapalı regüler eğri $\boldsymbol{\gamma}_0$ ve $\boldsymbol{\gamma}_1$ arasındaki bir [regüler homotopi]{.idx}, $[a, b]$ üzerinde $C^1$ sınıfından kapalı regüler eğrilerin $\boldsymbol{\gamma}_u$, $0 \le u \le 1$ ailesidir. $(u, t) \mapsto \boldsymbol{\gamma}_u(t)$ ve $(u, t) \mapsto \boldsymbol{\gamma}_u'(t)$ dönüşümleri $[0, 1] \times [a, b]$ üzerinde sürekli olmalıdır. Örneğin $\boldsymbol{\gamma}_u(t) = (\cos t, (1 + u)\sin t)$, çemberi bir elipse deforme eder.

::: proposition prop:gpc-homotopy-invariant (Regüler homotopi altında indeks)
Bir regüler homotopiyle birbirine bağlanan iki kapalı regüler eğrinin dönme indeksleri aynıdır.
:::

::: proof
$\boldsymbol{\varphi}(u, t) = \boldsymbol{\gamma}_u'(t)/\lVert \boldsymbol{\gamma}_u'(t) \rVert$ dönüşümü, kompakt ve dışbükey bir küme olan $K = [0, 1] \times [a, b]$ dikdörtgeni üzerinde süreklidir. @thm:gpc-lifting gereğince bu dönüşümün $K$ üzerinde bir $\Theta$ açı fonksiyonu vardır. Her $u$ için $t \mapsto \Theta(u, t)$, $\boldsymbol{\gamma}_u$'nın bir açı fonksiyonudur. Bu yüzden $u \mapsto (\Theta(u, b) - \Theta(u, a))/2\pi$, $[0, 1]$ üzerinde sürekli ve tam sayı değerlidir, ara değer teoremi gereğince de sabittir.
:::

Demek ki indeksi $0$ olan sekiz şekli, regüler eğriler üzerinden indeksi $1$ olan bir çembere deforme edilemez. Birini ötekine dönüştüren bir deformasyonda eğrilerden birinin, sivri nokta gibi, $\boldsymbol{\gamma}_u' = \mathbf{0}$ olan bir noktası olmalıdır. Karşıtı da doğrudur. Bunu ispatsız olarak veriyoruz.

::: theorem thm:gpc-whitney-graustein (Whitney-Graustein)
$[a, b]$ üzerinde $C^1$ sınıfından iki kapalı regüler düzlem eğrisi, ancak ve ancak dönme indeksleri aynıysa bir regüler homotopiyle birbirine bağlanır [@whitney1937].
:::

Whitney'nin makalesi, kendini kestiği noktaların hepsi basit kesişim olan bir eğrinin indeksini de, her birine bir işaret verilen kesişim noktalarından hesaplar (@exr:gpc-whitney-paper).

::: check chk:gpc-rotation-index
1. $(3\cos t, -\sin t)$, $0 \le t \le 2\pi$ elipsinin dönme indeksini bulun.
2. $C^2$ sınıfından, uzunluğu $10$ olan kapalı bir eğrinin her yerde $\kappa_s \le 0.5$ olsun. Dönme indeksinin en çok $0$ olduğunu gösterin.
3. $\boldsymbol{\gamma}_u(t) = (u\cos t, u\sin t)$, $0 \le u \le 1$ çember ailesi neden bir regüler homotopi değildir?
:::
