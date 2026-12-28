---
title: Homotopi denkliği
source: content/G5-algebraic-topology/01-homotopy/03-htpy-equivalence.md
source_hash: "75bf5fa1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir homeomorfizmanın tersi vardır. Bir homotopi denkliğinin ise homotopi farkıyla bir tersi vardır. Katı bir halkanın bir çembere benzemesi bu anlamdadır.

## Homotopi denklikleri

::: definition def:htpy-equivalence (Homotopi denkliği)
$g f \simeq \mathrm{id}_X$ ve $f g \simeq \mathrm{id}_Y$ olacak biçimde bir $g \colon Y \to X$ dönüşümü varsa, $f \colon X \to Y$ dönüşümüne **homotopi denkliği** (homotopy equivalence) denir. Bu durumda $g$, $f$'nin bir homotopi tersidir. Birinden ötekine bir homotopi denkliği varsa iki uzayın **homotopi tipi** (homotopy type) aynıdır; bu uzaylara homotopi denk de denir. Bunu $X \simeq Y$ ile yazarız.
:::

::: lean def:htpy-equivalence
:::

Bir homeomorfizma, tersi homotopi tersi olmak üzere bir homotopi denkliğidir. $X \simeq Y$ bağıntısı uzaylar üzerinde bir denklik bağıntısıdır. Yansımalılık ve simetri tanımdan gelir. Geçişkenlik için $f \colon X \to Y$ ve $f' \colon Y \to Z$ dönüşümlerinin homotopi tersleri $g$ ve $g'$ olsun. O zaman @prop:htpy-composition gereğince
$$ (g g')(f' f) = g (g' f') f \simeq g \, \mathrm{id}_Y \, f = g f \simeq \mathrm{id}_X , $$
ve aynı biçimde $(f' f)(g g') \simeq \mathrm{id}_Z$ olur.

$X \simeq X'$ ve $Y \simeq Y'$ ise, homotopi denklikleriyle bileşke, @prop:htpy-composition gereğince $[X, Y]$ kümesinden $[X', Y']$ kümesine birebir örten bir dönüşüm verir. Yani dönüşümlerin homotopi sınıflarından kurulan her değişmez, homotopi tipinin de bir değişmezidir. Bölüm 2'deki temel grup bu yolla kurulur.

::: definition def:htpy-contractible (Büzülebilir uzay)
Bir noktanın homotopi tipine sahip olan $X$ uzayına **büzülebilir uzay** (contractible space) denir.
:::

::: lean def:htpy-contractible
:::

$X \simeq \{ * \}$ olsun; bunu $f \colon X \to \{ * \}$ ve $g \colon \{ * \} \to X$ dönüşümleri sağlasın ve $x_0 = g(*)$ olsun. O zaman $f g = \mathrm{id}$ olur ve $g f$, $x_0$ değerli sabit dönüşümdür. Demek ki $X$ ancak ve ancak boş değilse ve birim dönüşümü sıfıra homotop ise büzülebilirdir (@exr:htpy-contractible-id). @prop:htpy-convex gereğince $\mathbb{R}^n$ içindeki boş olmayan her dışbükey küme büzülebilirdir. Bir noktasına göre yıldız biçimli olan her küme de $H(x, t) = (1 - t) x + t c$ homotopisiyle büzülebilirdir. Özellikle $\mathbb{R}^n$ ve $D^n$ diski büzülebilirdir. Büzülebilir bir uzaya giden her dönüşüm sıfıra homotoptur ve büzülebilir bir uzaya giden herhangi iki dönüşüm birbirine homotoptur (@exr:htpy-into-contractible).

## Delinmiş uzay

::: proposition prop:htpy-punctured-space (Delinmiş uzay)
$n \ge 1$ için $\mathbb{R}^n \setminus \{ 0 \}$ uzayı, $S^{n-1}$ küresinin homotopi tipine sahiptir.
:::

::: proof
$i \colon S^{n-1} \to \mathbb{R}^n \setminus \{ 0 \}$ içerme dönüşümü olsun ve $r(x) = x / |x|$ olsun. O zaman $r i = \mathrm{id}$ olur. Şu homotopi birim dönüşümden $i r$'ye gider:
$$ H(x, t) = (1 - t) x + t \frac{x}{|x|} = \Bigl( 1 - t + \frac{t}{|x|} \Bigr) x $$
Bu homotopi süreklidir ve hiçbir zaman $0$ değerini almaz, çünkü $H(x, t)$, $x$'in pozitif bir katıdır. Yani $i r \simeq \mathrm{id}$ olur.
:::

::: lean prop:htpy-punctured-space
:::

Her nokta, @fig:htpy-punctured-plane içindeki gibi, orijinden çıkan ışını boyunca birim küreye doğru hareket eder. Kürenin noktaları hiç hareket etmez. @sec:htpy-retraction kısmında böyle bir homotopiye deformasyon retraksiyonu denir.

::: figure fig:htpy-punctured-plane {fig=g5-htpy-punctured-plane width=0.7}
Orijin çıkarılmış düzlem, birim çembere büzülüyor. Her $x$ noktası kendi ışını boyunca $x / |x|$ noktasına gider: çemberin dışındaki noktalar içeri, içindeki noktalar dışarı hareket eder. Oklar $24$ noktanın hareketini gösterir. Gri eğri, yarıçapı $2.2$ olan çemberin $H_{1/2}$ altındaki görüntüsüdür ve bu yarıçapı $1.6$ olan çemberdir.
:::

$n = 1$ için önerme, $\mathbb{R} \setminus \{ 0 \}$ uzayının $S^0 = \{ -1, 1 \}$ yani iki noktanın homotopi tipine sahip olduğunu söyler. $n = 2$ için bir noktası çıkarılmış düzlem, çemberin homotopi tipine sahiptir.

## Möbius şeridi ve dolu simit

::: example ex:htpy-mobius (Möbius şeridi)
Möbius şeridi $M$, her $y$ için $(0, y)$ noktası $(1, -y)$ noktasına yapıştırılmış $[0, 1] \times [-1, 1]$ karesi olsun. Ortadaki $y = 0$ doğru parçası, $M$'nin bir $C$ alt uzayı olur. $(s, y) \mapsto (\cos 2 \pi s, \sin 2 \pi s)$ dönüşümü yapıştırmaya uyar, bu yüzden $M \to S^1$ dönüşümünü verir (@thm:spq-quotient-universal). Bunun $C$'ye kısıtlaması, kompakt bir uzaydan Hausdorff bir uzaya giden sürekli bir birebir örten bir dönüşümdür, dolayısıyla @thm:tcpt-homeomorphism gereğince $C \cong S^1$ olur. Kare üzerinde şu homotopiyi tanımlayın:
$$ J((s, y), t) = (s, (1 - t) y) . $$
Bu homotopi yapıştırmaya uyar: $J((0, y), t) = (0, (1 - t) y)$ noktası $(1, -(1 - t) y) = J((1, -y), t)$ noktasına yapıştırılmıştır. Böylece @cor:htpy-quotient-homotopy gereğince $M$ üzerinde bir $H$ homotopisi verir. Şimdi $H_0 = \mathrm{id}_M$ olur, $H_1$ dönüşümü $M$'yi $C$ üzerine gönderir ve her $H_t$, $C$'nin noktalarını sabit tutar. $i \colon C \to M$ içerme dönüşümü ve $r = H_1 \colon M \to C$ ile $r i = \mathrm{id}_C$ ve $i r = H_1 \simeq \mathrm{id}_M$ elde ederiz. Yani $M \simeq C \cong S^1$ olur (@fig:htpy-mobius).
:::

::: figure fig:htpy-mobius {fig=g5-htpy-mobius width=0.9}
Möbius şeridi, orta çemberine büzülüyor. (a) $t = 0$ anındaki şerit, orta çemberiyle birlikte uzayda çizilmiş. (b) $t = 1/2$ anındaki şerit, yarı genişlikte. (c) $t = 1$ anındaki orta çember. Şeridi enine kesen her doğru parçası, orta çember üzerindeki orta noktasına büzülür.
:::

Dolu simit $S^1 \times D^2$ de $((z, w), t) \mapsto (z, (1 - t) w)$ dönüşümüyle aynı biçimde $S^1 \times \{ 0 \}$ çemberine büzülür (@exr:htpy-solid-torus). Yani @fig:htpy-opening içindeki çörek çemberin homotopi tipine sahiptir, kahve fincanı da öyle.

## Büyük harfler

::: example ex:htpy-letters (Büyük harfler)
Büyük harfleri @fig:htpy-letters içindeki gibi, doğru parçalarının ve yayların birleşimi olarak çizin. Bunların çoğunun bir kolu vardır: serbest bir ucu olan ve harfin geri kalanı $L'$ ile tek bir $p$ uç noktasında kesişen bir $a$ çizgisi. $a$'nın her noktasını $a$ boyunca $p$'ye götürmek, $L'$'yü sabit tutan bir homotopidir. Bu, $r i = \mathrm{id}$ ve $i r \simeq \mathrm{id}_L$ olan bir $r \colon L \to L'$ dönüşümü verir, yani $L \simeq L'$ olur. Kolları birbiri ardına kaldırın.

1. C, E, F, G, H, I, J, K, L, M, N, S, T, U, V, W, X, Y ve Z harfleri döngüsü olmayan tek bir çizgiye, sonra bir noktaya dönüşür. Bunlar büzülebilirdir. Bu 19 harf eder.
2. A, D, O, P, Q ve R harfleri çembere homeomorf olan bir döngüye dönüşür. Bu 6 harf eder.
3. B harfi, gövdenin ortasında buluşan iki döngüye dönüşür. Bu harf $S^1 \vee S^1$ uzayına homeomorftur.
:::

::: figure fig:htpy-letters {fig=g5-htpy-letters width=0.95}
Tırnaksız bir yazı tipindeki 26 büyük harf, gri renkte, üç homotopi tipine ayrılmış. 19 harf büzülebilirdir, 6 harf çemberin homotopi tipine, B harfi ise sekiz şeklinin homotopi tipine sahiptir. Her harfin üzerinde, kollar kaldırıldıktan sonra geriye kalan kısım renkli çizilmiştir: bir nokta, bir döngü ya da iki döngü.
:::

Demek ki en çok üç sınıf vardır. Bir nokta, çember ve sekiz şekli farklı homotopi tiplerinde midir? Bölüm 2 çemberin büzülebilir olmadığını, Bölüm 3 ise sekiz şeklinin çemberin homotopi tipine sahip olmadığını gösterir.

## Tarak uzayı

@prop:tcon-comb içindeki $P$ tarak uzayı, yani $[0, 1] \times \{ 0 \}$ tabanı ile $\{ 0 \} \times [0, 1]$ ve $n \ge 1$ için $\{ 1/n \} \times [0, 1]$ dişlerinden oluşan uzay da büzülebilirdir. @sec:htpy-retraction kısmı bir büzülme verir ve $P$'nin bazı noktalarının bir büzülme boyunca sabit kalamadığını gösterir.

::: check chk:htpy-equivalence
1. $\{ 1 \}$ kümesinden $\mathbb{R} \setminus \{ 0 \}$ içine içerme dönüşümünün bir homotopi denkliği olmadığını gösterin. ($[\{ * \}, \cdot\,]$ kümesine bakın.)
2. Aynı yazı tipinde çizilen 0, 1, 6, 8 ve 9 rakamları @ex:htpy-letters içindeki hangi sınıfa girer?
3. $\mathbb{R}^2$ içindeki $1 \le |x| \le 2$ dairesel halkasının $S^1$'in homotopi tipine sahip olduğunu gösterin.
:::
