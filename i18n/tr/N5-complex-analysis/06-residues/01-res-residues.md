---
title: Rezidüler
source: content/N5-complex-analysis/06-residues/01-res-residues.md
source_hash: "dd854699"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f$, $0 < |z - a| < r$ delinmiş diski üzerinde holomorf olsun. Laurent teoremine (@thm:laur-laurent) göre fonksiyonun şu açılımı vardır:
$$ f(z) = \sum_{n = -\infty}^{\infty} c_n (z - a)^n , \qquad 0 < |z - a| < r , $$ {#eq:res-laurent}
Bu seri, $0 < \rho < r$ olan her $C(a, \rho)$ çemberi üzerinde düzgün yakınsar. Serinin böyle bir çember üzerinde terim terim integralini alın (@prop:cint-uniform-limit). @prop:cint-circle-powers gereğince $n \ne -1$ olan her terim $0$ verir, $n = -1$ terimi ise $2\pi i \, c_{-1}$ verir. Böylece $f$'nin çember üzerindeki integrali, serinin tek bir katsayısına bağlıdır.

## Tanım

::: definition def:res-residue (Rezidü)
$f$, $0 < |z - a| < r$ üzerinde holomorf olsun. Yani $a$, $f$'nin yalıtılmış bir tekil noktasıdır ya da $f$'nin holomorf olduğu bir noktadır. @eq:res-laurent serisinin $c_{-1}$ katsayısına $f$'nin $a$ noktasındaki **rezidü**sü (residue) denir. Bunu $\operatorname{Res}(f, a)$ ile gösteririz. $0 < \rho < r$ olan her $\rho$ için
$$ \operatorname{Res}(f, a) = \frac{1}{2\pi i} \oint_{C(a, \rho)} f(z) \, dz . $$ {#eq:res-residue-integral}
:::

::: lean def:res-residue
:::

Rezidü yalnızca $f$'nin $a$ yakınındaki değerlerine bağlıdır ve doğrusaldır: $\operatorname{Res}(\alpha f + \beta g, a) = \alpha \operatorname{Res}(f, a) + \beta \operatorname{Res}(g, a)$. $f$, $a$ noktasında holomorfsa ya da orada kaldırılabilir tekil noktası varsa, $n < 0$ olan bütün katsayılar $0$'dır ve rezidü $0$'dır. $\frac{1}{z - a}$ fonksiyonunun $a$ noktasındaki rezidüsü $1$, $\frac{1}{(z - a)^2}$ fonksiyonunun rezidüsü ise $0$'dır. Demek ki mertebesi $2$ olan bir kutbun rezidüsü $0$ olabilir.

::: example ex:res-essential (Esaslı tekil noktada bir rezidü)
Üstel fonksiyonun serisi, $z \ne 0$ için $e^{1/z} = \sum_{n \ge 0} \frac{1}{n!} z^{-n}$ verir. $z^{-1}$ katsayısı $1$'dir, dolayısıyla $\operatorname{Res}(e^{1/z}, 0) = 1$. Aynı biçimde $z^2 e^{1/z}$ fonksiyonunun $z^{-1}$ katsayısı, $z^2 \cdot \frac{1}{3!} z^{-3}$ teriminden gelen $\frac{1}{3!}$'dir ve $0$ noktasındaki rezidüsü $\frac16$'dır.
:::

Esaslı tekil noktada tek genel yöntem seridir. Kutuplarda ise tam bir seri gerektirmeyen kurallar vardır.

## Basit kutuplar

::: proposition prop:res-simple-pole (Basit kutuplarda rezidüler)
1. $f$'nin $a$ noktasında mertebesi $1$ olan bir kutbu varsa, $\operatorname{Res}(f, a) = \lim_{z \to a} (z - a) f(z)$ olur.
2. $g$ ve $h$, $a$ yakınında holomorf olsun ve $h(a) = 0$, $h'(a) \ne 0$ olsun. O zaman
$$ \operatorname{Res}\Big( \frac{g}{h}, a \Big) = \frac{g(a)}{h'(a)} . $$ {#eq:res-simple-pole}
:::

::: proof
Madde 1. @eq:res-laurent serisi $f(z) = \frac{c_{-1}}{z - a} + \sum_{n \ge 0} c_n (z - a)^n$ biçimindedir, yani $(z - a) f(z) = c_{-1} + \sum_{n \ge 0} c_n (z - a)^{n+1}$. Sağdaki kuvvet serisi $a$ noktasında süreklidir ve oradaki değeri $c_{-1}$'dir.

Madde 2. $h$'nin $a$ noktasındaki Taylor serisi $h'(a)(z - a)$ ile başlar, dolayısıyla $h(z) = (z - a) h_1(z)$ yazılır. Burada $h_1$, $a$ yakınında holomorftur ve $h_1(a) = h'(a) \ne 0$'dır. Bu durumda $(z - a) \frac{g(z)}{h(z)} = \frac{g(z)}{h_1(z)} \to \frac{g(a)}{h'(a)}$ olur. $g(a) \ne 0$ ise kutup basittir ve 1. madde uygulanır. $g(a) = 0$ ise tekil nokta kaldırılabilirdir ve iki taraf da $0$'dır.
:::

::: lean prop:res-simple-pole
:::

::: example ex:res-quartic ($1/(1 + z^4)$ fonksiyonunun kutupları)
$1 + z^4$ ifadesinin sıfırları, $k = 0, 1, 2, 3$ için $a_k = e^{i\pi(2k+1)/4}$ olan dört sayıdır. $4z^3$ türevi bu noktalarda $0$ değildir ve @eq:res-simple-pole şunu verir:
$$ \operatorname{Res}\Big( \frac{1}{1 + z^4}, a_k \Big) = \frac{1}{4 a_k^3} = \frac{a_k}{4 a_k^4} = -\frac{a_k}{4} , $$
çünkü $a_k^4 = -1$. $a_0 = e^{i\pi/4} = \frac{1 + i}{\sqrt2}$ noktasında rezidü $-\frac{1 + i}{4\sqrt2}$'dir.
:::

::: example ex:res-cot ($\pi \cot \pi z$ fonksiyonunun rezidüleri)
$g(z) = \pi \cos \pi z$ ve $h(z) = \sin \pi z$ olsun. $h$'nin sıfırları $n$ tam sayılarıdır (@prop:cps-trig-zeros) ve $h'(n) = \pi \cos \pi n = \pm \pi \ne 0$'dır. Dolayısıyla $\pi \cot \pi z = g/h$ fonksiyonunun her tam sayıda basit bir kutbu vardır ve rezidüsü $\frac{\pi \cos \pi n}{\pi \cos \pi n} = 1$'dir. Aynı biçimde $\frac{\pi}{\sin \pi z}$ fonksiyonunun $n$ noktasındaki rezidüsü $\frac{\pi}{\pi \cos \pi n} = (-1)^n$'dir. @sec:res-sums her iki fonksiyonu da kullanır.
:::

## Yüksek mertebeden kutuplar

::: proposition prop:res-higher-pole (Mertebesi $m$ olan kutuplarda rezidüler) {lean="none: needs the iterated derivatives of a removable extension and the limit of these derivatives; the proof is long"}
$f$'nin $a$ noktasında mertebesi $m$ olan bir kutbu varsa,
$$ \operatorname{Res}(f, a) = \frac{1}{(m - 1)!} \lim_{z \to a} \frac{d^{m-1}}{dz^{m-1}} \big( (z - a)^m f(z) \big) . $$ {#eq:res-higher-pole}
:::

::: proof
@eq:res-laurent serisi $n = -m$ terimiyle başlar. Dolayısıyla $g(z) = (z - a)^m f(z) = \sum_{n \ge -m} c_n (z - a)^{n+m}$, $a$ yakınında bir kuvvet serisidir. $c_{-1}$ katsayısı, bu serinin $(z - a)^{m-1}$ katsayısıdır ve Bölüm 4'teki Taylor katsayıları formülü gereğince $g^{(m-1)}(a)/(m - 1)!$'e eşittir. $g^{(m-1)}$ türevi $a$ noktasında süreklidir, bu yüzden oradaki değeri limittir.
:::

$f(z) = \frac{1}{(z^2 + 1)^2}$ için $i$ noktası mertebesi $2$ olan bir kutuptur. Burada $g(z) = (z - i)^2 f(z) = (z + i)^{-2}$ ve $g'(z) = -2(z + i)^{-3}$ olur. Böylece $\operatorname{Res}(f, i) = -2 (2i)^{-3} = \frac{-2}{-8i} = -\frac{i}{4}$.

Formül $m - 1$ türev gerektirir ve kısa bir seri çoğu zaman daha hızlıdır. $\cot$ fonksiyonunun $0$ yakınındaki serisine ihtiyacımız var. $\sin w = w (1 - \frac{w^2}{6} + \frac{w^4}{120} - \dots)$ ve $\cos w = 1 - \frac{w^2}{2} + \frac{w^4}{24} - \dots$ ile serileri bölmek şunu verir:
$$ \pi \cot \pi z = \frac{1}{z} - \frac{\pi^2}{3} z - \frac{\pi^4}{45} z^3 - \dots , \qquad 0 < |z| < 1 . $$ {#eq:res-cot-series}
Bölüm 5 bütün katsayıları Bernoulli sayılarıyla yazar (@prop:laur-bernoulli). @eq:res-cot-series serisinden, $\frac{\pi \cot \pi z}{z^2}$ fonksiyonunun $0$ noktasında mertebesi $3$ olan bir kutbu olduğu ve rezidüsünün, $\pi \cot \pi z$ içindeki $z$ katsayısı olan $-\frac{\pi^2}{3}$ olduğu görülür. @eq:res-higher-pole için $\pi z \cot \pi z$ fonksiyonunun iki türevi gerekirdi.

## Sonsuzdaki rezidü

$|z| > R$ üzerinde holomorf olan bir fonksiyonun orada $f(z) = \sum_{n \in \mathbb{Z}} c_n z^n$ Laurent serisi vardır ve $\rho > R$ olan bir $C(0, \rho)$ çemberi üzerindeki integrali, yukarıdaki gibi $2\pi i \, c_{-1}$'dir. Çember $0$ etrafında saat yönünün tersine döner, dolayısıyla genişletilmiş düzlemin $\infty$ noktası etrafında saat yönünde döner. Sonraki tanımdaki işaret bununla açıklanır.

::: definition def:res-residue-infinity (Sonsuzdaki rezidü)
$f$, $|z| > R$ üzerinde holomorf olsun. $f$'nin $\infty$ noktasındaki rezidüsü
$$ \operatorname{Res}(f, \infty) = -\frac{1}{2\pi i} \oint_{C(0, \rho)} f(z) \, dz = -c_{-1} , \qquad \rho > R . $$ {#eq:res-residue-infinity}
:::

::: lean def:res-residue-infinity
:::

$z = 1/w$ değişken değiştirmesi $C(0, \rho)$ çemberini saat yönünde dönen $C(0, 1/\rho)$ çemberine götürür ve $dz = -dw/w^2$ olur. Buradan $\operatorname{Res}(f, \infty) = -\operatorname{Res}\big( f(1/w)/w^2, 0 \big)$ çıkar. Örneğin $\operatorname{Res}(\frac1z, \infty) = -1$'dir, oysa $\frac1z$ fonksiyonu Bölüm 5'teki anlamda $\infty$ noktasında holomorftur (@def:laur-infinity). $\deg Q \ge \deg P + 2$ olan bir $P/Q$ rasyonel fonksiyonu için büyük $|z|$ değerlerinde $|f(z)| \le K/|z|^2$ olur, dolayısıyla $c_{-1} = 0$ ve $\infty$ noktasındaki rezidüsü $0$'dır.

::: check chk:res-residues
1. $\frac{z}{z^2 - 1}$ fonksiyonunun $1$ ve $-1$ noktalarındaki rezidülerini bulun.
2. $\frac{e^z}{z^2}$ fonksiyonunun $0$ noktasındaki rezidüsünü bulun.
3. $z^3 e^{1/z}$ fonksiyonunun $0$ noktasındaki rezidüsünü ve $\frac{z^2 + 1}{z^3}$ fonksiyonunun $\infty$ noktasındaki rezidüsünü bulun.
:::
