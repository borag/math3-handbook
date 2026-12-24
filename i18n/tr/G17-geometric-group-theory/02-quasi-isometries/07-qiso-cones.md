---
title: Asimptotik koniler
source: content/G17-geometric-group-theory/02-quasi-isometries/07-qiso-cones.md
source_hash: "fbb17c7d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $(X, d)$ metrik uzayı için $(X, \frac1n d)$ uzayı, @fig:qiso-opening içindeki gibi, $X$'in $n$ uzaklığından görünüşüdür. Bu uzayların bir limitini istiyoruz ama $\frac1n d(x_n, y_n)$ sayılarının yakınsaması gerekmez. Bir ultrafiltre, her sınırlı dizi için bir limit seçer.

$\omega$, $\{1, 2, 3, \dots\}$ üzerinde, tümleyeni sonlu olan bütün kümeleri içeren bir [[set-ultrafilter|ultrafiltre]] olsun. @thm:club-ultrafilter-exists gereğince böyle bir ultrafiltre vardır. $(a_n)$ gerçek sayıların sınırlı bir dizisi olsun. O zaman öyle tek bir $a \in \mathbb{R}$ vardır ki $\{ n : |a_n - a| < \epsilon \} \in \omega$ bağıntısı bütün $\epsilon > 0$ için sağlanır. $a = \lim_\omega a_n$ yazarız. $a$'yı bulmak için bütün $a_n$'leri içeren bir aralığı iki yarıya bölün. Yarılardan biri için, $a_n$'nin bu yarıda olduğu $n$'lerin kümesi $\omega$'dadır. Bu yarıyla devam edin. Aralıklar bir $a$ noktasına büzülür. Yalnız bir $a$ vardır, çünkü ayrık iki kümenin her ikisi birden $\omega$'da olamaz. $\omega$ kümesi sonlu kesişimler altında kapalıdır, bu yüzden toplamlar, katlar, mutlak değerler ve $\leq$ için bilinen kurallar geçerlidir. $a_n$ yakınsarsa $\lim_\omega a_n$ bilinen limittir.

::: definition def:qiso-asymptotic-cone (Asimptotik koni)
$(X, d)$ bir metrik uzay ve $p \in X$ olsun. $X$'teki $(x_n)$ dizilerinden, $\frac1n d(p, x_n)$ sayıları sınırlı olanların hepsini alalım ve şöyle tanımlayalım:
$$ d_\omega\big( (x_n), (y_n) \big) = \lim_\omega \frac{d(x_n, y_n)}{n} . $$ {#eq:qiso-cone-metric}
Bu sayı $0$ ise iki diziyi özdeş sayalım. $[x_n]$ sınıflarının kümesine, $d_\omega$ metriğiyle birlikte, **asimptotik koni** (asymptotic cone) denir ve $\operatorname{Cone}_\omega(X)$ ile gösterilir.
:::

Başka bir $p$ noktası aynı dizileri ve aynı koniyi verir. Koni $\omega$'ya bağlı olabilir [@drutukapovich2018, Bölüm 10]. Sınırlı bir uzayın konisi bir noktadır.

::: theorem thm:qiso-cone-invariant (Kuazi izometrik uzayların konileri)
$f \colon X \to Y$, sabitleri $(L, C)$ olan bir kuazi izometrik gömme olsun. O zaman $\hat f[x_n] = [f(x_n)]$ eşitliği bir $\hat f \colon \operatorname{Cone}_\omega(X) \to \operatorname{Cone}_\omega(Y)$ dönüşümü tanımlar ve bu dönüşüm şunu sağlar:
$$ \frac1L d_\omega(\xi, \eta) \leq d_\omega(\hat f(\xi), \hat f(\eta)) \leq L \, d_\omega(\xi, \eta) . $$ {#eq:qiso-cone-map}
$f$ bir kuazi izometri ise $\hat f$ bir homeomorfizmadır.
:::

::: proof
@eq:qiso-embedding eşitsizliğini $n$'ye bölelim. Şunu elde ederiz:
$$ \frac1L \frac{d(x_n, y_n)}{n} - \frac{C}{n} \leq \frac{d(f(x_n), f(y_n))}{n} \leq L \frac{d(x_n, y_n)}{n} + \frac{C}{n} . $$
$y_n = p$ alınırsa bu, $(f(x_n))$ dizisinin $Y$ ve $f(p)$ taban noktası için alınan dizilerden biri olduğunu gösterir. $\frac{C}{n} \to 0$ olduğundan, $\lim_\omega$ limiti @eq:qiso-cone-map eşitsizliğini verir. Demek ki $\hat f$ iyi tanımlı, sürekli ve birebirdir, görüntüsü üzerindeki tersi de süreklidir. $f$ bir kuazi izometri ise $g$, @prop:qiso-inverse ile verilen kuazi ters olsun ve $[y_n] \in \operatorname{Cone}_\omega(Y)$ olsun. O zaman $x_n = g(y_n)$, $\operatorname{Cone}_\omega(X)$ uzayının bir noktasını verir ve $d(f(x_n), y_n) \leq C$ olur. Demek ki $\hat f[x_n] = [y_n]$.
:::

$C$ hatası yok oldu, geriye yalnızca $L$ çarpanı kaldı. @fig:qiso-cone, $\mathbb{Z}^2$'nin yuvarlarını koniye giden yolda gösteriyor.

::: figure fig:qiso-cone {fig=g17-qiso-cone width=1.0}
$n$ yarıçaplı, $0$ merkezli yuvar; $\mathbb{Z}^2$'de kelime metriği için, $\frac1n$ ölçeğinde çizilmiştir. (a) $n = 1$, $5$ nokta. (b) $n = 4$, $41$ nokta. (c) $n = 16$, $545$ nokta. Çizgi, konideki $|u_1| + |u_2| = 1$ birim küresidir.
:::

::: example ex:qiso-cone-lattice ($\mathbb{Z}^k$'nin konisi)
$\mathbb{Z}^k$ üzerinde standart tabana göre kelime metriğini alalım: $d(x, y) = \|x - y\|_1$, burada $\|u\|_1 = |u_1| + \dots + |u_k|$. $\frac1n \|x_n\|_1$ sayıları sınırlı olan bir dizi için, her koordinatta ayrı ayrı, $\Phi[x_n] = \lim_\omega \frac{x_n}{n} \in \mathbb{R}^k$ olsun. $\lim_\omega$ için kurallar şunu verir:
$$ d_\omega([x_n], [y_n]) = \lim_\omega \Big\| \frac{x_n}{n} - \frac{y_n}{n} \Big\|_1 = \big\| \Phi[x_n] - \Phi[y_n] \big\|_1 . $$
Demek ki $\Phi$ iyi tanımlıdır ve uzaklıkları korur. Örtendir: $v \in \mathbb{R}^k$ için $nv$'nin her koordinatını aşağı yuvarlayarak $x_n$'yi elde edin. Demek ki $\operatorname{Cone}_\omega(\mathbb{Z}^k)$, her $\omega$ için, $\mathbb{R}^k$ uzayının $\|\cdot\|_1$ normuyla alınmış hâlidir (@fig:qiso-cone).
:::

::: corollary cor:qiso-dimension (Bir kafesin boyutu)
$\mathbb{Z}^m$ ile $\mathbb{Z}^n$ kuazi izometrik ise $m = n$ olur.
:::

::: proof
@thm:qiso-cone-invariant ve @ex:qiso-cone-lattice gereğince $\mathbb{R}^m$ ile $\mathbb{R}^n$ homeomorftur. @cor:exc-invariance-dimension gereğince $m = n$ olur.
:::

::: check chk:qiso-cones
1. $\omega$, çift sayıların kümesini içersin. $\lim_\omega (-1)^n$ nedir?
2. $\operatorname{Cone}_\omega(\mathbb{Z}^2)$ uzayının hangi noktası $x_n = (\lfloor \sqrt n \rfloor, 3n)$ ile verilir?
3. $[0, \infty)$ yarı doğrusunun konisi nedir?
:::
