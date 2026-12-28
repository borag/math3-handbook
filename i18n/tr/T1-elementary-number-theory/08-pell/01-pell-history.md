---
title: Denklem ve tarihi
source: content/T1-elementary-number-theory/08-pell/01-pell-history.md
source_hash: "0071cf3d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: definition def:pell-equation (Pell denklemi)
$d$, tam kare olmayan bir pozitif tam sayı olsun. $x$ ve $y$ tam sayılarında çözülecek $x^2 - d y^2 = 1$ denklemine **Pell denklemi** (Pell's equation) denir. $x > 0$ ve $y > 0$ ise çözüme pozitif denir.
:::

::: lean def:pell-equation
:::

Aşikâr çözümler $(\pm 1, 0)$ ikilileridir. $d$ bir $c^2$ karesi olsaydı, $(x - cy)(x + cy) = 1$ yalnızca bu çözümlere izin verirdi. $d < 0$ ise $x^2 + |d| y^2 = 1$ eşitliğini sağlayan yalnızca sonlu sayıda ikili vardır. Bu yüzden ilginç durum, tam kare olmayan pozitif bir $d$'dir. O zaman $x^2 - d y^2 = 1$, $x/y$ kesrinin $\sqrt d$'ye yakın olduğunu söyler:
$$
\frac{x}{y} - \sqrt d = \frac{1}{y(x + y\sqrt d)} .
$$
$d = 2$ için $(17, 12)$ çözümü $17/12 = 1.41666\ldots$ verir, oysa $\sqrt 2 = 1.41421\ldots$ olur. Denklemin $\sqrt d$ sayısının sürekli kesriyle bağlantılı olmasının nedeni budur.

Küçük durumlar deneme ile çözülür. $d = 3$ için en küçük pozitif çözüm $(2, 1)$, $d = 7$ için $(8, 3)$, $d = 13$ için $(649, 180)$ olur. Deneme $d = 61$ için sonuç vermez: en küçük pozitif çözüm şudur:
$$
x = 1766319049, \qquad y = 226153980 .
$$
Daha sonra @fig:pell-sizes içindeki resim, en küçük çözümün büyüklüğünün ne kadar düzensiz olduğunu gösterir.

## Uzun bir tarih

@fig:pell-history içindeki resim ana olayları bir zaman çizgisi üzerine yerleştirir. Brahmagupta, 628 tarihli Brahmasphutasiddhanta adlı eserinde, $x^2 - d y^2 = k$ ve $x^2 - d y^2 = k'$ denklemlerinin birer çözümünü $kk'$ için bir çözümde nasıl bileştireceğini buldu [@oconnor2002pe]. Bu bileştirme ile çok sayıda durumu çözdü. Ayrıca $k = \pm 2$ ya da $\pm 4$ için bir çözüm bilindiğinde işi bitiren kuralları vardı. 1150'de II. Bhaskara, devirli yöntemi, yani chakravala yöntemini verdi ve $x^2 - 61y^2 = 1$ denklemini onunla çözdü [@oconnor2002pe]. Yöntemi güvenle kullandı; bu güven neredeyse kesinlikle deneyimden geliyordu, çünkü yöntemin her zaman sona erdiğine dair bir ispatı yoktu.

::: figure fig:pell-history {fig=t1-pell-history width=0.95}
Pell denkleminin ölçeksiz bir zaman çizgisi. Brahmagupta, II. Bhaskara ve Fermat için tarihler [@oconnor2002pe] kaynağını izler. Diğerleri [@lenstra2002] kaynağını izler.
:::

Avrupa'da denklem bir meydan okuma olarak ortaya çıktı. 1657'de Fermat, İngiliz matematikçilerden $x^2 - d y^2 = 1$ denklemini genel olarak çözmelerini istedi. Örnekleri arasında $d = 61$ ve $d = 109$ vardı [@oconnor2002pe; @lenstra2002]. William Brouncker, özünde @sec:pell-from-cf kısmındaki sürekli kesir yöntemi olan bir yöntem buldu. Wallis mektupları 1658'de yayımladı. Euler daha sonra denkleme, onunla hiçbir ilgisi olmayan John Pell'in adını verdi. Görünüşe göre Pell'i Brouncker ile karıştırmıştı [@lenstra2002]. Bu ad kaldı.

Ne Hintli yazarlar ne de Brouncker, bir çözümün her zaman var olduğunu ispatladı. İlk ispatı Lagrange, 1768'de yazılıp 1773'te basılan bir makalede verdi [@lagrange1773a; @lenstra2002]. Onun ispatı, @thm:pell-existence teoremindeki sürekli kesir argümanıdır. Aynı yıllarda Lessing, Arşimet'e atfedilen ve cevabında 15 basamaklı bir $d$ ile bir Pell denklemi saklayan sığır problemini içeren bir Yunanca şiir buldu. @sec:pell-cattle kısmı bu hikâyeyi anlatır.

::: check chk:pell-history
1. $y = 1, 2, 3$ değerlerini deneyerek $x^2 - 6y^2 = 1$ denkleminin en küçük pozitif çözümünü bulun.
2. $x^2 - 4y^2 = 1$ denkleminin neden yalnızca $(\pm 1, 0)$ çözümleri vardır?
3. $(17, 12)$ çözümünü kullanarak $|17/12 - \sqrt 2|$ için bir üst sınır bulun.
:::
