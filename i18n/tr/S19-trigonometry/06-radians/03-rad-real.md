---
title: "Gerçek sayının sinüsü ve kosinüsü"
source: content/S19-trigonometry/06-radians/03-rad-real.md
source_hash: "e0e3e613"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her gerçek sayı, standart konumdaki tek bir açının radyan ölçüsüdür; bu açının bir yönü ve bir dönüş sayısı vardır. Böylece Bölüm 5'teki sinüs ve kosinüs, gerçek sayıların fonksiyonları olur. Bu kısımda bu fonksiyonları anlatır ve Bölüm 5'teki kuralları radyanla yazarız.

## Sayı doğrusunu sarmak

$A = (1, 0)$ noktasında birim çembere teğet olan $x = 1$ düşey doğrusunu alın ve üzerine 0'ı $A$'da olacak biçimde bir sayı doğrusu koyun. @fig:rad-wrap içindeki resimde olduğu gibi, doğruyu bir makaraya iplik sarar gibi çemberin etrafına sarın. Pozitif yarı saat yönünün tersine, negatif yarı saat yönüne doğru gider. $t$ sayısı, çember boyunca $A$'dan $|t|$ uzaklıktaki $P(t)$ noktasına düşer. @def:rad-radian uyarınca bu nokta, radyan cinsinden $t$ açısının noktasıdır.

::: figure fig:rad-wrap {fig=s19-rad-wrap width=0.45}
$x = 1$ sayı doğrusu birim çembere sarılmış. 1 sayısı birinci bölgeye, 2 ve 3 sayıları ikinci bölgeye düşer. $-1$ sayısı dördüncü bölgeye düşer.
:::

Çemberin çevre uzunluğu $2\pi \approx 6.28$'dir. Bu yüzden $t$ ve $t + 2\pi$ sayıları aynı noktaya düşer. 3 sayısı, $\pi \approx 3.14$ sayısının noktası olan $(-1, 0)$'dan biraz önce düşer.

::: definition def:rad-trig (Trigonometrik fonksiyonlar)
Her $t$ gerçek sayısı için $P(t)$, radyan cinsinden $t$ açısına karşılık gelen birim çember noktası olsun. Koordinatları $\cos t$ ve $\sin t$'dir:
$$ P(t) = (\cos t, \sin t) . $$
$\cos t \ne 0$ olduğu yerde $\tan t = \frac{\sin t}{\cos t}$ olsun. Bir gerçek sayının fonksiyonları olarak sinüs, kosinüs ve tanjant **trigonometrik fonksiyon**lardır.
:::

Sinüs ve kosinüs her gerçek sayı için tanımlıdır. Kosinüs yalnızca $(0, 1)$ ve $(0, -1)$ noktalarında 0'dır, yani $k$ bir tam sayı olmak üzere $t = \frac{\pi}{2} + k\pi$ için 0'dır. Dolayısıyla tanjantın tanım kümesi, $\frac{\pi}{2} + k\pi$ dışındaki bütün gerçek sayıların kümesidir. @prop:uci-bounds uyarınca sinüs ve kosinüs $-1$ ile 1 arasında değerler alır.

::: example ex:rad-values (Tam değerler)
(a) $\frac{5\pi}{6}$, ikinci bölgede referans açısı $\frac{\pi}{6}$ olan $150^\circ$'dir. Yani $\sin\frac{5\pi}{6} = \frac12$ ve $\cos\frac{5\pi}{6} = -\frac{\sqrt3}{2}$.

(b) $-\frac{\pi}{4}$ dördüncü bölgededir, bu yüzden $\cos\left(-\frac{\pi}{4}\right) = \frac{\sqrt2}{2}$ ve $\tan\left(-\frac{\pi}{4}\right) = -1$.

(c) $7\pi = \pi + 3 \cdot 2\pi$ olduğundan $P(7\pi) = P(\pi) = (-1, 0)$. O hâlde $\sin 7\pi = 0$, $\cos 7\pi = -1$ ve $\tan 7\pi = 0$.
:::

## Radyanla kurallar

Radyanda tam dönüş $2\pi$, yarım dönüş $\pi$, çeyrek dönüş $\frac{\pi}{2}$'dir. Bu değerlerle Bölüm 5'teki kurallar şöyle okunur.

::: proposition prop:rad-repeat (Tekrar)
Her $t$ gerçek sayısı ve her $k$ tam sayısı için şu eşitlikler geçerlidir:
$$ \sin(t + 2k\pi) = \sin t, \qquad \cos(t + 2k\pi) = \cos t , $$
ve $\tan t$'nin tanımlı olduğu her yerde $\tan(t + k\pi) = \tan t$ olur.
:::

::: proof
$t$ ve $t + 2k\pi$ açıları $k$ tam dönüş kadar farklıdır. Yani esas ölçüleri eşit açılardır ve birim çember üzerinde aynı noktaya sahiptirler. Tanjant için, @thm:uci-symmetry sonrasındaki $180^\circ + \theta$ kuralından $\tan(t + \pi) = \tan t$ olur. Bunu ileriye ya da geriye doğru $|k|$ kez kullanın.
:::

::: proposition prop:rad-symmetry (Radyanda simetriler)
Her $t$ gerçek sayısı için:

(a) $\sin(-t) = -\sin t$ ve $\cos(-t) = \cos t$;

(b) $\sin(\pi - t) = \sin t$ ve $\cos(\pi - t) = -\cos t$;

(c) $\sin(\pi + t) = -\sin t$ ve $\cos(\pi + t) = -\cos t$;

(d) $\sin\left(\frac{\pi}{2} - t\right) = \cos t$ ve $\cos\left(\frac{\pi}{2} - t\right) = \sin t$;

(e) $\sin\left(t + \frac{\pi}{2}\right) = \cos t$ ve $\cos\left(t + \frac{\pi}{2}\right) = -\sin t$.
:::

::: proof
\(a) ile (d) arasındaki kurallar @thm:uci-symmetry kurallarıdır; (e) kuralı ise @prop:uci-quarter önermesidir. Yalnızca $180^\circ = \pi$ ve $90^\circ = \frac{\pi}{2}$ yazılır.
:::

\(a) kuralı, sinüsün tek fonksiyon (@def:eo-odd), kosinüsün çift fonksiyon (@def:eo-even) olduğunu söyler. Tanım kümeleri olan bütün gerçek sayılar kümesi simetriktir. Bölüm 7 bu özellikleri grafikler üzerinde gösterir.

::: proposition prop:rad-turn (Dönme, noktaları çember üzerinde taşır)
$O$ etrafında $\varphi$ açısı kadar dönme, bütün $t$ ve $\varphi$ gerçek sayıları için $P(t)$ noktasını $P(t + \varphi)$ noktasına götürür.
:::

::: proof
$P(t)$ noktası, $A = (1, 0)$ noktasından başlayan bir noktanın $t$ kadar döndükten sonra durduğu yerdir. $\varphi$ kadar dönme $A$'yı $P(\varphi)$'ye götürür. İki dönmeyi art arda yapın: önce $\varphi$ kadar, sonra $t$ kadar. $A$'dan başlayan nokta $P(\varphi)$'ye gider, sonra çember boyunca $t$ işaretiyle bir $t$ uzaklığı daha gider. Toplamda işaretli $\varphi + t$ uzaklığını kat eder, yani $P(t + \varphi)$'de durur. Aynı merkez etrafındaki dönmeler yer değiştirebilir, bu yüzden iki dönmenin sırası önemli değildir.
:::

## Hesap makinesiyle değerler

Radyan kipinde bir hesap makinesi $\sin 1 \approx 0.841$ ve $\cos 1 \approx 0.540$ verir. $0 < 1 < \frac{\pi}{2} \approx 1.571$ olduğundan 1 açısı birinci bölgededir, bu yüzden iki değer de pozitiftir. Hesap makinesi kullanmadan önce bölgeyi bulun. Bölge size işaretleri söyler.

::: example ex:rad-order (Hangisi en büyük?)
$\sin 1$, $\sin 2$ ve $\sin 3$ değerlerini hesap makinesi olmadan sıralayın.

\(b) kuralına göre $\sin 2 = \sin(\pi - 2)$ ve $\sin 3 = \sin(\pi - 3)$ olur; burada $\pi - 2 \approx 1.14$ ve $\pi - 3 \approx 0.14$'tür. 0.14, 1 ve 1.14 sayılarının üçü de 0 ile $\frac{\pi}{2}$ arasındadır. @prop:rtt-increasing önermesine göre sinüs orada artandır. Yani $\sin 3 < \sin 1 < \sin 2$. Hesap makinesi $0.141 < 0.841 < 0.909$ verir.
:::

::: pitfall pit:rad-pi-180 ($\pi$ sayısı 180 değildir)
$\pi$ açısı yarım dönüştür ve yarım dönüş $180^\circ$'dir. Ama $\pi$ sayısı yaklaşık 3.14'tür, 180 değil. Yani $\sin\pi = \sin 180^\circ = 0$, ama $\sin 180$, yani 180 radyanın sinüsü, yaklaşık $-0.801$'dir. “$\pi = 180^\circ$” ifadesini yalnızca derece işaretiyle yazın.
:::

::: check chk:rad-real
1. Tam değerleri bulun: $\sin\frac{4\pi}{3}$, $\cos\frac{7\pi}{4}$, $\tan\left(-\frac{\pi}{6}\right)$, $\cos 5\pi$.
2. $P(4)$ hangi bölgededir? $\sin 4$, $\cos 4$ ve $\tan 4$'ün işaretlerini verin.
3. $\sin(t + 4\pi) + \sin(-t)$ ve $\cos(\pi - t) + \cos t$ ifadelerini sadeleştirin.
:::
