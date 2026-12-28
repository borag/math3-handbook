---
title: "Hiperbol"
source: content/S24-precalculus/04-conic-sections/03-con-hyperbola.md
source_hash: "88118adb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki mikrofon birbirinden 2 kilometre uzakta duruyor. Bir yerde bir havai fişek patlıyor ve patlama sesi ilk mikrofona ikincisinden 3 saniye önce ulaşıyor. Ses saniyede yaklaşık 340 metre yol alır, bu yüzden havai fişek ilk mikrofona ikincisinden 1020 metre daha yakındır. Bu, noktayı belirlemez ama bir eğriyi belirler: iki mikrofona uzaklıkları arasındaki fark 1020 metre olan noktalar. Elips, iki uzaklığın toplamından doğmuştu. Bu eğri ise bir farktan doğar.

## Tanım

::: definition def:con-hyperbola (Hiperbol)
$F_1$ ve $F_2$, düzlemde birbirinden $2c$ uzaklıkta iki nokta olsun ve $0 < a < c$ olsun. Odakları $F_1$ ve $F_2$, sabiti $2a$ olan **hiperbol**, şu koşulu sağlayan $P$ noktalarının kümesidir:
$$ |PF_1 - PF_2| = 2a. $$
:::

Burada koşul $a < c$'dir, yani elipsin tersidir. Üçgen eşitsizliği $|PF_1 - PF_2| \le F_1F_2 = 2c$ verir, bu yüzden farkı $2c$'den büyük olan nokta yoktur. $PF_1 - PF_2 = 2a$ olan noktalar, $F_2$'ye daha yakın olan bir kolu oluşturur. $PF_2 - PF_1 = 2a$ olan noktalar, $F_1$'e daha yakın olan öbür kolu oluşturur.

::: theorem thm:con-hyperbola-equation (Hiperbolün denklemi)
$0 < a < c$ ve $b = \sqrt{c^2 - a^2}$ olsun. Odakları $(\pm c, 0)$, sabiti $2a$ olan hiperbol şu eğridir:
$$ \frac{x^2}{a^2} - \frac{y^2}{b^2} = 1. $$
Bu eğrinin bir $(x, y)$ noktası için odaklara uzaklıklar $PF_1 = \left|\frac{c}{a}x + a\right|$ ve $PF_2 = \left|\frac{c}{a}x - a\right|$'dir.
:::

::: proof
Elipste olduğu gibi, $r_1 = PF_1$ ve $r_2 = PF_2$ için $r_1^2 - r_2^2 = 4cx$ olur. $P$, $r_1 - r_2 = 2a$ olan kolda olsun. O zaman $r_1 + r_2 = \frac{4cx}{2a} = \frac{2c}{a}x$ olur, yani $r_1 = \frac{c}{a}x + a$ ve $r_2 = \frac{c}{a}x - a$ bulunur. Birincinin karesini alınca şu eşitlik elde edilir:
$$ (x + c)^2 + y^2 = \frac{c^2}{a^2}x^2 + 2cx + a^2, $$
ve $2cx$ terimleri sadeleşince $x^2\left(\frac{c^2}{a^2} - 1\right) - y^2 = c^2 - a^2$ olur. Bu, $\frac{b^2}{a^2}x^2 - y^2 = b^2$ demektir ve $b^2$'ye bölmek denklemi verir. $r_2 - r_1 = 2a$ olan öbür kol, aynı adımlarla aynı denklemi verir.

Tersine, $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$ olsun. O zaman $y^2 = \frac{b^2}{a^2}x^2 - b^2$ olur ve $b^2 = c^2 - a^2$ ile şu eşitlik bulunur:
$$ r_1^2 = x^2 + 2cx + c^2 + \frac{c^2 - a^2}{a^2}x^2 - c^2 + a^2 = \frac{c^2}{a^2}x^2 + 2cx + a^2 = \left(\frac{c}{a}x + a\right)^2. $$
Yani $r_1 = \left|\frac{c}{a}x + a\right|$ ve aynı biçimde $r_2 = \left|\frac{c}{a}x - a\right|$ olur. Denklem $x^2 \ge a^2$ olmasını zorunlu kılar. $x \ge a$ ise $\frac{c}{a}x \ge c > a$ olur, iki ifade de pozitiftir ve $r_1 - r_2 = 2a$ çıkar. $x \le -a$ ise ikisi de negatiftir, $r_1 = -\frac{c}{a}x - a$ ve $r_2 = -\frac{c}{a}x + a$ olur ve $r_2 - r_1 = 2a$ çıkar.
:::

Hiperbolün simetrileri elipsinkilerle aynıdır: iki eksene göre ve $(0, 0)$ merkezine göre. $x$ eksenini $(\pm a, 0)$ tepe noktalarında keser ama $y$ eksenini hiçbir zaman kesmez, çünkü $x = 0$ için $y^2 = -b^2$ gerekirdi. Tepe noktaları arasındaki doğru parçasına asal eksen denir ve uzunluğu $2a$'dır. Hiperbolde üç sayı $c^2 = a^2 + b^2$ ile bağlıdır, yani artık en büyüğü $c$'dir.

## Asimptotlar

@fig:con-hyperbola, merkezden uzakta kolların iki doğruya çok yakın gittiğini düşündürüyor. Bu doğrular, köşeleri $(\pm a, \pm b)$ olan kutunun köşegenleridir ve $y = \pm\frac{b}{a}x$ doğrularıdır.

::: figure fig:con-hyperbola {fig=s24-con-hyperbola width=0.85}
$a = 2$, $b = \frac{3}{2}$ ve odakları $(\pm\frac{5}{2}, 0)$ olan $\frac{x^2}{4} - \frac{y^2}{9/4} = 1$ hiperbolü. $y = \pm\frac{3}{4}x$ asimptotları, köşeleri $(\pm a, \pm b)$ olan kesikli çizgili kutunun köşegenleridir. $P$ noktası için $PF_1 - PF_2 = 4$'tür.
:::

::: proposition prop:con-asymptotes (Hiperbolün asimptotları)
$\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$ hiperbolünün asimptotları $y = \frac{b}{a}x$ ve $y = -\frac{b}{a}x$ doğrularıdır. Daha açık söylersek, sağ üst parçanın $x \ge a$ olan $\left(x, \frac{b}{a}\sqrt{x^2 - a^2}\right)$ noktası için şu eşitsizlik geçerlidir:
$$ 0 < \frac{b}{a}x - \frac{b}{a}\sqrt{x^2 - a^2} \le \frac{ab}{x}. $$
:::

::: proof
Pozitif olan $x + \sqrt{x^2 - a^2}$ ile çarpıp bölün:
$$ x - \sqrt{x^2 - a^2} = \frac{x^2 - (x^2 - a^2)}{x + \sqrt{x^2 - a^2}} = \frac{a^2}{x + \sqrt{x^2 - a^2}}. $$
Kesir pozitiftir ve paydası en az $x$ olduğu için en çok $\frac{a^2}{x}$ olur. $\frac{b}{a}$ ile çarpın. Eğrinin öbür üç parçası simetriyle çıkar.
:::

$x$ büyüdükçe $\frac{ab}{x}$, 0'a doğru küçülür ve eğri, doğruya değmeden istediğimiz kadar yaklaşır. Bu, S17'deki [[slant-asymptote|eğik asimptot]] kavramıdır; ancak burada eğri, tek bir fonksiyonun grafiği değildir. Bir hiperbolün iyi bir çizimi kutu ve köşegenleriyle başlar. Sonra kollar tepe noktalarından geçer ve köşegenlere yaklaşır.

::: example ex:con-hyperbola-read (Bir hiperbolü okumak)
$9x^2 - 16y^2 = 144$ eğrisini kabaca çizin. 144'e bölün: $\frac{x^2}{16} - \frac{y^2}{9} = 1$. Demek ki $a = 4$, $b = 3$ ve $c^2 = 16 + 9 = 25$'tir. Tepe noktaları $(\pm 4, 0)$, odaklar $(\pm 5, 0)$ ve asimptotlar $y = \pm\frac{3}{4}x$'tir. Kutunun köşeleri $(\pm 4, \pm 3)$'tür. $x = 8$ için eğride $y = \frac{3}{4}\sqrt{48} \approx 5.20$, asimptotta ise $y = 6$'dır: aradaki fark $0.80$'dir ve $\frac{ab}{x} = 1.5$ sınırının altındadır.
:::

::: pitfall pit:con-hyperbola-axis (Hangi yöne açılır?)
Hiperbol, pozitif işaretli kare terimin ekseni boyunca açılır. Yani 16 daha büyük sayı olsa bile $\frac{y^2}{9} - \frac{x^2}{16} = 1$ yukarı ve aşağı açılır; tepe noktaları $(0, \pm 3)$, odakları $(0, \pm 5)$'tir. Elipste yönü büyük olan payda belirler. Hiperbolde yönü işaret belirler.
:::

::: example ex:con-microphones (Bir sesin yerini bulmak)
Baştaki mikrofonlara dönelim. Onları kilometre cinsinden $(-1, 0)$ ve $(1, 0)$ noktalarına koyun, yani $c = 1$ olsun. Havai fişek ilk mikrofona $1.02$ km daha yakındır, bu yüzden $2a = 1.02$ olan ve $(-1, 0)$ yakınındaki kolun üzerindedir, yani $a = 0.51$. O zaman $b^2 = 1 - 0.2601 = 0.7399$ olur ve havai fişek şu eğrinin üzerindedir:
$$ \frac{x^2}{0.2601} - \frac{y^2}{0.7399} = 1, \qquad x < 0. $$
Üçüncü bir mikrofon ikinci bir hiperbol verir ve havai fişek iki eğrinin kesiştiği yerdedir. Gemiler yirminci yüzyılda konumlarını radyo sinyallerinden bulmak için bu fikri kullandı.
:::

## $y = \frac{1}{x}$ eğrisi

S17, $y = \frac{1}{x}$ grafiğine hiperbol demişti. Bu eğrinin asimptotları koordinat eksenleridir ve $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$ biçiminde değildir. Yine de @fig:con-xy içindeki resimde görüldüğü gibi, $45^\circ$ döndürülmüş bir hiperboldür.

::: figure fig:con-xy {fig=s24-con-xy width=0.5}
$xy = 1$ eğrisi bir hiperboldür: tepe noktaları $y = x$ doğrusu üzerindeki $(1, 1)$ ve $(-1, -1)$, odakları $\left(\pm\sqrt{2}, \pm\sqrt{2}\right)$, asimptotları koordinat eksenleridir.
:::

::: example ex:con-xy ($xy = 1$ hiperbolü)
Bir noktanın konumunu $y = x$ doğrusu boyunca ve ona dik doğrultuda, $u = \frac{x + y}{\sqrt{2}}$ ve $v = \frac{y - x}{\sqrt{2}}$ yeni koordinatlarıyla ölçün. Bunlar, eksenleri $45^\circ$ döndürülmüş koordinatlardır; yani orijin etrafında bir [[rotation-about-a-point|dönme]] söz konusudur ve uzaklıklar korunur. O zaman şu eşitlik geçerlidir:
$$ u^2 - v^2 = \frac{(x + y)^2 - (y - x)^2}{2} = \frac{4xy}{2} = 2xy. $$
Böylece $xy = 1$, $u^2 - v^2 = 2$ olur, yani $\frac{u^2}{2} - \frac{v^2}{2} = 1$. Bu, $a = b = \sqrt{2}$ ve $c = 2$ olan bir hiperboldür. Tepe noktaları $u = \pm\sqrt{2}$, $v = 0$ noktalarındadır; bunlar $(1, 1)$ ve $(-1, -1)$ noktalarıdır. Odakları $y = x$ doğrusu üzerinde $u = \pm 2$ noktalarındadır; bunlar $\left(\sqrt{2}, \sqrt{2}\right)$ ve $\left(-\sqrt{2}, -\sqrt{2}\right)$ noktalarıdır.
:::

$a = b$ olan bir hiperbolün asimptotları birbirine diktir ve buna ikizkenar hiperbol denir. $k > 0$ olan her $y = \frac{k}{x}$ grafiği bir ikizkenar hiperboldür.

::: check chk:con-hyperbola
1. $\frac{x^2}{9} - \frac{y^2}{16} = 1$ hiperbolünün tepe noktalarını, odaklarını ve asimptotlarını bulun.
2. Odakları $(\pm 13, 0)$, tepe noktaları $(\pm 5, 0)$ olan hiperbolün denklemini bulun.
3. $y^2 - 4x^2 = 4$ hangi yöne açılır? Odaklarını bulun.
4. $xy = 8$ hiperbolünün tepe noktalarını ve odaklarını bulun.
:::
