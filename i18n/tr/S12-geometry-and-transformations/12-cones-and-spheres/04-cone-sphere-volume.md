---
title: Kürenin hacmi
source: content/S12-geometry-and-transformations/12-cones-and-spheres/04-cone-sphere-volume.md
source_hash: "b484c56a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir topun tabanı, tepe noktası ve düz bir yüzü yoktur. Bu yüzden prizmalar ve piramitler için olan kurallar ona uymaz. 2200 yıldan uzun zaman önce Arşimet akıllıca bir yol buldu: bir topun yarısını, içinden bir koni çıkarılmış bir silindirle karşılaştırdı. Bu kısımda onun fikrini izleyeceğiz.

## Küreler ve yarım küreler

Merkezi $O$ ve yarıçapı $r$ olan bir [[sphere]], $O$'ya uzaklığı en çok $r$ olan bütün noktaların oluşturduğu geometrik cisimdir. Yüzeyi, $O$'ya uzaklığı tam olarak $r$ olan noktalardan oluşur. Günlük dille, küre bir toptur.

Merkezden geçen her düzlem küreyi iki eş parçaya ayırır. Her parçaya **yarım küre** denir. Yarım kürenin yarıçapı $r$ olan bir daire biçiminde düz bir yüzü ve eğri bir yüzeyi vardır. Bir kâse ve bir kubbe yarım küredir.

## Arşimet'in fikri

Yarıçapı $r$ olan bir yarım küreyi, @fig:cone-archimedes (a) içindeki gibi düz yüzünün üzerine koyun. Yanına yarıçapı $r$ ve yüksekliği $r$ olan bir silindir koyun. Silindirin içinden bir koni çıkarın: koninin tepe noktası silindirin alt yüzünün merkezindedir ve koninin tabanı silindirin üst yüzüdür, (b) içindeki gibi.

::: figure fig:cone-archimedes {fig=s12-cone-archimedes width=0.95}
(a) Yarıçapı $r$ olan bir yarım küre düz yüzü üzerinde duruyor. (b) Yarıçapı $r$ ve yüksekliği $r$ olan, içinden bir koni çıkarılmış bir silindir. Koninin tepe noktası alt yüzün merkezindedir. $z$ yüksekliğindeki bir düzlem (a) cismini bir daire, (b) cismini bir halka (koyu) biçiminde keser.
:::

İki cismin de yüksekliği $r$'dir. Şimdi onları yere paralel, $z$ yüksekliğindeki bir düzlemle kesin. @fig:cone-profile, kesitleri ölçebilmemiz için iki cismi ortadan ikiye kesilmiş ve yandan görülmüş olarak gösteriyor.

::: figure fig:cone-profile {fig=s12-cone-profile width=0.75}
@fig:cone-archimedes içindeki iki cisim ortadan kesilmiş ve yandan görülüyor. (a) Yarım küre bir dairenin dörtte biridir. $z$ yüksekliğinde kesiti eksenden $\sqrt{r^2 - z^2}$ kadar uzanır. (b) İçinden koni çıkarılmış silindir, bir kareden bir üçgen çıkarılmış hâlidir. $z$ yüksekliğinde kesiti $z$'den $r$'ye uzanır.
:::

::: proposition prop:cone-equal-cuts (Arşimet'in kesitleri)
$0 \le z \le r$ olan her $z$ yüksekliğinde düzlem, yarım küreyi ve içinden koni çıkarılmış silindiri alanları aynı olan şekillerde keser:
$$\pi r^2 - \pi z^2.$$
:::

::: proof
Yarım kürenin kesiti, merkezi eksen üzerinde ve $O$ merkezinin $z$ kadar üstünde olan bir dairedir. Yarıçapına $s$ deyin. Bu dairenin çemberi üzerinde bir $P$ noktası alın, @fig:cone-profile (a) içindeki gibi. $P$ kürenin yüzeyinde olduğu için $OP$ uzaklığı $r$'dir. Köşeleri $O$, $P$ ve dairenin merkezi olan üçgenin, dairenin merkezinde bir dik açısı vardır. Dik kenarları $z$ ve $s$, uzun kenarı $r$'dir. Pisagor bağıntısına (@thm:pyth-theorem) göre $s^2 + z^2 = r^2$ olur, yani $s^2 = r^2 - z^2$. Dairenin alanı $\pi s^2 = \pi r^2 - \pi z^2$'dir.

Silindirin kesiti yarıçapı $r$ olan bir dairedir. Koninin $z$ yüksekliğindeki kesiti yarıçapı $z$ olan bir dairedir. Koni, alttaki bir noktadan başlayıp $r$ yüksekliğinde $r$ yarıçapına ulaşır. Bu yüzden her yükseklikte yarıçapı yüksekliğine eşittir, @fig:cone-profile (b) içindeki köşegenin gösterdiği gibi. Koniyi çıkardığımızda kesit bir halka olur: yarıçapı $r$ olan daireden yarıçapı $z$ olan daire çıkarılmıştır. Alanı $\pi r^2 - \pi z^2$'dir.
:::

## Hacim

$r$ yüksekliğinin üstünde iki cisim de kesilmez. Bu yüzden Cavalieri ilkesine göre yarım kürenin hacmi, içinden koni çıkarılmış silindirin hacmine eşittir. Silindirin hacmi $\pi r^2 \times r = \pi r^3$'tür. Koninin hacmi $\frac{1}{3}\pi r^2 \times r = \frac{1}{3}\pi r^3$'tür. Böylece yarım kürenin hacmi şudur:
$$\pi r^3 - \frac{1}{3}\pi r^3 = \frac{2}{3}\pi r^3.$$
Bir küre iki yarım küredir.

::: theorem thm:cone-sphere-volume (Kürenin hacmi)
Yarıçapı $r$ olan bir **kürenin hacmi** şudur:
$$V = \frac{4}{3}\pi r^3.$$
Yarıçapı $r$ olan bir yarım kürenin hacmi $\frac{2}{3}\pi r^3$'tür.
:::

::: proof
@prop:cone-equal-cuts ve Cavalieri ilkesine göre bir yarım kürenin hacmi, yarıçapı $r$ ve yüksekliği $r$ olan silindirin hacminden, aynı tabana ve yüksekliğe sahip koninin hacmi çıkarılarak bulunur. Bu, $\pi r^3 - \frac{1}{3}\pi r^3 = \frac{2}{3}\pi r^3$ eder. İki yarım küre küreyi oluşturur, bu yüzden $V = 2 \times \frac{2}{3}\pi r^3 = \frac{4}{3}\pi r^3$.
:::

Bu kuralda yarıçapın küpü alınır, çünkü bir hacimde üç uzunluk vardır. Yarıçapı 3 cm olan bir topun hacmi şudur:
$$V = \frac{4}{3} \times \pi \times 3^3 = \frac{4}{3} \times 27\pi = 36\pi \approx 113.1\ \text{cm}^3.$$

## Silindirin içinde bir küre

Yarıçapı $r$ olan bir topu, onu alabilen en küçük kutunun içine koyun, @fig:cone-in-cylinder içindeki gibi. Kutu, yarıçapı $r$ ve yüksekliği $2r$ olan bir silindirdir. Top kutunun tabanına ve kapağına değer, yanal yüzeyine de çepeçevre değer.

::: figure fig:cone-in-cylinder {fig=s12-cone-in-cylinder width=0.4}
Yarıçapı $r$ olan bir top, onu tam saran bir silindirin içinde. Silindirin yarıçapı $r$, yüksekliği $2r$'dir.
:::

Silindirin hacmi $\pi r^2 \times 2r = 2\pi r^3$'tür. Topun hacmi $\frac{4}{3}\pi r^3$'tür ve bu, $2\pi r^3$'ün $\frac{2}{3}$'sidir. Yani top, kutunun üçte ikisini doldurur. Aynı kutudaki, aynı tabana ve yüksekliğe sahip bir koninin hacmi $\frac{1}{3} \times 2\pi r^3 = \frac{2}{3}\pi r^3$'tür. Koninin, topun ve silindirin hacimleri şu oranda olur:
$$\frac{2}{3}\pi r^3 : \frac{4}{3}\pi r^3 : 2\pi r^3 = 1 : 2 : 3.$$
Arşimet bu oranı ispatladı ve onunla gurur duydu.

::: example ex:cone-football (Bir futbol topu)
Bir futbol topunun yarıçapı 11 cm'dir. Hacmi şudur:
$$V = \frac{4}{3} \times \pi \times 11^3 = \frac{4}{3} \times 1331\pi \approx 5575\ \text{cm}^3,$$
bu da yaklaşık 5.6 litre hava eder.
:::

::: example ex:cone-bowl (Bir kâse)
Bir kâse, iç yarıçapı 6 cm olan bir yarım küredir. Kâseye sığan miktar şudur:
$$V = \frac{2}{3} \times \pi \times 6^3 = \frac{2}{3} \times 216\pi = 144\pi \approx 452\ \text{cm}^3,$$
yani yarım litreden biraz az.
:::

::: pitfall pit:cone-cube-radius (Yarıçapın küpünü alın)
Eren, yarıçapı 3 cm olan topun hacmini $\frac{4}{3}\pi \times 3^2 = 12\pi$ diye buluyor. Yarıçapın küpünü almak yerine karesini alıyor. Bir hacim için üç uzunluk gerekir, bu yüzden yarıçap üç kez yer alır: $r^3 = r \times r \times r$. Ayrıca bir problem topun çapını veriyorsa önce onu 2'ye bölün.
:::

::: check chk:cone-sphere-volume
1. Yarıçapı 6 cm olan bir topun hacmini bulun. Cevabı $\pi$ ile verin.
2. Bir cam bilyenin çapı 2 cm'dir. Hacmini onda birler basamağına kadar bulun.
3. Bir kubbe, yarıçapı 10 m olan bir yarım küredir. İçinde kaç metreküp hava vardır?
:::
