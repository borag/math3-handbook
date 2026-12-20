---
title: "Gauss eğriliği ve ortalama eğrilik"
source: content/G3-curves-and-surfaces/06-gauss-curvature/index.md
source_hash: "64920aa4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 5'teki şekil operatörü, her teğet düzlemin öz-eşlenik bir dönüşümüdür. Onun iki özdeğeri olan asli eğrilikler, yüzeyin iki doğrultudaki bükülmesini anlatır. Bu iki sayının simetrik iki fonksiyonu çoğu zaman ikilinin kendisinden daha yararlıdır: [[determinant|determinant]] $K = k_1k_2$ ve [[trace|izin]] yarısı $H = (k_1 + k_2)/2$. Bunlar, asli eğriliklerin pürüzsüz olmadığı yerlerde bile pürüzsüzdür ve işaretleri yüzeyin bir noktanın yakınındaki biçimini söyler. @fig:gcv-opening içindeki resim, tepesinde $K > 0$, eteğinde $K < 0$ olan bir tümseği gösterir.

::: figure fig:gcv-opening {fig=g3-gcv-opening width=0.75}
$z = 1.8\,e^{-x^2 - y^2}$ tümseği. İki renk Gauss eğriliğinin işaretini gösterir. Tepede eğrilik pozitiftir ve noktalar eliptiktir. Etekte eğrilik negatiftir ve noktalar hiperboliktir. İkisinin buluştuğu çemberde (kalın) $K = 0$ olur ve noktalar paraboliktir.
:::

$K$ sayısı Gauss eğriliği, $H$ ise ortalama eğriliktir. Gauss, $K$'yi başka bir biçimde tanımlamıştı: birim küre üzerinde normallerin taradığı alanın yüzey üzerindeki alana oranı olarak. Bu bölüm iki tanımın aynı olduğunu ispatlar. Ortalama eğrilik, bir yüzey normalleri boyunca ilerlerken alanının nasıl değiştiğini ölçer ve paralel yüzeyler için Steiner formülü bunu kesin hâle getirir. Son kısım, bilgisayarın bir yüzeyi saklama biçimi olan üçgen ağı için iki eğriliği tanımlar ve bunların pürüzsüz eğriliklere ne kadar iyi yaklaştığını ölçer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Gauss eğriliğini ve ortalama eğriliği tanımlamak, bunları bir haritada iki temel formdan hesaplamak ve onlardan asli eğrilikleri bulmak;
- grafikler ve dönel yüzeyler için $K$ ve $H$'yi hesaplamak, bir noktanın yakınında yüzeyi anlatmak için $K$'nin işaretini kullanmak;
- $K$'nin, Gauss görüntüsünün alanının yüzeyin alanına oranının limiti olduğunu ispatlamak ve toplam eğrilikleri hesaplamak;
- her kompakt yüzeyin bir eliptik noktası olduğunu ispatlamak ve hiçbir kompakt yüzeyin bütün noktalarda $K \le 0$ ya da $H = 0$ olamayacağını çıkarmak;
- bir paralel yüzeyin eğriliklerini hesaplamak ve bir tüpün alanı ile hacmi için Steiner formülünü kullanmak;
- bir üçgen ağında açı eksikliğini ve kotanjant formülünü hesaplamak ve bunların ne kadar hızlı yakınsadığını ölçmek.

## Ön koşullar

Bölüm 5'ten şekil operatörünü (@def:gmap-shape-operator), ikinci temel formu (@def:gmap-second-form), asli eğrilikleri (@def:gmap-principal-curvatures) ve @eq:gmap-det-trace formüllerini, Bölüm 4'ten bir bölgenin alanını (@def:ffm-area) bilmeniz gerekir. N2'den ikinci türev testiyle birlikte [[hessian-matrix|Hesse matrisini]] (@thm:second-derivative-test-rn), uç değer teoremiyle birlikte [[compact-set|kompakt kümeleri]] (@thm:extreme-value-rn) ve değişken değiştirme teoremini (@thm:change-of-variables) bilmeniz gerekir. A1'den $2 \times 2$ bir matrisin [[determinant|determinantını]], [[trace|izini]] ve [[characteristic-polynomial|karakteristik polinomunu]] bilmeniz gerekir.
