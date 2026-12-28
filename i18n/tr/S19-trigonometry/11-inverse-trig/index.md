---
title: Ters trigonometrik fonksiyonlar
source: content/S19-trigonometry/11-inverse-trig/index.md
source_hash: "394cdf8d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Uzunluğu 5 m olan bir merdiven bir duvara dayanıyor ve üst ucu yerden 4 m yüksekte. Merdiven yerle kaç derecelik bir açı yapar? Açının sinüsü $\frac45 = 0.8$ olur, yani sinüsü $0.8$ olan açıyı bulmamız gerekir. Hesap makinesinde bunun için bir tuş vardır ve tuşun üzerinde çoğunlukla $\sin^{-1}$ yazar. Makine $53.13^\circ$ verir.

Ama $\sin 126.87^\circ$ da $0.8$'dir. $53.13^\circ + 360^\circ k$ ve $126.87^\circ + 360^\circ k$ biçimindeki her açının sinüsü de öyledir. @fig:atr-opening içindeki resim aynı durumu $\frac12$ değeri için gösterir. $y = \frac12$ doğrusu sinüs dalgasını sonsuz kez keser. Bu yüzden “Hangi açının sinüsü $0.8$'dir?” sorusunun sonsuz sayıda cevabı vardır ve hesap makinesi bunlardan birini seçer.

::: figure fig:atr-opening {fig=s19-atr-opening width=1}
$y = \sin x$ fonksiyonunun grafiği ve $y = \frac12$ doğrusu. Doğru dalgayı sonsuz sayıda noktada keser. Bunlardan yalnızca biri, $-\frac{\pi}{2}$ ile $\frac{\pi}{2}$ arasındaki aralığın üzerinde renkli çizilen kısımdadır: $x = \frac{\pi}{6}$ olan nokta.
:::

Bu bölümde hesap makinesinin hangi cevabı seçtiğini ve nedenini göreceğiz. S17'de yaptığımız gibi, bir fonksiyonun tanım kümesini daraltır, onu görüntü kümesine birebir ve örten yaparız ve sonra tersini alırız. Bu, üç yeni fonksiyon verir: arksinüs, arkkosinüs ve arktanjant. Bu fonksiyonlar sinüsün, kosinüsün ya da tanjantın bir değerini yeniden bir açıya çevirir.

::: note {for=teachers}
Kısım 1, arksinüsü S17'deki kısıtlamayla tanımlar ve esas değeri tanıtır. Kısım 2, aynısını kosinüs ve tanjant için yapar. Kısım 3, $\arcsin x + \arccos x = \frac{\pi}{2}$ eşitliğini ispatlar ve $\cos(\arcsin x)$ gibi bileşkelerin değerini bir dik üçgenle bulur. Kısım 4, Bölüm 9'daki formülle arktanjantları toplar ve $\pi$ için Machin formülüyle biter. Kitap $\arcsin x$ yazar ve $\sin^{-1}$ gösterimini yalnızca hesap makinesi tuşlarındaki bir etiket olarak anar; bu hata hakkındaki nota ön bölümde bakın. $\arcsin(\sin x) = x$ kuralı $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$ dışında geçerli değildir ve öğrenciler bunu $x = \frac{5\pi}{6}$ ile denemelidir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. $\arcsin$, $\arccos$ ve $\arctan$ fonksiyonlarını tanımlamak; tanım kümelerini, görüntü kümelerini ve grafiklerini vermek;
2. $\arcsin\left(-\frac12\right)$ ve $\arccos\left(-\frac{\sqrt3}{2}\right)$ gibi tam değerleri bulmak, diğerleri için hesap makinesini kullanmak;
3. sadeleştirme kurallarını dikkatle kullanmak ve $\cos\left(\arcsin\frac35\right)$ gibi değerleri bir dik üçgenle bulmak;
4. iki arktanjantı $\tan(a + b)$ formülüyle toplamak ve $\arctan\frac12 + \arctan\frac13 = \frac{\pi}{4}$ eşitliğini ispatlamak.

## Başlamadan önce

S17'den ters fonksiyonlara (@def:finv-inverse), sadeleştirme kurallarına (@prop:finv-cancel), bir fonksiyonun daha küçük bir tanım kümesine kısıtlamasına (@def:finv-restriction) ve $y = x$ doğrusuna göre simetriye (@thm:finv-mirror) ihtiyacınız var. Bölüm 2'den $30^\circ$, $45^\circ$ ve $60^\circ$ için tam değerlere ihtiyacınız var. Bölüm 5 ve 6'dan $(\cos\theta, \sin\theta)$ noktasına ve radyana ihtiyacınız var. Bölüm 7'den sinüsün, kosinüsün ve tanjantın grafiklerine ihtiyacınız var. Sinüs $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$ aralığında artar (@prop:wav-increasing) ve $-1$ ile 1 arasındaki her değeri alır (@prop:wav-range). Kosinüs $[0, \pi]$ aralığında azalır (@exr:wav-cos-decreasing). Tanjant $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ aralığında artar ve orada her gerçek sayı değerini alır (@thm:wav-tangent). Bölüm 8'den $\sin^2\theta + \cos^2\theta = 1$ kuralına ihtiyacınız var. Bölüm 9'dan $\tan(a + b)$ formülüne (@thm:afm-tangent), Bölüm 10'dan iki kat açı formüllerine (@thm:dha-double) ihtiyacınız var. Bir örnekte Bölüm 4'teki kosinüs teoremi kullanılır.
