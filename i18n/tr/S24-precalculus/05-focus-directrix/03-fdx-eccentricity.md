---
title: "Üç eğri için tek tanım"
source: content/S24-precalculus/05-focus-directrix/03-fdx-eccentricity.md
source_hash: "9822b252"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Parabol, bir odaktan ve bir doğrultmandan eşit uzaklıktaki noktaların kümesidir. İki uzaklık eşit değil de sabit bir oranda olursa ne olur? Odağa uzaklığı doğruya uzaklığının iki katı ya da yarısı olan bir nokta başka bir eğri çizer. Bu kısım, bulduğumuz eğrilerin Bölüm 4'teki elipsler ve hiperboller olduğunu gösterir. Böylece tek bir tanım üç konik kesitin hepsini kapsar.

## $e$ oranı

::: definition def:fdx-conic (Odak ve doğrultmanla konik)
$F$ bir nokta, $\ell$ $F$'den geçmeyen bir doğru ve $e > 0$ bir sayı olsun. Odağı $F$, doğrultmanı $\ell$ ve **dış merkezlik** değeri $e$ olan konik, şu koşulu sağlayan $P$ noktalarının kümesidir:
$$ PF = e \cdot d(P, \ell). $$
:::

$e = 1$ için bu, @def:fdx-parabola ile tanımlanan paraboldür. $e = \frac{1}{2}$ için her noktanın $F$'ye uzaklığı, $\ell$'ye uzaklığının yarısıdır, bu yüzden eğri $F$'nin yakınında kalır. $e = 2$ için her noktanın $F$'ye uzaklığı, $\ell$'ye uzaklığının iki katıdır ve eğri $F$'den hâlâ uzakken $\ell$'ye yaklaşabilir. @fig:fdx-family aynı odak ve doğrultmana sahip dört eğriyi gösteriyor.

::: figure fig:fdx-family {fig=s24-fdx-family width=0.6}
Odağı $F = (0, 0)$, doğrultmanı $x = -1$ ile verilen $\ell$ doğrusu olan ve dış merkezlikleri $0.5$, $0.8$, $1$ ve $1.5$ olan konikler. İlk ikisi elips, üçüncüsü parabol, sonuncusu bir hiperbolün yakın koludur.
:::

::: theorem thm:fdx-eccentricity (Konik türleri)
Dış merkezliği $e$ olan konik, $e < 1$ ise elips, $e = 1$ ise parabol, $e > 1$ ise hiperboldür. $e \neq 1$ için $F$ noktası odaklarından biridir ve $e = \frac{c}{a}$ olur. Burada $a$, tepe noktaları arasındaki uzaklığın yarısı, $c$ ise merkezden bir odağa olan uzaklıktır.
:::

::: proof
Düzlemi döndürüp öteleyerek $F = (0, 0)$ ve $\ell$ doğrusunun $p > 0$ olmak üzere $x = -p$ doğrusu olmasını sağlayalım. Bu, uzaklıkları değiştirmez. $P = (x, y)$ için $PF = \sqrt{x^2 + y^2}$ ve $d(P, \ell) = |x + p|$ olur. İki taraf da en az 0 olduğundan koşul, karesiyle denktir:
$$ x^2 + y^2 = e^2(x + p)^2, \qquad\text{ya da}\qquad (1 - e^2)x^2 - 2e^2px + y^2 = e^2p^2. $$
$e = 1$ ise bu $y^2 = 2px + p^2$ olur ve bir paraboldür. $e \neq 1$ olsun ve $x_0 = \frac{e^2p}{1 - e^2}$ alalım. $x$'e göre [[completing-the-square|tam kareye tamamlama]] şunu verir:
$$ (1 - e^2)(x - x_0)^2 + y^2 = e^2p^2 + \frac{e^4p^2}{1 - e^2} = \frac{e^2p^2}{1 - e^2}. $$
$e < 1$ ise soldaki iki katsayı ve sağ taraf pozitiftir. Sağ tarafa bölelim:
$$ \frac{(x - x_0)^2}{a^2} + \frac{y^2}{b^2} = 1, \qquad a = \frac{ep}{1 - e^2}, \quad b = \frac{ep}{\sqrt{1 - e^2}}. $$
Bu, merkezi $(x_0, 0)$ olan bir elipstir. $a^2 - b^2 = \frac{e^2p^2}{(1 - e^2)^2}\left(1 - (1 - e^2)\right) = \frac{e^4p^2}{(1 - e^2)^2}$ olduğundan odakları merkezden $c = \frac{e^2p}{1 - e^2} = x_0$ uzaklığındadır. Böylece sol odak $(x_0 - c, 0) = (0, 0) = F$ olur ve $\frac{c}{a} = e$ bulunur.

$e > 1$ ise $1 - e^2 < 0$ olur ve $x_0 = -\frac{e^2p}{e^2 - 1}$ negatiftir. $-1$ ile çarpıp bölelim:
$$ \frac{(x - x_0)^2}{a^2} - \frac{y^2}{b^2} = 1, \qquad a = \frac{ep}{e^2 - 1}, \quad b = \frac{ep}{\sqrt{e^2 - 1}}. $$
Bu, merkezi $(x_0, 0)$ olan bir hiperboldür. Burada $a^2 + b^2 = \frac{e^2p^2}{(e^2 - 1)^2}\left(1 + (e^2 - 1)\right)$ olduğundan $c = \frac{e^2p}{e^2 - 1} = -x_0$ olur. Sağ odak $(x_0 + c, 0) = F$'dir ve yine $\frac{c}{a} = e$ bulunur.
:::

Bölüm 4'teki eğriler iki odakla tanımlanmıştı. İspattaki denklemler, merkezi $(x_0, 0)$ olacak biçimde ötelenmiş @thm:con-ellipse-equation ve @thm:con-hyperbola-equation ile verilen standart biçimlerin tam kendisidir. Demek ki odak ve doğrultmanla tanımlanan konikler aynı eğrilerdir. İspat, $e$ sayısının adını da açıklar. Bir elips için $e = \frac{c}{a}$, odakların merkezden ne kadar uzak olduğunu ölçer: çemberin odakları merkezdedir, $c = 0$, ve $e$'nin 0'a yakın olması, neredeyse yuvarlak bir elips demektir.

::: example ex:fdx-half ($e = \frac{1}{2}$ ile bir elips)
$F = (0, 0)$, doğrultman $x = -3$ ve $e = \frac{1}{2}$ olsun. Koşul $x^2 + y^2 = \frac{1}{4}(x + 3)^2$ olur. 4 ile çarpalım: $4x^2 + 4y^2 = x^2 + 6x + 9$, yani $3x^2 - 6x + 4y^2 = 9$. Tam kareye tamamlayalım: $3(x - 1)^2 + 4y^2 = 12$, ya da
$$ \frac{(x - 1)^2}{4} + \frac{y^2}{3} = 1. $$
Demek ki $a = 2$, $b = \sqrt{3}$ ve $c = \sqrt{4 - 3} = 1$ olur. Merkez $(1, 0)$, odaklar $(0, 0)$ ve $(2, 0)$'dır ve @thm:fdx-eccentricity ile söylendiği gibi $\frac{c}{a} = \frac{1}{2} = e$ olur.
:::

::: pitfall pit:fdx-ratio (Fark değil, oran)
Dış merkezlik iki uzaklığı bölme ile karşılaştırır: $PF = e \cdot d(P, \ell)$ olduğundan eğrinin her noktası için $e = \frac{PF}{d(P, \ell)}$ olur. $PF - d(P, \ell)$ farkı dış merkezliği vermez. Fark, mutlak değeri odağın doğrultmana uzaklığından küçük bir sabit olduğunda eğri yine bir paraboldür, yalnızca doğrultmanı başkadır.
:::

## Şekli dış merkezlik belirler

Bölüm 4, @prop:con-parabolas-similar ile bütün parabollerin benzer olduğunu, elipslerin ise birçok şekilde bulunduğunu gösterdi. Dış merkezlik bu iki gerçeği de açıklar.

::: proposition prop:fdx-same-shape (Aynı dış merkezlik, aynı şekil)
Dış merkezlikleri aynı olan iki konik, benzer şekillerdir.
:::

::: proof
Her koniği, odağı $(0, 0)$ ve doğrultmanı kendi $p > 0$ değeriyle $x = -p$ olacak biçimde taşıyalım. O zaman konik $x^2 + y^2 = e^2(x + p)^2$ eğrisidir. $k > 0$ olmak üzere $(x, y) \mapsto (kx, ky)$ büyütmesi onu $X^2 + Y^2 = e^2(X + kp)^2$ eğrisine götürür, çünkü her terim $k^2$ çarpanını kazanır. Böylece $e$ ve $p$ ile verilen konik, $e$ ve $1$ ile verilen koniğin $p$ çarpanıyla büyütülmüş hâlidir. Aynı $e$ değerine sahip iki konik, aynı eğrinin birer büyütmesidir.
:::

Bütün parabollerde $e = 1$ olduğundan hepsi benzerdir. Bu, @prop:con-parabolas-similar ile verilen sonucun yeniden ortaya çıkmasıdır. @sec:fdx-ellipse-hyperbola bunun karşıtını gösterir: dış merkezlik şekilden, $\frac{b}{a}$ oranı olarak okunabilir.

## İleriye bakış: kutupsal biçimde tek bir denklem

İspat, koniği $r = PF$ uzaklığı ve pozitif $x$ ekseninden $FP$'ye olan $\theta$ açısı cinsinden de verir. O zaman $x = r\cos\theta$ olur ve $r = e(x + p)$ koşulu $r = e(r\cos\theta + p)$ olur. $r$ için çözelim:
$$ r = \frac{ep}{1 - e\cos\theta}. $$
Tek bir denklem, $e$'ye göre elipsi, parabolü ve hiperbolü verir. $e < 1$ için payda hiçbir zaman 0 olmaz ve $r$ sınırlı kalır. $e \geq 1$ için payda 0'a ulaşır ve eğri sonsuza kaçar. @fig:fdx-family bu biçimde çizildi ve Bölüm 7 konuya kutupsal koordinatlarla geri döner.

::: check chk:fdx-eccentricity
1. Odağı $(0, 0)$, doğrultmanı $x = -1$ ve $e = 1$ olan koniği bulun ve adını söyleyin.
2. Odağı $(0, 0)$, doğrultmanı $x = -4$ ve $e = \frac{1}{2}$ olan koniği, merkezini ve öbür odağını bulun.
3. Bir koniğin bütün noktaları için $PF = 3\,d(P, \ell)$ olsun. Bu hangi türden bir koniktir?
4. İki elipsin dış merkezliği 0.6'dır ve odaktan doğrultmana olan uzaklık biri için 2, öbürü için 5'tir. Bu elipsler arasında nasıl bir ilişki vardır?
:::
