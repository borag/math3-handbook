---
title: Koniler
source: content/S12-geometry-and-transformations/12-cones-and-spheres/02-cone-cones.md
source_hash: "f0800ab7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dondurma külahı, bir huni, bir kum yığını ve yuvarlak bir kulenin çatısı birer konidir. Bir [[cone]], tabanı yuvarlak olan bir piramide benzer. Bu kısımda koniyi bir piramitle Cavalieri ilkesi yardımıyla karşılaştırıyoruz ve hacmini buluyoruz.

## Koninin parçaları

Koninin tabanı bir dairedir ve tabanın düzleminin dışında bir tepe noktası vardır. Yanal yüzeyi, tepe noktasından taban çemberinin üzerindeki her noktaya çizilen doğru parçalarının hepsinden oluşur. Koninin yarıçapı $r$, tabanın yarıçapıdır. Yükseklik $h$, tepe noktasının taban düzlemine uzaklığıdır ve düzleme diktir, @fig:cone-parts (c) içindeki gibi. Dik bir konide yüksekliğin ayağı tabanın merkezidir. Eğik bir konide değildir.

Tabana paralel bir düzlem koniyi bir daire biçiminde keser. Bunun nedeni, @prop:cone-section içindeki piramitte olduğu gibidir. Kesitin her noktası, tepe noktasından taban çemberine giden bir doğru parçası üzerinde, yolun $k = \frac{h - z}{h}$ kadarındadır. Bu yüzden kesit, tabanın $k$ ölçek çarpanıyla küçültülmüş bir kopyasıdır. Yarıçapı $kr$ olan bir dairedir ve alanı $k^2 \pi r^2$'dir.

## Koniyi bir piramitle karşılaştırma

Yarıçapı $r$ ve yüksekliği $h$ olan bir koniyi zemine oturtun. Yanına, aynı $h$ yüksekliğinde ve tabanının alanı aynı $\pi r^2$ olan bir kare piramit koyun, @fig:cone-cavalieri içindeki gibi.

::: figure fig:cone-cavalieri {fig=s12-cone-cavalieri width=0.75}
Bir kare piramit ve bir koni aynı zeminde duruyor. Tabanlarının alanı aynı ve 4'tür, yükseklikleri de aynı ve 3'tür. Zemine paralel bir düzlem her iki cismi de kesiyor. İki kesitin (koyu) alanları yine eşittir.
:::

$z$ yüksekliğindeki bir düzlem koniyi, alanı $k^2 \pi r^2$ olan bir daire biçiminde keser. Piramidi, aynı $k$ ile, alanı $k^2 \pi r^2$ olan bir kare biçiminde keser. Böylece kesitlerin alanları her yükseklikte eşittir ve iki cismin hacimleri eşittir. Bu, koni için kuralı ispatlar.

::: theorem thm:cone-cone-volume (Koninin hacmi)
Yarıçapı $r$ ve yüksekliği $h$ olan bir **koninin hacmi** şudur:
$$V = \frac{1}{3}\pi r^2 h.$$
Bu kural dik ve eğik koniler için doğrudur.
:::

::: proof
Koniyi, yukarıdaki gibi, aynı $h$ yüksekliğine ve $\pi r^2$ taban alanına sahip bir kare piramitle karşılaştırın. Her yükseklikte iki kesitin alanı eşittir, bu yüzden Cavalieri ilkesine göre iki cismin hacmi eşittir. Piramidin hacmi @thm:cone-pyramid-volume gereğince $\frac{1}{3} \times \pi r^2 \times h$'dir.
:::

Koninin taban alanı $B = \pi r^2$'dir. Böylece koni için kural, bir kez daha piramit için olan kuraldır: taban alanı ile yüksekliğin çarpımının üçte biri. Aynı tabana ve yüksekliğe sahip bir silindirin hacmi $\pi r^2 h$'dir. Demek ki bir koninin hacmi, onu saran silindirin hacminin üçte biridir.

Şimdi bölümün başındaki soruyu cevaplayabiliriz. @fig:cone-opening içindeki yuvarlak bardak, yarıçapı 3 cm ve yüksekliği 9 cm olan bir silindirdir. Koni bardağın yarıçapı ve yüksekliği aynıdır. Bu yüzden
$$V_\text{bardak} = \pi \times 3^2 \times 9 = 81\pi \approx 254\ \text{cm}^3, \qquad V_\text{koni} = \frac{1}{3} \times 81\pi = 27\pi \approx 85\ \text{cm}^3.$$
Bir yuvarlak bardak tam olarak üç koni bardağı doldurur. Cevap ölçülere bağlı değildir: aynı tabana ve yüksekliğe sahip her silindir ve koni için 3'tür.

::: example ex:cone-sand-pile (Bir kum yığını)
Bir kamyon, koni biçiminde bir kum yığını boşaltıyor. Yığın altta 4 m genişliğinde ve 1.5 m yüksekliğindedir. Yarıçapı $r = 2$ m'dir, bu yüzden
$$V = \frac{1}{3} \times \pi \times 2^2 \times 1.5 = 2\pi \approx 6.28\ \text{m}^3.$$
:::

::: example ex:cone-funnel (Eksik bir yükseklik)
Patlamış mısır için yapılan bir kâğıt koni $300\ \text{cm}^3$ almalı ve üst kısmı 10 cm genişliğinde olmalı. Koninin yüksekliği ne kadar olmalı? Yarıçap 5 cm'dir, bu yüzden taban alanı $\pi \times 5^2 = 25\pi \approx 78.5\ \text{cm}^2$'dir. Yüksekliğe $h$ deyin. O zaman $\frac{1}{3} \times 78.5 \times h = 300$ olur, yani $78.5h = 900$ ve $h = \frac{900}{78.5} \approx 11.5$ cm.
:::

::: example ex:cone-radius (Eksik bir yarıçap)
Bir koninin yüksekliği 6 cm, hacmi $50\pi\ \text{cm}^3$. O zaman $\frac{1}{3}\pi r^2 \times 6 = 50\pi$ olur, yani $2r^2 = 50$ ve $r^2 = 25$. Yarıçap pozitif kareköktür: $r = \sqrt{25} = 5$ cm.
:::

::: pitfall pit:cone-third (Üçte birini unutmayın)
Eren, @ex:cone-sand-pile içindeki kum yığınının hacmini $\pi \times 2^2 \times 1.5 = 6\pi \approx 18.8\ \text{m}^3$ olarak buluyor. $\frac{1}{3}$ çarpanını unutuyor ve bir silindirin hacmini buluyor. Bu, olması gerekenin üç katıdır. Koni ve piramit tepe noktasına doğru daraldığı için aynı tabana sahip silindirden veya prizmadan daha az alır.
:::

@pit:cyl-diameter içindeki çap tuzağı burada da vardır. Bir problem koninin genişliğini veriyorsa, karesini almadan önce yarıçapı bulmak için onu 2'ye bölün.

::: check chk:cone-cones
1. Yarıçapı 3 cm ve yüksekliği 7 cm olan bir koninin hacmini bulun. Tam cevabı $\pi$ ile, ayrıca onda birler basamağına kadar bir cevap verin.
2. Bir silindir $600\ \text{cm}^3$ alıyor. Aynı tabana ve aynı yüksekliğe sahip bir koni ne kadar alır?
3. Bir koninin taban alanı $20\ \text{cm}^2$ ve hacmi $100\ \text{cm}^3$'tür. Yüksekliğini bulun.
:::
