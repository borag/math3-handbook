---
title: "Lissajous eğrileri"
source: content/S24-precalculus/06-parametric-curves/04-pmc-lissajous.md
source_hash: "c8a8ebce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her yönde sallanabilen bir sarkaç asın, onu yana çekin ve hafifçe iterek bırakın. Sarkaç aynı anda iki yönde ileri geri salınır ve yolu bir elips olur. Şimdi iki yönün farklı hızlarla salınmasını sağlayın, örneğin bir sarkacı ikinci bir sarkaca asın. Yol, bir dikdörtgenin içinde ileri geri dolanan bir eğriye dönüşür. Her koordinat bir dalgadır ve eğri, birbirine dik iki dalganın toplamıdır.

::: definition def:pmc-lissajous (Lissajous eğrisi)
$a > 0$, $b > 0$ ve $\varphi$ gerçek sayılar olsun. $a$ ve $b$ frekanslı, $\varphi$ fazlı **Lissajous eğrisi** şu eğridir:
$$ x = \sin(at + \varphi), \qquad y = \sin(bt). $$
:::

İki koordinat da $-1$ ile 1 arasında kalır, bu yüzden eğri $-1 \le x \le 1$, $-1 \le y \le 1$ karesinin içinde kalır. $a$ sayısı $x$'in ne sıklıkla ileri geri salındığını, $b$ sayısı da $y$'nin ne sıklıkla salındığını söyler. Başka boyutlar ve başka kaymalar, @sec:nfo-transformations kısmındaki uzatmalarla, bir dikdörtgen içinde aynı şekle sahip eğriler verir.

## Eşit frekanslar

$a = b = 1$ olduğunda $x = \sin(t + \varphi)$, $y = \sin t$ eğrisi, $\varphi$'ye bağlı olarak bir doğru parçası, bir elips ya da bir çemberdir. $\varphi = 0$ için $x = y$ olur: nokta, karenin köşegeni üzerinde ileri geri hareket eder. $\varphi = \frac{\pi}{2}$ için $x = \cos t$, $y = \sin t$ olur, yani birim çember. Arada kalan değerlerde bir elips elde ederiz.

::: proposition prop:pmc-equal (Eşit frekanslar bir elips verir)
$x = \sin(t + \varphi)$, $y = \sin t$ eğrisi şu eğrinin üzerindedir:
$$ x^2 - 2xy\cos\varphi + y^2 = \sin^2\varphi. $$
:::

::: proof
Toplam formülüne göre $x = \sin t\cos\varphi + \cos t\sin\varphi = y\cos\varphi + \cos t\sin\varphi$ olur. Böylece $x - y\cos\varphi = \cos t\sin\varphi$ ve $y\sin\varphi = \sin t\sin\varphi$ elde ederiz. İkisinin de karesini alıp toplayın:
$$ (x - y\cos\varphi)^2 + y^2\sin^2\varphi = \sin^2\varphi. $$
İlk kareyi açın ve sonuca ulaşmak için $\cos^2\varphi + \sin^2\varphi = 1$ eşitliğini kullanın.
:::

$\varphi = \frac{\pi}{4}$ için bu eğri $x^2 - \sqrt{2}\,xy + y^2 = \frac{1}{2}$ olur. Denklemde bir $xy$ terimi vardır ve $B^2 - 4AC = 2 - 4 < 0$ olduğundan, @sec:con-general sonundaki kurala göre bu, $45^\circ$ eğik bir elipstir. @fig:pmc-lissajous içindeki ilk eğri budur.

::: figure fig:pmc-lissajous {fig=s24-pmc-lissajous width=0.95}
$-1 \le x, y \le 1$ karesi içinde dört Lissajous eğrisi: $x = \sin(at + \varphi)$, $y = \sin(bt)$. (a) $a = b = 1$, $\varphi = \frac{\pi}{4}$: bir elips. (b) $a = 1$, $b = 2$, $\varphi = 0$: bir sekiz şekli. (c) $a = 3$, $b = 2$, $\varphi = 0$. (d) $a = 3$, $b = 4$, $\varphi = \frac{\pi}{4}$. Her eğri sol ve sağ kenara $a$ kez, üst ve alt kenara $b$ kez değer.
:::

## 1 : 2 oranı

$b = 2a$ olduğunda düşey dalga, yatay dalganın iki katı hızla salınır. Faz, şekli çok değiştirir. İki kat açı formülünü kolayca kullanmak için eğriyi $x = \cos t$, $y = \cos(2t + \varphi)$ diye yazın. Bu, saati başka bir zamanda başlatılmış aynı türden bir eğridir. @fig:pmc-phases üç fazı gösteriyor.

$\varphi = 0$ için eğri $x = \cos t$, $y = \cos 2t$ olur. Bu, @ex:pmc-double örneğindeki $y = 2x^2 - 1$ parabolünün ileri geri çizilen yayıdır. $\varphi = \frac{\pi}{2}$ için $y = \cos\left(2t + \frac{\pi}{2}\right) = -\sin 2t = -2\sin t\cos t$ olur. Karesini alırsak şunu buluruz:
$$ y^2 = 4x^2(1 - x^2), $$
bu, orijinde kendini kesen bir sekiz şeklidir. Aradaki fazlar için eğri, kendini bir kez kesen kapalı bir ilmektir.

::: figure fig:pmc-phases {fig=s24-pmc-phases width=0.95}
Üç faz için $x = \cos t$, $y = \cos(2t + \varphi)$ eğrisi. (a) $\varphi = 0$: $y = 2x^2 - 1$ parabolünün ileri geri çizilen bir yayı. (b) $\varphi = \frac{\pi}{4}$. (c) $\varphi = \frac{\pi}{2}$: $y^2 = 4x^2(1 - x^2)$ sekiz şekli.
:::

## Eğri ne zaman kapanır?

Nokta başladığı yere aynı biçimde hareket ederek dönerse ve o andan sonra her şey yinelenirse, $x = \sin(at + \varphi)$, $y = \sin(bt)$ eğrisi kapanır. Her koordinat periyodiktir: @thm:wav-sinusoid gereğince $x$'in periyodu $\frac{2\pi}{a}$, $y$'nin periyodu $\frac{2\pi}{b}$'dir. $T > 0$ her iki koordinatın da periyodu olduğunda eğri $T$ zamanında yinelenir.

::: proposition prop:pmc-closed (Rasyonel oran eğriyi kapatır)
$\frac{a}{b} = \frac{p}{q}$ olsun; burada $p$ ve $q$, 1'den başka ortak böleni olmayan pozitif tam sayılardır. O zaman Lissajous eğrisi şu periyotla yinelenir:
$$ T = \frac{2\pi p}{a} = \frac{2\pi q}{b}. $$
Bir periyotta $x$, 1 değerini tam $p$ kez ve $-1$ değerini tam $p$ kez alır; $y$ ise 1 ve $-1$ değerlerinin her birini tam $q$ kez alır.
:::

::: proof
$\frac{a}{b} = \frac{p}{q}$ eşitliğinden $qa = pb$ elde ederiz, dolayısıyla $\frac{2\pi p}{a} = \frac{2\pi q}{b}$ olur. $T$ zamanı, $x$'in $p$ periyodu ve $y$'nin $q$ periyodudur, bu yüzden iki koordinat da $t$ anında ve $t + T$ anında aynı değerleri alır.

$t_0 \le t < t_0 + T$ zaman aralığında $at + \varphi$ açısı, uzunluğu $aT = 2\pi p$ olan bir aralığı kateder. Bu aralık $\frac{\pi}{2} + 2\pi k$ biçiminde tam $p$ sayı ve $-\frac{\pi}{2} + 2\pi k$ biçiminde tam $p$ sayı içerir. Bu noktalarda sinüs 1 ve $-1$ olur. Aynı biçimde $bt$, uzunluğu $bT = 2\pi q$ olan bir aralığı kateder.
:::

Lissajous eğrileri bu önerme sayesinde kullanılır. Bir osiloskop, bir noktayı bir elektrik sinyaliyle yana, bir başkasıyla yukarı aşağı hareket ettirerek bir eğri çizer. İki sinyal dalga ise ekranda bir Lissajous eğrisi görünür. Eğrinin dikdörtgeninin bir düşey kenarına ve bir yatay kenarına kaç kez değdiğini sayın: sayıların oranı, frekansların $a : b$ oranıdır.

::: example ex:pmc-oscilloscope (İki frekansı karşılaştırmak)
Bir osiloskobun yatay sinyalinin frekansı 300 hertzdir. Ekrandaki eğri sağ kenara 3 kez, üst kenara 4 kez değiyor. Böylece $\frac{a}{b} = \frac{3}{4}$ olur ve düşey sinyalin frekansı $300 \cdot \frac{4}{3} = 400$ hertzdir. Bu, @fig:pmc-lissajous içindeki (d) eğrisidir.
:::

::: pitfall pit:pmc-retraced (İleri geri çizilen bir eğri daha az değer)
Bazı fazlarda eğri, @fig:pmc-phases içindeki (a) gibi, bir yay boyunca ileri geri gider. Yayın uçları karenin köşelerinde bulunur ve orada bir kenara değmek, aynı zamanda üst ya da alt kenara da değmektir. Resimde değme sayılarını saymak yanlış bir oran verebilir. Fazı biraz değiştirin: eğri, değmeleri sayılabilen bir ilmeğe açılır.
:::

$\frac{a}{b}$ irrasyonel ise hiçbir $T > 0$ zamanı iki koordinatın da periyodu olmaz ve eğri hiç kapanmaz. Sonsuza kadar dolanır ve karenin gitgide daha büyük bir bölümünü doldurur. @exr:pmc-never-closes bunun bir kısmını ispatlar.

::: check chk:pmc-lissajous
1. $x = \sin\left(t + \frac{\pi}{2}\right)$, $y = \sin t$ hangi eğridir?
2. $x = \sin 4t$, $y = \sin 6t$ eğrisinin periyodunu bulun.
3. $x = \sin 2t$, $y = \sin 5t$ eğrisi bir periyotta karesinin sağ kenarına ve üst kenarına kaç kez değer?
4. Bir osiloskop, sağ kenara 4 kez ve üst kenara 3 kez değen bir eğri gösteriyor. Yatay sinyalin frekansı 200 hertz. Düşey sinyalin frekansı kaçtır?
:::
