---
title: "Paraboloit"
source: content/N13-harmonic-analysis/11-restriction/05-hrs-paraboloid.md
source_hash: "5851b58c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Genişletme olarak bir denklem

$u$, $\mathbb{R}^n \times \mathbb{R}$ üzerinde $\partial_t u = i \Delta u$'nun $u(\cdot, 0) = f \in \mathcal{S}(\mathbb{R}^n)$ olan çözümü olsun (@thm:fpde-schrodinger). $x$'e göre dönüşümü $e^{-4\pi^2 i t |\xi|^2} \hat f(\xi)$'dir, dolayısıyla
$$ u(x, t) = \int_{\mathbb{R}^n} e^{2\pi i (x \cdot \xi - 2\pi t |\xi|^2)} \, \hat f(\xi) \, d\xi . $$ {#eq:hrs-schrodinger}
Bu bir genişletme operatörüdür. Yüzey, $d\xi$ ölçüsüyle, $\mathbb{R}^{n+1}$'deki $\tau = -2\pi|\xi|^2$ paraboloididir ve üzerindeki fonksiyon $\hat f$'dir. Paraboloidin Gauss eğriliği $0$'dan farklıdır. Paraboloit kompakt değildir, ama kompaktlığın yerini alan bir simetrisi vardır: $u$ bir çözümse $u(\lambda x, \lambda^2 t)$ de bir çözümdür.

$n + 1$ boyutunda Stein-Tomas teoreminin eşlenik üssü $\frac{2(n+2)}{n}$'dir. $u$ için $L^q(\mathbb{R}^{n+1})$'de, bu $q$ ile ve sağda $\lVert \hat f \rVert_2 = \lVert f \rVert_2$ normuyla bir sınır bekleriz.

::: theorem thm:hrs-strichartz (Strichartz eşitsizliği) {lean="none: Mathlib has no Schrödinger equation and no space-time bounds for it"}
$n \ge 1$ ve $q = \frac{2(n+2)}{n}$ olsun. Öyle bir $C$ sabiti vardır ki $f \in L^2(\mathbb{R}^n)$ için $\partial_t u = i\Delta u$'nun $u(\cdot, 0) = f$ olan $u$ çözümü şunu sağlar:
$$ \Big( \int_{\mathbb{R}} \int_{\mathbb{R}^n} |u(x, t)|^q \, dx \, dt \Big)^{1/q} \le C \, \lVert f \rVert_2 . $$ {#eq:hrs-strichartz}
:::

Sabit tutulan her $t$ için $\lVert u(\cdot, t) \rVert_2 = \lVert f \rVert_2$'dir, dolayısıyla $u$, $L^2$'de küçülmez. Teorem, $u$'nun $L^q$'da zamanların çoğunda küçük olduğunu söyler. Çözüm yayılır (@fig:hrs-schrodinger).

::: figure fig:hrs-schrodinger {fig=n13-hrs-schrodinger width=0.95}
$n = 1$ için $|u(x, t)|$ modülü, büyük olduğu yerde daha koyu. Solda: $f(x) = e^{-x^2/2}$. Sağda: birbirine doğru $3$ hızıyla hareket eden iki $e^{-(x \pm 6)^2/2} \, e^{\pm 3ix/2}$ paketi. $t = 2$'de buluşurlar ve girişimleri şeritler oluşturur. Ortada $|u(0, 2)| = 2 \cdot 17^{-1/4} = 0.985$'tir.
:::

İspat $TT^*$ yöntemidir. Boyunca kestiğimiz değişken zamandır ve $\check\mu$'nün azalmasının yerini @prop:fpde-dispersion alır.

::: proof thm:hrs-strichartz
$U(t)f = u(\cdot, t)$ yazın. @eq:hrs-schrodinger gereğince $U(t)$, $L^2(\mathbb{R}^n)$ üzerinde, $U(t)U(s) = U(t+s)$ ve $U(t)^* = U(-t)$ olan üniter bir operatördür.

*Tek bir zaman.* $g \in \mathcal{S}(\mathbb{R}^n)$ ve $t \ne 0$ olsun. $\lVert U(t)g \rVert_2 = \lVert g \rVert_2$ ve $\lVert U(t)g \rVert_\infty \le (4\pi|t|)^{-n/2} \lVert g \rVert_1$'dir. $a = \frac{2}{n+2}$ olsun. O zaman $\frac1q = \frac{1-a}{2}$ ve $\frac{na}{2} = 1 - a$'dır. Riesz-Thorin teoremi gereğince
$$ \lVert U(t)g \rVert_q \le (4\pi|t|)^{-(1-a)} \, \lVert g \rVert_{q'} . $$ {#eq:hrs-one-time}

*Dual biçim.* $F \in C_c^\infty(\mathbb{R}^n \times \mathbb{R})$, $F_t = F(\cdot, t)$ ve $W(x) = \int_{\mathbb{R}} (U(-t)F_t)(x) \, dt$ olsun. $U(-t)F_t(x)$ fonksiyonu, sınırlı bir aralığın dışındaki $t$'ler için $0$'dır ve, $t$'ye göre düzgün olarak, $|x|$'in her kuvvetinden daha hızlı azalır. Demek ki aşağıdaki bütün integrallerde sırayı değiştirebiliriz. $f \in \mathcal{S}(\mathbb{R}^n)$ için
$$ \int_{\mathbb{R}} \int_{\mathbb{R}^n} u \, \overline{F} \, dx \, dt = \int_{\mathbb{R}} \langle U(t)f, F_t \rangle \, dt = \langle f, W \rangle , $$ {#eq:hrs-dual-form}
$$ \lVert W \rVert_2^2 = \int_{\mathbb{R}} \int_{\mathbb{R}} \langle U(-t)F_t, U(-s)F_s \rangle \, ds \, dt = \int_{\mathbb{R}} \int_{\mathbb{R}} \langle F_t, U(t - s)F_s \rangle \, ds \, dt . $$ {#eq:hrs-square}

*Zamanlar üzerinden toplam.* $\varphi(t) = \lVert F_t \rVert_{q'}$ olsun. Hölder eşitsizliği ve @eq:hrs-one-time gereğince son integral en çok şudur:
$$ C \int_{\mathbb{R}} \int_{\mathbb{R}} \varphi(t) \, |t - s|^{-(1-a)} \, \varphi(s) \, ds \, dt \le C \, \lVert \varphi \rVert_{q'} \, \lVert T_a \varphi \rVert_q \le C \, \lVert \varphi \rVert_{q'}^2 = C \, \lVert F \rVert_{q'}^2 . $$
Burada $T_a$, $1$ boyutundaki kesirli integraldir. Üsler @thm:hip-hls teoremine uyar: $\frac{1}{q'} - \frac1q = 1 - \frac2q = a$'dır ve $n \ge 1$ için $\frac{2(n+2)}{n+4} < \frac{n+2}{2}$ olduğundan $q' < \frac1a$'dır.

*Sonuç.* @eq:hrs-dual-form gereğince bütün $F \in C_c^\infty$ için $\big| \int \int u \, \overline F \, dx \, dt \big| \le C \, \lVert f \rVert_2 \lVert F \rVert_{q'}$'dür. $H$, $\mathbb{R}^{n+1}$ üzerinde, ölçüsü sonlu bir kümenin dışında $0$ olan bir basit fonksiyon olsun. $L^1$'de ve $L^{q'}$'de $F_k \to H$ olan $F_k \in C_c^\infty$ fonksiyonları vardır. $u$ fonksiyonu $\lVert \hat f \rVert_1$ ile sınırlıdır, dolayısıyla eşitsizlik $H$ için de geçerlidir. O zaman @lem:hip-converse, $f \in \mathcal{S}(\mathbb{R}^n)$ için @eq:hrs-strichartz eşitsizliğini verir. $f \in L^2$ için, $L^2$'de $f_k \to f$ olan $f_k \in \mathcal{S}(\mathbb{R}^n)$ alalım. $u_k$ çözümleri her $T$ için $L^2(\mathbb{R}^n \times [-T, T])$'de $u$'ya yakınsar. Demek ki bir alt dizi hemen her yerde $u$'ya yakınsar ve Fatou lemması $u$ için sınırı verir.
:::

Üs biriciktir, çünkü sınır ölçeklemeye uymalıdır (@exr:hrs-scaling). Diferansiyel denklem kitaplarında $x$'te ve $t$'de farklı üslerle sınırlar da vardır. Bize yalnızca bu gerekir.

## Gauss fonksiyonları

::: example ex:hrs-gaussian (Bir Gauss fonksiyonu için oran)
$f(x) = e^{-|x|^2/2}$ olsun; demek ki $\lVert f \rVert_2^2 = \pi^{n/2}$'dir. $\partial_t u = i\Delta u$'nun çözümü ve modülü şunlardır:
$$ u(x, t) = (1 + 2it)^{-n/2} \, e^{-\frac{|x|^2}{2(1 + 2it)}} , \qquad |u(x, t)| = (1 + 4t^2)^{-n/4} \, e^{-\frac{|x|^2}{2(1 + 4t^2)}} . $$ {#eq:hrs-gaussian}
$n = 2$ için üs $4$'tür ve
$$ \int_{\mathbb{R}} \int_{\mathbb{R}^2} |u|^4 \, dx \, dt = \int_{\mathbb{R}} \frac{1}{(1 + 4t^2)^2} \cdot \frac{\pi (1 + 4t^2)}{2} \, dt = \frac{\pi}{2} \int_{\mathbb{R}} \frac{dt}{1 + 4t^2} = \frac{\pi^2}{4} . $$
Demek ki @eq:hrs-strichartz eşitsizliğinin iki tarafının oranının dördüncü kuvveti $\frac14$'tür ve oran $2^{-1/2} = 0.7071$'dir. $n = 1$ için üs $6$'dır ve @exr:hrs-gaussian, $12^{-1/12} = 0.8130$ oranını verir.
:::

Demek ki $n = 2$ için $C \ge 2^{-1/2}$ ve $n = 1$ için $C \ge 12^{-1/12}$'dir. Bu sayılar @thm:fpde-schrodinger teoreminin $\partial_t u = i\Delta u$ denklemi içindir. $\Delta$'nın önünde bir $\frac12$ çarpanıyla değişirler. Her iki boyutta da bunlar en iyi sabitlerdir ve bunu @exr:hrs-foschi alıştırmasında ispatlarız. Maksimumu veren fonksiyonlar tam olarak $\operatorname{Re} a > 0$, $b \in \mathbb{C}^n$ ve $c \in \mathbb{C}$ olan $e^{-a|x|^2 + b \cdot x + c}$ fonksiyonlarıdır [@foschi2007].

::: check chk:hrs-paraboloid
1. $n = 2$ için $a$, $q$ ve $q'$ nedir?
2. İspat, $\mathbb{R}$'nin tümü üzerinde $\partial_t u = \Delta u$ ısı denklemi için neden işe yaramaz ve $t > 0$ ile bir @eq:hrs-strichartz sınırı yine de doğru mudur?
3. Hangi $f \in L^2(\mathbb{R}^n)$ için $\lVert u(\cdot, t) \rVert_q$ bütün $t$'ler için aynıdır?
:::
