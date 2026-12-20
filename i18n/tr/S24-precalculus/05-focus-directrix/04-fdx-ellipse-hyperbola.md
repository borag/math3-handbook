---
title: "Elipsin ve hiperbolün doğrultmanları"
source: content/S24-precalculus/05-focus-directrix/04-fdx-ellipse-hyperbola.md
source_hash: "ab97424a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:fdx-eccentricity bir odaktan ve bir doğrultmandan başlayıp bir elips ya da bir hiperbol buldu. Bu kısım ters yönde ilerler. Bölüm 4'teki elipslerden ve hiperbollerden, standart konumlarıyla başlar ve onların dış merkezliklerini ve doğrultmanlarını bulur. Simetri gereği her birinin iki odağı vardır, bu yüzden her birinin iki doğrultmanı vardır.

## Elips

$a > b > 0$ olmak üzere $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$ elipsini, odakları $F_1 = (-c, 0)$ ve $F_2 = (c, 0)$ noktalarını ve $c^2 = a^2 - b^2$ eşitliğini alın. $e = \frac{c}{a}$ olsun. $0 < c < a$ olduğundan $e$ sayısı 0 ile 1 arasındadır.

::: theorem thm:fdx-ellipse-directrix (Bir elipsin doğrultmanları)
$\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$ elipsi, $PF_2 = e \cdot d(P, \ell_2)$ koşulunu sağlayan $P$ noktalarının kümesidir. Burada $\ell_2$, $x = \frac{a}{e}$ doğrusudur. Aynı biçimde elips, $PF_1 = e \cdot d(P, \ell_1)$ koşulunu sağlayan noktaların kümesidir. Burada $\ell_1$, $x = -\frac{a}{e}$ doğrusudur. Böylece elipsin dış merkezliği $e = \frac{c}{a}$ ve doğrultmanları $x = \pm\frac{a}{e} = \pm\frac{a^2}{c}$ doğrularıdır.
:::

::: proof
$PF_2 = e\left|x - \frac{a}{e}\right| = |ex - a|$ koşulu, karesine denktir: $(x - c)^2 + y^2 = (ex - a)^2$. $ea = c$ ve $e^2 = \frac{c^2}{a^2}$ eşitliklerini kullanarak iki tarafı açın:
$$ x^2 - 2cx + c^2 + y^2 = \frac{c^2}{a^2}x^2 - 2cx + a^2. $$
$-2cx$ terimleri sadeleşir. Terimleri toplayın: $x^2\left(1 - \frac{c^2}{a^2}\right) + y^2 = a^2 - c^2$, yani $\frac{b^2}{a^2}x^2 + y^2 = b^2$. $b^2$'ye bölerek $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$ elde edin. Her adım geri çevrilebilir. Sol odak ve sol doğrultman, elipsi kendine götüren $x \mapsto -x$ yansımasından çıkar.
:::

İspat, @thm:con-ellipse-equation ile uyuşur. O teorem elipsin her noktası için $PF_2 = a - \frac{c}{a}x = a - ex$ eşitliğini vermişti. Bu eşitlik $PF_2 = e\left(\frac{a}{e} - x\right)$ biçiminde yazılınca, odak uzaklığının $x = \frac{a}{e}$ doğrusuna olan uzaklığın $e$ katı olduğunu söyler. $e < 1$ olduğundan $x = \frac{a}{e}$ doğrultmanı $(a, 0)$ tepe noktasının ötesindedir: elipsin doğrultmanları elipsin dışında kalır.

::: example ex:fdx-ellipse-numbers ($\frac{x^2}{25} + \frac{y^2}{9} = 1$ elipsi)
Burada $a = 5$, $b = 3$ ve $c = 4$ olur, dolayısıyla $e = \frac{4}{5}$ ve doğrultmanlar $x = \pm\frac{25}{4}$ doğrularıdır. @fig:fdx-ellipse-dir ile gösterilen, elipsin $P = \left(3, \frac{12}{5}\right)$ noktasını alın. Bu noktanın $F_2 = (4, 0)$ noktasına uzaklığı $\sqrt{1 + 5.76} = 2.6$'dır. Sağ doğrultmana uzaklığı $PQ = 6.25 - 3 = 3.25$'tir ve gerçekten $0.8 \times 3.25 = 2.6$ olur.
:::

::: figure fig:fdx-ellipse-dir {fig=s24-fdx-ellipse-dir width=0.75}
$e = 0.8$ olan $\frac{x^2}{25} + \frac{y^2}{9} = 1$ elipsi ve doğrultmanları $x = \pm 6.25$. $P$ noktası için $PF_2 = 2.6$ uzaklığı, sağ doğrultmana olan $PQ = 3.25$ uzaklığının $0.8$ katıdır.
:::

## Hiperbol

Odakları $(\pm c, 0)$ olan ve $c^2 = a^2 + b^2$ eşitliğini sağlayan $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$ hiperbolünü alın. $e = \frac{c}{a}$ olsun. Şimdi $c > a$ olduğundan $e > 1$ olur.

::: proposition prop:fdx-hyperbola-directrix (Bir hiperbolün doğrultmanları)
$\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$ hiperbolü, $PF_2 = e \cdot d(P, \ell_2)$ koşulunu sağlayan $P$ noktalarının kümesidir. Burada $\ell_2$, $x = \frac{a}{e}$ doğrusudur. Aynı zamanda $PF_1 = e \cdot d(P, \ell_1)$ koşulunu sağlayan noktaların kümesidir. Burada $\ell_1$, $x = -\frac{a}{e}$ doğrusudur. Dış merkezliği $e = \frac{c}{a} > 1$ olur.
:::

::: proof
Cebir elipsteki gibidir. $PF_2 = |ex - a|$ eşitliğinin karesini alın ve $ea = c$ ile açın:
$$ x^2 - 2cx + c^2 + y^2 = \frac{c^2}{a^2}x^2 - 2cx + a^2. $$
Terimleri toplayın: $x^2\left(1 - \frac{c^2}{a^2}\right) + y^2 = a^2 - c^2$. Şimdi $a^2 - c^2 = -b^2$ olduğundan bu, $-\frac{b^2}{a^2}x^2 + y^2 = -b^2$ olur. $-b^2$'ye bölerek $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$ elde edin. Sol odak ve sol doğrultman simetriden çıkar.
:::

Bu, @thm:con-hyperbola-equation teoremindeki $PF_2 = \left|\frac{c}{a}x - a\right|$ formülüyle uyuşur. $e > 1$ olduğundan $x = \frac{a}{e}$ doğrultmanı merkezle $(a, 0)$ tepe noktası arasında kalır: hiperbolün doğrultmanları kollarının arasındadır.

::: example ex:fdx-hyperbola-numbers ($\frac{x^2}{16} - \frac{y^2}{9} = 1$ hiperbolü)
Burada $a = 4$, $b = 3$ ve $c = 5$ olur, dolayısıyla $e = \frac{5}{4}$ ve doğrultmanlar $x = \pm\frac{16}{5} = \pm 3.2$ doğrularıdır. $P = \left(5, \frac{9}{4}\right)$ noktası hiperbol üzerindedir, çünkü $\frac{25}{16} - \frac{81}{144} = \frac{25}{16} - \frac{9}{16} = 1$. Bu nokta $F_2 = (5, 0)$ noktasının tam üstündedir, yani $PF_2 = 2.25$. Sağ doğrultmana uzaklığı $PQ = 5 - 3.2 = 1.8$'dir ve $1.25 \times 1.8 = 2.25$ olur. @fig:fdx-hyperbola-dir bunu gösteriyor.
:::

::: figure fig:fdx-hyperbola-dir {fig=s24-fdx-hyperbola-dir width=0.75}
$e = 1.25$ olan $\frac{x^2}{16} - \frac{y^2}{9} = 1$ hiperbolü ve kolların arasında kalan doğrultmanları $x = \pm 3.2$. $P$ noktası için $PF_2 = 2.25$ uzaklığı, $PQ = 1.8$ uzaklığının $1.25$ katıdır.
:::

::: pitfall pit:fdx-ae (Odaklar $\pm ae$'de, doğrultmanlar $\pm\frac{a}{e}$'de)
İki eğrinin de odakları $x = \pm c = \pm ae$ noktalarındadır, doğrultmanları ise $x = \pm\frac{a}{e}$ doğrularındadır. Bu ikisi kolayca birbirine karışır. Hatırlamanın bir yolu: merkeze uzaklıklarının çarpımı $ae \cdot \frac{a}{e} = a^2$ olur. Bu yüzden her iki eğri için de $(a, 0)$ tepe noktası sağ odakla sağ doğrultmanın arasında kalır.
:::

## Şekli $e$'den okumak

Dış merkezlik, şekli veren $\frac{b}{a}$ oranını belirler. Elips için $b^2 = a^2 - c^2 = a^2(1 - e^2)$, hiperbol için $b^2 = c^2 - a^2 = a^2(e^2 - 1)$ olduğundan
$$ \frac{b}{a} = \sqrt{1 - e^2} \quad\text{(elips)}, \qquad \frac{b}{a} = \sqrt{e^2 - 1} \quad\text{(hiperbol)}. $$
Yani $\frac{b}{a}$ oranı $e$'yi, $e$ de $\frac{b}{a}$ oranını belirler. Bu, @prop:fdx-same-shape önermesinin karşıtını ispatlar: benzer elipslerin $\frac{b}{a}$ oranı aynıdır, dolayısıyla $e$ değeri de aynıdır. Tablo, $e$ büyüdükçe bir elipsin nasıl yassılaştığını gösteriyor.

| $e$ | 0 | 0.3 | 0.6 | 0.8 | 0.95 | 0.99 |
|---|---|---|---|---|---|---|
| $\frac{b}{a}$ | 1 | 0.954 | 0.8 | 0.6 | 0.312 | 0.141 |

$e = 0.3$ olan bir elipsi çemberden ayırmak zordur, çünkü eni boyundan $\%5$'ten daha az kısadır. Yassılaşma ancak $e$ yaklaşık 0.6'nın üstüne çıkınca gözle görülür. Bir hiperbol için $e = \sqrt{2}$ değeri $b = a$ verir ve asimptotlar $y = \pm x$ dik açıyla kesişir: bu, Bölüm 4'teki $xy = 1$ eğrisinin şeklidir.

::: example ex:fdx-from-directrix (Bir odaktan ve bir doğrultmandan elips)
Odağı $(2, 0)$, doğrultmanı $x = 8$ ve $e = \frac{1}{2}$ olan koniği bulun. Koşul $(x - 2)^2 + y^2 = \frac{1}{4}(x - 8)^2$ olur. 4 ile çarpın ve açın: $4x^2 - 16x + 16 + 4y^2 = x^2 - 16x + 64$. $x$ terimleri sadeleşir ve $3x^2 + 4y^2 = 48$, yani $\frac{x^2}{16} + \frac{y^2}{12} = 1$ bulunur. Kontrol: $a = 4$, $c = \sqrt{16 - 12} = 2$, $e = \frac{2}{4}$ ve $\frac{a}{e} = 8$.
:::

::: check chk:fdx-ellipse-hyperbola
1. $\frac{x^2}{100} + \frac{y^2}{36} = 1$ elipsinin dış merkezliğini ve doğrultmanlarını bulun.
2. $\frac{x^2}{9} - \frac{y^2}{16} = 1$ hiperbolünün dış merkezliğini ve doğrultmanlarını bulun.
3. Bir elipste $a = 10$ ve $e = 0.6$. $b$ değerini, odakları ve doğrultmanları bulun.
4. Bir elipsin doğrultmanı elipsi kesebilir mi? Bir hiperbolün doğrultmanı hiperbolü kesebilir mi?
:::
