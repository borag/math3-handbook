---
title: "İyi bir taban neden yoktur"
source: content/C6-signal-processing/06-time-frequency/06-tfrq-balian-low.md
source_hash: "3c467358"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$g_{na, mb}$ atomları, kutusu küçük olan bir $g$ penceresi için, $L^2(\mathbb{R})$'nin bir ortonormal tabanını oluşturabilir mi? Böyle bir taban $ab = 1$ gerektirir: $ab > 1$ için çatı yoktur, $ab < 1$ için ise her zaman bir fazlalık vardır [@grochenig2001, Bölüm 7]. Var olan iki tabanla başlıyoruz (@fig:tfrq-extremes).

::: example ex:tfrq-extremes (İki ortonormal taban)
$a = b = 1$ olsun.

1. $g = \mathbf{1}_{[0, 1)}$ olsun. Sabit tutulan $n$ için $e^{2\pi i m t} \mathbf{1}_{[n, n + 1)}(t)$ fonksiyonları $L^2([n, n + 1))$'in bir ortonormal tabanıdır, dolayısıyla hepsi birlikte $L^2(\mathbb{R})$'nin bir ortonormal tabanıdır. Yayılım $\Delta(g) = \frac{1}{\sqrt{12}}$'dir. Ama $|\hat g(\xi)| = \frac{|\sin \pi\xi|}{\pi |\xi|}$'dir ve şu geçerlidir:
$$ \int_{-R}^R \xi^2 \, |\hat g(\xi)|^2 \, d\xi = \frac{1}{\pi^2} \int_{-R}^R \sin^2 \pi\xi \, d\xi = \frac{1}{\pi^2} \Big( R - \frac{\sin 2\pi R}{2\pi} \Big) . $$ {#eq:tfrq-box-energy}
Bu, sınırsız büyür, dolayısıyla $\Delta(\hat g) = \infty$'dur.
2. $g$, $\hat g = \mathbf{1}_{[-1/2, 1/2)}$ olan fonksiyon, yani $g(t) = \frac{\sin \pi t}{\pi t}$ olsun. $e^{2\pi i n m} = 1$ olduğundan $g_{n, m}$'nin dönüşümü $e^{-2\pi i n \xi} \, \hat g(\xi - m)$'dir. Demek ki 1. madde ve Plancherel teoremi gereğince bu da bir ortonormal tabandır. Şimdi $\Delta(\hat g) = \frac{1}{\sqrt{12}}$ ve $\Delta(g) = \infty$'dur.
:::

::: figure fig:tfrq-extremes {fig=c6-tfrq-extremes width=0.95}
İki ortonormal tabanın pencereleri (solda) ve dönüşümleri (sağda). $\mathbf{1}_{[-1/2, 1/2)}$ kutusu (üstte) zamanda kısadır ve dönüşümü yalnızca $\frac{1}{|\xi|}$ gibi azalır. $\frac{\sin \pi t}{\pi t}$ için (altta) roller yer değiştirir.
:::

Pencerenin bir sıçramasının bedeli, dönüşümünün sonsuz bir yayılımıdır. Daha pürüzsüz bir pencere daha iyisini yapabilir mi? Cevap **Balian-Low teoremi**dir.

::: theorem thm:tfrq-balian-low (Balian ve Low) {lean="none: Mathlib has no Balian-Low theorem, which needs the Zak transform and its zeros"}
$g \in L^2(\mathbb{R})$ ve $ab = 1$ olsun. $g$'nin $a$, $b$ adımlı Gabor sistemi $L^2(\mathbb{R})$'nin bir ortonormal tabanıysa şu geçerlidir:
$$ \Delta(g) = \infty \quad \text{ya da} \quad \Delta(\hat g) = \infty . $$ {#eq:tfrq-balian-low}
:::

::: proof
İspat Battle'ındır [@battle1988]. Konum ve frekans operatörlerini taban üzerinde karşılaştırırız.

$f(t) \mapsto \sqrt a \, f(at)$ dönüşümü üniterdir. $g_{na, mb}$'yi $e^{2\pi i m t} \sqrt a \, g(at - na)$'ya, yani $\sqrt a \, g(a \, \cdot)$ penceresinin $1$ ve $1$ adımlarına ait atomuna gönderir. İki yayılımı yalnızca $\frac1a$ ve $a$ çarpanlarıyla değiştirir. Demek ki $a = b = 1$ alabiliriz.

İki yayılımın da sonlu olduğunu varsayalım. O zaman $u(t) = t \, g(t)$ fonksiyonu ve $\hat v(\xi) = \xi \, \hat g(\xi)$ olan $v$ fonksiyonu $L^2(\mathbb{R})$'dedir. İlk iddia şudur:
$$ \langle u, g_{n, m} \rangle = \langle g_{-n, -m}, u \rangle , \qquad \langle v, g_{n, m} \rangle = \langle g_{-n, -m}, v \rangle , \qquad n, m \in \mathbb{Z} . $$ {#eq:tfrq-battle}
$t = s + n$ ve $e^{2\pi i m n} = 1$ ile şu geçerlidir:
$$ \langle u, g_{n, m} \rangle = \int_{\mathbb{R}} t \, \overline{g(t)} \, e^{2\pi i m t} g(t - n) \, dt = \int_{\mathbb{R}} (s + n) \, \overline{g(s + n)} \, e^{2\pi i m s} g(s) \, ds = \langle g_{-n, -m}, u \rangle + n \, \langle g_{-n, -m}, g \rangle . $$
Son terim $0$'dır: $n = 0$ için $n$ çarpanı nedeniyle, $n \ne 0$ için ise $g_{-n, -m}$ ve $g = g_{0, 0}$ ortogonal olduğu için. $v$ için dönüşümleri kullanırız. Plancherel teoremi ve $\xi = \eta + m$ yerine koyması gereğince
$$ \langle v, g_{n, m} \rangle = \int_{\mathbb{R}} \xi \, \overline{\hat g(\xi)} \, e^{-2\pi i n \xi} \hat g(\xi - m) \, d\xi = \langle g_{-n, -m}, v \rangle + m \, \langle g_{-n, -m}, g \rangle , $$
olur ve yine son terim $0$'dır.

Atomlar bir ortonormal tabandır, dolayısıyla Parseval özdeşliği (@thm:hilb-parseval) ve @eq:tfrq-battle şunu verir:
$$ \langle u, v \rangle = \sum_{n, m} \langle u, g_{n, m} \rangle \, \langle g_{n, m}, v \rangle = \sum_{n, m} \langle g_{-n, -m}, u \rangle \, \langle v, g_{-n, -m} \rangle = \langle v, u \rangle . $$
Demek ki $\langle u, v \rangle$ gerçektir. Ama dönüşümü $2\pi i \xi \hat g$ olan fonksiyon $2\pi i v$'dir ve @eq:uncp-cs eşitliğinin ilk kısmı $f = g$ için şunu söyler:
$$ \lVert g \rVert^2 = -2 \operatorname{Re} \langle u, 2\pi i v \rangle = 4\pi \operatorname{Im} \langle u, v \rangle = 0 . $$
Bu, $\lVert g \rVert = 1$ ile çelişir.
:::

Teorem çatılar için de geçerlidir: $ab = 1$ olan bir Gabor sistemi bir çatıysa $\Delta(g) = \infty$ ya da $\Delta(\hat g) = \infty$'dur. Bunu ispatsız ifade ediyoruz; bkz. [@benedetto1994] ve [@grochenig2001, Bölüm 8]. Özel olarak Gabor'un seçimi, yani $ab = 1$ olan Gauss penceresi, bir çatı vermez. $ab < 1$ için, @prop:tfrq-smooth-tight önermesinin gösterdiği gibi, engel ortadan kalkar. Demek ki üstel fonksiyonlar için bir ortonormal taban ile iyi bir pencere arasında seçim yapmak zorundayız.

::: check chk:tfrq-balian-low
1. $R = 100$ için @eq:tfrq-box-energy içindeki integrali hesaplayın.
2. @ex:tfrq-cosine-bump örneğindeki kosinüs tümseğinin iki sonlu yayılımı vardır. Neden teoremle çelişmez?
3. İspat, atomların tam olduğunu nerede kullanır?
:::
