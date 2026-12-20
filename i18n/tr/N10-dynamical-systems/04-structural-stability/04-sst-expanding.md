---
title: Çemberin genişleyen dönüşümleri
source: content/N10-dynamical-systems/04-structural-stability/04-sst-expanding.md
source_hash: "1c69518d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1'deki $E_2(x) = 2x \bmod 1$ ikiye katlama dönüşümü, çemberin her yayını $2$ kat uzatır. Periyodik noktaları yoğundur ve yörüngeleri ikili basamaklarla betimlenir (@eq:orb-doubling-binary). $E_2$'nin küçük bir değişikliği de yine her yayı uzatan bir dönüşümdür. Bu kısım, böyle bir dönüşümün $E_2$'ye eşlenik olduğunu periyodik fonksiyonlar uzayındaki bir büzülmeyle gösterir ve eşlenikliği ikili basamaklardan hesaplar.

## Genişleyen dönüşümler

$|d| \ge 2$ olan bir $d$ tam sayısı için $E_d(x) = dx \bmod 1$ yazın. Yükseltmesi $F$ olan, çemberin $C^1$ sınıfından bir $f$ dönüşümü için $f'(x) = F'(\tilde x)$ türevi, $x$'in yükseltmesi $\tilde x$'e ya da $F$'nin seçimine bağlı değildir.

::: definition def:sst-expanding (Genişleyen dönüşüm)
Çemberin $C^1$ sınıfından bir $f$ dönüşümü her $x$ için $|f'(x)| > 1$ koşulunu sağlıyorsa $f$'ye **genişleyen dönüşüm** (expanding map) denir.
:::

Çember kompakttır, bu yüzden genişleyen bir dönüşüm için bir $\mu > 1$ ile $|f'| \ge \mu$ olur. Türevin sıfırı yoktur, bu yüzden işareti sabittir. $F' \ge \mu$ ise $d = F(x + 1) - F(x) \ge \mu > 1$ olur, yani $f$'nin derecesi en az $2$'dir. $F' \le -\mu$ ise derece en çok $-2$'dir. $E_d$ dönüşümü genişleyendir, türevi $f' = d$'dir. @fig:orb-lift içindeki $F(x) = 2x + 0.12 \sin 2\pi x$ yükseltmesi için $F' \ge 2 - 0.24\pi > 1.24$ olur, yani bu dönüşüm derecesi $2$ olan genişleyen bir dönüşümdür.

Genişleyen bir dönüşüm bire bir değildir: her noktanın $|d|$ tane ters görüntüsü vardır. Her $x$'in, uzaklıkları uzatan bir yörüngesi vardır. $x$ ve $y$ yakınsa ve $f^n$, aralarındaki kısa yayı $n = 0, \ldots, k$ için kısa bir yaya gönderiyorsa, $f^k(x)$ ile $f^k(y)$ arasındaki yayın uzunluğu ilk uzunluğun en az $\mu^k$ katıdır. Yani yakın noktalar, aralarındaki uzaklık $1$ mertebesine gelene kadar üstel hızla birbirinden ayrılır.

## Eşleniklik

::: theorem thm:sst-expanding (Genişleyen dönüşümler $E_d$'ye eşleniktir)
$f$, $f' > 1$ olan, $d \ge 2$ dereceli genişleyen bir çember dönüşümü olsun. O zaman $f$, $E_d$'ye eşleniktir: çemberin $h \circ f = E_d \circ h$ eşitliğini sağlayan bir $h$ homeomorfizması vardır. $h$'nin yükseltmesi, $u$ sürekli ve periyodik olmak üzere $H = I + u$ biçimindedir ve şu eşitlik geçerlidir:
$$ H(x) = \lim_{n \to \infty} \frac{F^n(x)}{d^n} . $$ {#eq:sst-expanding-limit}
Özellikle, $f' > 1$ olan her genişleyen dönüşüm yapısal kararlıdır ve @exr:sst-expanding-reversing aynı sonucu $f' < -1$ için verir.
:::

::: proof
$F$, $f$'nin bir yükseltmesi olsun; yani $F(x + 1) = F(x) + d$ ve $F' \ge \mu > 1$. $u$ periyodik olmak üzere $H = I + u$ biçiminde olan ve şu koşulu sağlayan bir $H$ arıyoruz:
$$ H(F(x)) = d \, H(x) . $$ {#eq:sst-expanding-equation}
Böyle bir $H$, $H(x + 1) = H(x) + 1$ eşitliğini sağlar, bu yüzden çemberin $h \circ f = E_d \circ h$ koşulunu sağlayan bir $h$ dönüşümünü verir. @eq:sst-expanding-equation açık yazılırsa $F(x) + u(F(x)) = dx + d\,u(x)$ olur, yani $u = S(u)$ elde ederiz; burada $S$ şöyle tanımlıdır:
$$ S(u)(x) = \frac{F(x) - dx + u(F(x))}{d} . $$
$P$, periyodu $1$ olan sürekli fonksiyonların supremum normuyla oluşturduğu Banach uzayı olsun. $u \in P$ ise $S(u) \in P$ olur, çünkü $F(x) - dx$ fonksiyonunun periyodu $1$'dir ve $u(F(x + 1)) = u(F(x) + d) = u(F(x))$ olur. $u, v \in P$ için $\lVert S(u) - S(v) \rVert_\infty \le \lVert u - v \rVert_\infty / d$ olur. Yani $S$ bir büzülmedir ve @thm:cmap-banach gereğince $P$ içinde tek bir $u$ sabit noktası vardır.

$u_n = S^n(0)$ yinelemeleri $u$'ya yakınsar. $H_n = I + u_n$ olsun. O zaman $H_0 = I$ olur ve şu eşitlik geçerlidir:
$$ H_{n+1}(x) = x + \frac{F(x) - dx + u_n(F(x))}{d} = \frac{H_n(F(x))}{d} , $$
böylece $H_n = F^n / d^n$ elde edilir ve bu @eq:sst-expanding-limit eşitliğini ispatlar. Her $H_n$ artandır, bu yüzden $H$ limiti azalmayandır.

Bir $x < y$ için $H(x) = H(y)$ olduğunu varsayın. O zaman $H$, $[x, y]$ üzerinde sabittir. @eq:sst-expanding-equation gereğince her $z$ için $H(F^n(z)) = d^n H(z)$ olur, bu yüzden $H$, uzunluğu en az $\mu^n (y - x)$ olan $[F^n(x), F^n(y)]$ aralığında sabittir. Büyük $n$ için uzunluk $1$'i aşar ve bu durumda $H(z + 1) = H(z) + 1$ eşitliği bir çelişki verir. Yani $H$ kesin artandır. $H$ süreklidir ve $H(z + 1) = H(z) + 1$ eşitliğini sağlar, dolayısıyla $\mathbb{R}$'nin bir homeomorfizmasıdır ve $h$ çemberin bir homeomorfizmasıdır.

Son iddia için $\mu > 1$, $f'$ türevinin minimumu olsun ve $g$, $d_1(f, g) < \mu - 1$ olan bir $C^1$ dönüşüm olsun. O zaman $g' > 1$ olur ve $d_1(f, g)$ sonlu olduğu için $g$, $f$ ile aynı dereceye sahiptir. İlk kısım gereğince hem $f$ hem $g$, $E_d$'ye eşleniktir, dolayısıyla birbirlerine eşleniktir.
:::

$f' < -1$ olan, yani derecesi $d \le -2$ olan bir dönüşüm için aynı ispat, yine artan olan $H_n = F^n/d^n$ ile işler (@exr:sst-expanding-reversing). Eşleniklik yalnızca bir homeomorfizmadır. $f$'nin bir $p$ sabit noktasında bir $C^1$ eşleniklik $f'(p) = d$ verirdi; bu yüzden, $f$'nin her periyodik noktasının çarpanı $E_d$'ninkiyle aynı olmadıkça $h$ bir $C^1$ difeomorfizma değildir.

## Eşlenikliği ikili basamaklarla hesaplamak

$d = 2$ olsun ve $F(0) = 0$ olduğunu varsayın; bir sabit nokta her zaman vardır, çünkü $F(x) - x$ her gerçek değeri alır; bir dönme de onu $0$'a taşır. O zaman $u(0) = u(0)/2$ olur, yani $H(0) = 0$. $F(c) = 1$ koşulunu sağlayan tek bir $c \in (0, 1)$ vardır ve $H(c) = H(F(c))/2 = H(1)/2 = \frac12$ olur. Böylece $h$, $[0, c)$ aralığını $[0, \frac12)$ üzerine, $[c, 1)$ aralığını $[\frac12, 1)$ üzerine gönderir. $h(x)$'in ilk ikili basamağı ancak ve ancak $x \in [c, 1)$ ise $1$'dir. $h(f(x)) = 2h(x) \bmod 1$ eşitliği ikili basamakları kaydırdığı için, $h(x)$'in $k$ numaralı basamağı ancak ve ancak $f^k(x) \in [c, 1)$ ise $1$'dir. Dolayısıyla şu bulunur:
$$ h(x) = \sum_{k \ge 0} b_k 2^{-k-1} , \qquad b_k = \begin{cases} 1 & f^k(x) \in [c, 1) , \\ 0 & f^k(x) \in [0, c) . \end{cases} $$ {#eq:sst-coding}
$b_k$ basamakları, yörüngenin her adımda $[0, c)$ ve $[c, 1)$ ters görüntü yaylarından hangisine uğradığını kaydeder. Bu, noktaların ters görüntüleriyle kodlanmasıdır. İlk $n$ basamağı verilmiş noktalar uzunluğu en çok $\mu^{-n}$ olan tek bir yay oluşturur, çünkü $f^n$ bu yayı en az $\mu^n$ kat uzatarak çemberin tamamına gönderir.

::: algorithm alg:sst-circle-conjugacy (İkiye katlama dönüşümüne eşleniklik)
1. girdi: derecesi $2$ olan genişleyen bir dönüşümün $F(0) = 0$ koşulunu sağlayan artan bir $F$ yükseltmesi, bir $x \in [0, 1)$ noktası, bir $n$ basamak sayısı
2. $F(c) = 1$ olan $c$'yi $[0, 1]$ üzerinde ikiye bölme yöntemiyle bulun
3. $y = x$, $h = 0$, $w = \frac12$ olsun; şu adımı $n$ kez tekrarlayın: $y \ge c$ ise $h$'ye $w$ ekleyin; $y$ yerine $F(y) \bmod 1$, $w$ yerine $w/2$ koyun
4. $h(x)$'e $2^{-n}$ kadar yakın olan $h$ değerini döndürün
:::

```go file=examples/N10/torus/torus.go region=conjugacy
lo, hi := 0.0, 1.0
for k := 0; k < 100; k++ {
    m := (lo + hi) / 2
    if F(m) < 1 {
        lo = m
    } else {
        hi = m
    }
}
c := (lo + hi) / 2
y, h, w := x-math.Floor(x), 0.0, 0.5
for k := 0; k < n; k++ {
    if y >= c {
        h += w
    }
    y = F(y)
    y -= math.Floor(y)
    w /= 2
}
```

$F(x) = 2x + 0.12 \sin 2\pi x$ için $F(\frac12) = 1$ olur, yani $c = \frac12$. @fig:sst-expanding içindeki resim, @alg:sst-circle-conjugacy algoritmasıyla hesaplanan eşlenikliği gösterir; bu eşleniklik @eq:sst-expanding-limit limitiyle $10^{-12}$ duyarlılıkla uyuşur. $F(1 - x) = 2 - F(x)$ olduğu için eşleniklik $h(1 - x) = 1 - h(x)$ eşitliğini sağlar. Eşleniklik birim dönüşümden en çok $0.0635$ uzaktadır, ama $h(x) - x$ farkı pürüzlü bir fonksiyondur: $x$'teki küçük bir değişiklik uzaktaki $b_k$ basamaklarını değiştirir ve her değişiklik $h$'yi $\frac12$'nin bir kuvveti kadar kaydırır.

::: figure fig:sst-expanding {fig=n10-sst-expanding panels=2 width=1.0}
Yükseltmesi $F(x) = 2x + 0.12 \sin 2\pi x$ olan genişleyen dönüşümden ikiye katlama dönüşümüne giden $h$ eşlenikliği, @alg:sst-circle-conjugacy algoritmasıyla $50$ basamakla hesaplanmıştır. (a) $h$'nin grafiği (vurgulu), köşegene (gri) yakındır. (b) Büyüklüğü en çok $0.0635$ olan $h(x) - x$ farkı; $(0, \frac12)$ üzerinde çoğunlukla pozitif, $(\frac12, 1)$ üzerinde negatiftir ve her ölçekte pürüzlüdür.
:::

::: check chk:sst-expanding
1. $f(x) = 3x + 0.1 \sin 2\pi x \bmod 1$ genişleyen midir? Derecesi kaçtır?
2. $F(x) = 2x + 0.12 \sin 2\pi x$ için $h(0.3)$'ün ilk üç basamağını, yani $b_0, b_1, b_2$ basamaklarını hesaplayın.
3. $F(0) = 0$ iken neden $H(0) = 0$ olmalıdır ve $H$ neden $f$'nin $0$ sabit noktasını $E_2$'nin bir sabit noktasına göndermelidir?
:::
