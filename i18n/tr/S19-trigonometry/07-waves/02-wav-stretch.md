---
title: "Genlik ve periyot"
source: content/S19-trigonometry/07-waves/02-wav-stretch.md
source_hash: "ec0d1683"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Dönme dolabın dalgası orta çizgisinin 10 m yukarısında ve aşağısında salınır ve her 8 dakikada bir tekrarlanır. $y = \sin x$ dalgası 1 birim salınır ve her $2\pi$'de bir tekrarlanır. Bu kısımda bu iki sayıyı S17'deki uzatmalarla değiştiriyoruz.

## Genlik

::: definition def:wav-amplitude (Genlik)
$f$, en büyük değeri $M$ ve en küçük değeri $m$ olan periyodik bir fonksiyon olsun. $f$ fonksiyonu için $\frac{M - m}{2}$ sayısına **genlik** denir.
:::

Genlik, dalganın en alçak noktasından en yüksek noktasına kadar olan yüksekliğin yarısıdır. Sinüs ve kosinüs için $M = 1$ ve $m = -1$ olduğundan genlik 1'dir. Dönme dolap için $M = 22$ ve $m = 2$ olduğundan genlik 10'dur, yani dolabın yarıçapıdır.

$A > 0$ olsun. $y = A\sin x$ grafiği, $y = \sin x$ grafiğinin $y$ ekseni doğrultusunda $A$ çarpanıyla uzatılmış hâlidir (@thm:tr-vertical-stretch). Her yükseklik $A$ ile çarpılır, bu yüzden dalga $-A$ ile $A$ arasında gider ve genliği $A$ olur. Sıfırlar yerinde kalır. @fig:wav-stretch içindeki (a) resmi $y = 2\sin x$ grafiğini gösteriyor. $A < 0$ için $y = A\sin x$ grafiği, $y = |A|\sin x$ grafiğinin $x$ eksenine göre yansımasıdır (@thm:tr-mirror-x). O da $-|A|$ ile $|A|$ arasında gider, bu yüzden genlik $|A|$'dır.

## Periyot

$B > 0$ olsun. $y = \sin Bx$ grafiği, @thm:tr-horizontal-stretch gereğince, $y = \sin x$ grafiğindeki her $(p, q)$ noktasının $\left(\frac{p}{B}, q\right)$ noktasına taşınmasıyla elde edilir. $B > 1$ için grafik $y$ eksenine doğru sıkışır, $B < 1$ için ondan uzağa doğru çekilir. Sinüsün tam bir dalgası 0'dan $2\pi$'ye kadar sürer. Bu yüzden $y = \sin Bx$ fonksiyonunun tam bir dalgası 0'dan $\frac{2\pi}{B}$'ye kadar sürer. @fig:wav-stretch içindeki (b) resmi $y = \sin 2x$ grafiğini gösteriyor. Sinüsün bir dalgası olan yerde burada iki dalga vardır.

::: figure fig:wav-stretch {fig=s19-wav-stretch width=0.95}
(a) $y = 2\sin x$ grafiği: genlik 2'dir ve periyot hâlâ $2\pi$'dir. (b) $y = \sin 2x$ grafiği: genlik hâlâ 1'dir ve periyot $\pi$'dir. Kesikli çizgi $y = \sin x$ grafiğidir.
:::

::: theorem thm:wav-stretch ($A\sin Bx$ fonksiyonunun genliği ve periyodu)
$A \ne 0$ ve $B > 0$ olsun. $f(x) = A\sin Bx$ ve $g(x) = A\cos Bx$ fonksiyonları periyodiktir; periyotları $\frac{2\pi}{B}$, genlikleri $|A|$'dır.
:::

::: proof
İspatı $f$ için veriyoruz. $g$ için ispat, sinüs yerine kosinüsle aynıdır. Önce $\frac{2\pi}{B}$ bir periyottur:
$$ f\left(x + \frac{2\pi}{B}\right) = A\sin(Bx + 2\pi) = A\sin Bx = f(x) . $$
Şimdi $p > 0$, $f$ fonksiyonunun herhangi bir periyodu olsun. O zaman her $x$ için $A\sin(Bx + Bp) = A\sin Bx$ olur. $A$'ya bölün ve $u = Bx$ yazın. $x$ bütün gerçek sayıları dolaşırken $u$ da dolaşır. Böylece her $u$ için $\sin(u + Bp) = \sin u$ olur ve $Bp$ sinüsün bir periyodudur. @thm:wav-period gereğince $Bp \ge 2\pi$ olur, yani $p \ge \frac{2\pi}{B}$. Demek ki $\frac{2\pi}{B}$ en küçük periyottur.

Genlik için $Bx$ bütün gerçek sayıları dolaşır. Bu yüzden @prop:wav-range gereğince $\sin Bx$, $-1$ ile 1 arasındaki her değeri alır ve başka değer almaz. O zaman $A\sin Bx$, $-|A|$ ile $|A|$ arasındaki her değeri alır. Yani $M = |A|$, $m = -|A|$ olur ve genlik $\frac{M - m}{2} = |A|$ bulunur.
:::

$B$ sayısı, uzunluğu $2\pi$ olan bir aralıktaki tam dalga sayısıdır. $x$'in bir biriminde bulunan dalga sayısı $\frac{B}{2\pi}$'dir ve bu, periyodun çarpmaya göre tersidir. Fizikte bu sayıya frekans denir. Büyük $B$ kısa dalgalar ve yüksek bir frekans verir.

$B < 0$ ise sinüs tek fonksiyon olduğundan $\sin Bx = -\sin(|B| x)$ yazın. Böylece $y = A\sin Bx$ fonksiyonu $y = -A\sin|B|x$ olur ve periyodu $\frac{2\pi}{|B|}$'dir. Kosinüs çift fonksiyon olduğundan kosinüs için $\cos Bx = \cos|B|x$ olur.

::: example ex:wav-stretch ($A$ ve $B$'yi okumak)
(a) $y = 3\sin\frac{x}{2}$ fonksiyonunun genliği 3, periyodu $\frac{2\pi}{1/2} = 4\pi$'dir. $x = \pi$ noktasında 0'dan 3'e yükselir, $x = 2\pi$ noktasında 0'a düşer, $x = 3\pi$ noktasında $-3$'e ulaşır ve $x = 4\pi$ noktasında 0'a geri döner.

(b) $y = -2\cos 3x$ fonksiyonunun genliği 2, periyodu $\frac{2\pi}{3}$'dir. $x = 0$ noktasında $-2$'dir, yani en küçük değerindedir. En büyük değeri olan 2'ye, yarım periyot sonra, $x = \frac{\pi}{3}$ noktasında ulaşır.

(c) Dönme dolabın yüksekliği $h(t) = 12 + 10\sin\frac{\pi t}{4}$ için $A = 10$ ve $B = \frac{\pi}{4}$'dir. Periyodu $\frac{2\pi}{\pi/4} = 8$ dakikadır, olması gerektiği gibi.
:::

::: example ex:wav-tone (Bir ses)
La notasını veren bir diyapazon, kulağın yakınındaki hava basıncını saniyede 440 kez salındırır. Basınç değişiminin bir modeli, $t$ saniye cinsinden, $y = a\sin(880\pi t)$ ifadesidir. Periyot $\frac{2\pi}{880\pi} = \frac{1}{440}$ saniyedir. Daha gür bir sesin genliği $a$ daha büyüktür, daha tiz bir sesin periyodu daha kısadır.
:::

## Bir periyodu çizmek

$A > 0$ ve $B > 0$ olmak üzere $y = A\sin Bx$ grafiğini çizmek için $T = \frac{2\pi}{B}$ periyodunu bulun. $[0, T]$ aralığını dört eş parçaya bölün. $0$, $\frac{T}{4}$, $\frac{T}{2}$, $\frac{3T}{4}$ ve $T$ noktalarında fonksiyon sırasıyla $0$, $A$, $0$, $-A$, $0$ değerlerini alır. Bu noktaları sinüsün biçimiyle birleştirin ve parçayı tekrarlayın. $y = A\cos Bx$ için beş değer $A$, $0$, $-A$, $0$, $A$'dır.

::: example ex:wav-five (Beş nokta)
$y = 4\cos\frac{\pi x}{3}$ için periyot $T = \frac{2\pi}{\pi/3} = 6$'dır. Beş nokta $(0, 4)$, $(1.5, 0)$, $(3, -4)$, $(4.5, 0)$ ve $(6, 4)$'tür.
:::

::: check chk:wav-stretch
1. $y = 5\sin 4x$, $y = -\frac12\cos\frac{x}{3}$ ve $y = 2\sin \pi x$ fonksiyonlarının genliğini ve periyodunu bulun.
2. $y = \sin Bx$ fonksiyonunun periyodu 10 olacak şekilde $B > 0$ bulun.
3. Bir fonksiyonun en büyük değeri 7, en küçük değeri $-3$'tür. Genliği kaçtır?
:::
