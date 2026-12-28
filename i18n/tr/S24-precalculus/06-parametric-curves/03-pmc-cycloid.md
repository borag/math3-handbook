---
title: "Sikloit"
source: content/S24-precalculus/06-parametric-curves/03-pmc-cycloid.md
source_hash: "a9074c6d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi bölümün ilk sorusunu cevaplayabiliriz. Bir tekerlek düz bir doğru boyunca yuvarlanıyor ve biz dış kenarı üzerindeki bir noktayı izliyoruz.

::: definition def:pmc-cycloid (Sikloit)
Yarıçapı $r$ olan bir tekerlek bir doğru boyunca kaymadan yuvarlanır. Tekerleğin dış kenarı üzerindeki bir noktanın çizdiği eğriye **sikloit** denir.
:::

“Kaymadan” demek, tekerleğin patinaj yapmaması demektir: tekerleğin zeminde aldığı yolun uzunluğu, tekerleğin zemine değen yayının uzunluğuna eşittir. Bu tek koşul bütün eğriyi belirler.

## Denklemler

Doğruyu $x$ ekseni üzerine koyun ve tekerlek sağa doğru yuvarlansın. Başlangıçta $P$ noktası $O$ orijininde olsun. $t$, tekerleğin radyan cinsinden döndüğü açı olsun. @fig:pmc-cycloid-derive tekerleği $t = 2.2$ açısında gösteriyor.

::: theorem thm:pmc-cycloid (Sikloidin denklemleri)
Tekerlek $t$ açısı kadar döndükten sonra nokta şurada bulunur:
$$ x = r(t - \sin t), \qquad y = r(1 - \cos t). $$
:::

::: proof
$T$ tekerleğin zemine değdiği nokta, $C$ de merkezi olsun. @prop:rad-arc-sector gereğince tekerleğin $TP$ yayının uzunluğu $rt$'dir. Tekerlek kaymadığı için $OT$ de $rt$ uzunluğundadır. Böylece $T = (rt, 0)$ ve $C = (rt, r)$ olur.

Başlangıçta $CP$ yarıçapı dosdoğru aşağıyı, yani $(0, -1)$ yönünü gösterir. Sağa yuvarlanırken tekerlek saat yönünde döner. Bu yüzden $t$ açısından sonra $CP$ yarıçapı, $(0, -1)$ yönünün saat yönünde $t$ kadar döndürülmüşünü gösterir. Bu yön $(-\sin t, -\cos t)$'dir. Dolayısıyla
$$ P = C + r(-\sin t, -\cos t) = (rt - r\sin t,\ r - r\cos t). $$
:::

::: figure fig:pmc-cycloid-derive {fig=s24-pmc-cycloid-derive width=0.85}
$r = 1$ ve $t = 2.2$ için sikloidin elde edilişi. Zemindeki $OT$ ile tekerleğin $TP$ yayı (ikisi de kalın) aynı $rt$ uzunluğundadır. $P$ noktası, aşağı bakan $CT$ yarıçapından $t$ açısı kadar uzaktadır. $C$'nin $r\sin t$ kadar solunda ve $r\cos t$ kadar altındadır (burada $\cos t < 0$ olduğu için $P$, $C$'nin üstündedir).
:::

Yön, birkaç açıda kontrol edilebilir. $t = \frac{\pi}{2}$ olduğunda tekerlek çeyrek tur atmıştır ve $P$, merkezin solunda $r$ yüksekliğindedir: formül $\left(r\left(\frac{\pi}{2} - 1\right), r\right)$ verir. Bu nokta, $C = \left(\frac{\pi r}{2}, r\right)$'nin $r$ kadar solundadır. $t = \pi$ için formül $(\pi r, 2r)$ verir, yani tekerleğin en üst noktasını.

## Bir kemerin biçimi

$t$, 0'dan $2\pi$'ye giderken nokta zeminden yükselir, $t = \pi$'de en üste çıkar ve $t = 2\pi$'de yeniden iner. Böylece sikloidin bir kemerinin genişliği tekerleğin çevresi olan $2\pi r$, yüksekliği ise çap olan $2r$'dir. Kemerler tekrar eder: $x(t + 2\pi) = x(t) + 2\pi r$ ve $y(t + 2\pi) = y(t)$. Kemerlerin arasında eğri, $x = 0, \pm 2\pi r, \pm 4\pi r, \dots$ noktalarında zemine sivri noktalarda değer. Bu noktalara sivri uç denir.

::: example ex:pmc-reflector (Reflektör)
Başlangıçtaki bisiklet tekerleği için $r = 0.35$ metredir. Her kemer $2\pi \cdot 0.35 \approx 2.20$ metre genişliğinde ve $0.70$ metre yüksekliğindedir. Reflektör yola değdikten çeyrek tur sonra şurada bulunur:
$$ \left(0.35\left(\frac{\pi}{2} - 1\right),\ 0.35\right) \approx (0.20,\ 0.35), $$
yani yalnızca 20 santimetre ileridedir ama şimdiden 35 santimetre yukarıdadır. Kemer yolun yakınında diktir, tepeye yakın yerde ise düzdür.
:::

Sikloidin iki ünlü ölçüsü vardır. Bir kemerin altındaki alan $3\pi r^2$'dir, yani tekerleğin alanının üç katıdır. Bir kemerin uzunluğu ise $8r$'dir, yani çapın dört katıdır. Bunlar 1600'lerde bulundu. N2 Çok Değişkenli Analiz ikisini de integrallerle bulur: uzunluğu 3. bölümünde, alanı 13. bölümünün bir alıştırmasında. Hikâyeyi notlar anlatır.

::: pitfall pit:pmc-radians ($t$ açısı radyan cinsindendir ve resimde görünmez)
$OT = rt$ yuvarlanma koşulu, yalnızca $t$ radyan cinsinden olduğunda geçerlidir. Ayrıca $t$, tekerleğin döndüğü açıdır, yani @fig:pmc-cycloid-derive içinde $C$ noktasındaki açıdır. $O$'dan $P$'ye giden ışının açısı değildir ve yoldan okuyabileceğiniz bir açı da değildir.
:::

## Tekerleğin içindeki ve dışındaki noktalar

Merkezden $d$ uzaklıkta, bir jant telinin üzerine sabitlenmiş bir reflektör, dönme kısmında $r$ yerine $d$ olacak şekilde aynı biçimde hareket eder. Merkez yine $(rt, r)$ noktasındadır, bu yüzden nokta şurada bulunur:
$$ x = rt - d\sin t, \qquad y = r - d\cos t. $$
Böyle bir eğriye trokoit denir. @fig:pmc-trochoids iki türü gösteriyor.

$d < r$ ise nokta tekerleğin içindedir. Yüksekliği $r - d\cos t$, $r - d > 0$ ile $r + d$ arasında kalır. Bu yüzden zemine hiç değmez ve yol düzgün bir dalgadır. $d > r$ ise nokta tekerleğin dışındadır. Bu, trenin raylar üzerinde kalmasını sağlamak için rayın üst yüzeyinin altına uzanan bir tren tekerleğinin kenar çıkıntısı gibidir. Her dönüşün en alt noktasında nokta zeminin altındadır ve yolda ilmekler vardır.

::: figure fig:pmc-trochoids {fig=s24-pmc-trochoids width=0.95}
$r = 1$ için tekerleğin iki dönüşünde çizilen iki trokoit. (a) $d = \frac{1}{2}$: bir jant teli üzerindeki nokta, zemine hiç ulaşmayan bir dalga çizer. (b) $d = \frac{3}{2}$: bir tren tekerleğinin kenar çıkıntısı üzerindeki nokta ilmekler çizer ve her dönüşün en altında rayın altına iner.
:::

Her ilmekte nokta geriye doğru, trenin hareketinin tersine gider. Bunu $t = 0$ yakınında görmek için @thm:nfo-sinc sonucunu hatırlayın: küçük $t$ için $\sin t \approx t$. O zaman $x \approx rt - dt = (r - d)t$ olur. Bu, $d > r$ iken küçük $t > 0$ için negatiftir. Yani tren ileri giderken kenar çıkıntısının en alt kısmı geriye doğru gider. @sec:pmc-speed “geriye doğru gider” ifadesini bir hız vektörüyle kesin hâle getirir.

::: check chk:pmc-cycloid
1. Yarıçapı 2 olan bir tekerlek $\frac{\pi}{2}$ kadar döndü. Sikloidin noktası nerededir?
2. Sikloidin noktası hangi zamanlarda zemindedir ve nerededir?
3. Yarıçapı 0.3 metre olan bir tekerlek, en altta başlayan reflektör ilk kez en üste çıkana kadar yuvarlanıyor. Tekerlek ne kadar yol almıştır?
4. Sikloidin noktası hangi $t$ değerleri için merkezin yüksekliği olan $r$ yüksekliğindedir?
:::
