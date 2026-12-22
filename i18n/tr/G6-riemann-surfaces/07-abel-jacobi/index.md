---
title: "Abel-Jacobi teoremi"
source: content/G6-riemann-surfaces/07-abel-jacobi/index.md
source_hash: "8b684da4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $\mathbb{C}/\Lambda$ simidi üzerinde $dz$ diferansiyelinin sıfırı yoktur ve bir başlangıç noktasından $p$'ye integrali, bir periyot farkıyla, $p$ noktasının kendisini geri verir. @fig:ajac-opening bunu gösterir. Cinsi $g$ olan bir yüzeyin $g$ bağımsız holomorf diferansiyeli vardır. Bunların integralleri birlikte $\mathbb{C}^g$'de, periyotlardan oluşan bir kafes farkıyla tanımlı bir vektör ve böylece yüzeyden karmaşık boyutu $g$ olan bir simide, yani Jacobi varyetesine, giden bir dönüşüm verir. Bu dönüşüm bize derecesi $0$ olan hangi bölenlerin fonksiyonların bölenleri olduğunu söyler. Bölüm 5 bu soruyu $g \geq 2$ için açık bırakmıştı.

::: figure fig:ajac-opening {fig=g6-ajac-opening width=1}
$dz$'nin $\mathbb{C}/(\mathbb{Z} + \tau\mathbb{Z})$ simidi üzerindeki integrali. (a) Simit üzerinde $p_0$'dan $p$'ye iki yol. Düz çizgiyle çizilen yol kısadır. Kesikli çizgiyle çizilen yol, $p$'ye varmadan önce simidin çevresini bir kez dolanır. (b) Yolların düzleme yükseltmeleri, farkları $1$ periyodu olan iki noktada biter. Demek ki $\int_{p_0}^p dz$ bir periyot farkıyla tanımlıdır ve $\Lambda$ modülünde $p - p_0$'dır.
:::

Kısım 7.1, 7.2 ve 7.3 simidi, $2g$ çevrimin standart bir seçimini ve periyotlar arasındaki bağıntıları ele alır. Kısım 7.4 Jacobi varyetesini ve Abel-Jacobi dönüşümünü tanımlar. Kısım 7.5 Abel teoremini, Kısım 7.6 ters çevirme teoremini ve cinsi $1$ olan her kompakt yüzeyin bir simit olduğunu ispatlar. Kısım 7.7 bir periyot matrisinin teta fonksiyonunu kurar, Kısım 7.8 ise eliptik eğrilere bir bağlantıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- çevrimlerin kesişim sayılarını ve $y^2 = h(x)$'in bir kanonik homoloji tabanını bulmak;
- bilineer bağıntıları çıkarmak ve periyot matrisinin simetrik olduğunu, sanal kısmının da pozitif tanımlı olduğunu göstermek;
- bir simidin ve $y^2 = x^5 - 1$'in periyot matrislerini elle ve Go paketi `periodmatrix` ile hesaplamak;
- periyot kafesini, Jacobi varyetesini ve Abel-Jacobi dönüşümünü tanımlamak;
- Abel teoreminin iki yönünü de ispatlamak ve bir bölenin esas olup olmadığına integrallerle karar vermek;
- simetrik kuvveti haritalarla betimlemek, Jacobi ters çevirme teoremini ispatlamak ve cinsi $1$ olan kompakt bir yüzeyin bir simit olduğunu göstermek;
- Riemann teta fonksiyonunun temel özelliklerini ispatlamak ve cins $1$'de sıfırlarını bulmak.

## Ön koşullar

G5'ten yüzeylerin homolojisine (@cor:shom-h1-examples), çokgen sözcüklerine (@def:cw-polygon-word), bir yüzey üzerindeki kup çarpımına (@prop:cup-surfaces) ve Poincaré dualitesine (@thm:pdual-closed) ihtiyacınız var. G4'ten de Rham teoremine (@thm:drc-de-rham) ve formlar için Poincaré dualitesine (@prop:drc-poincare-duality) ihtiyacınız var. Bu ciltten cinse (@def:rsurf-genus), periyotlara (@def:sdf-period, @thm:sdf-period-map), Stokes teoremine (@eq:sdf-stokes), $y^2 = h(x)$ üzerindeki diferansiyellere (@prop:sdf-hyperelliptic-differentials), @thm:hodg-dimension teoremine, @cor:hodg-dbar sonucuna, sınıf grubuna (@eq:divl-class-group) ve Riemann-Roch teoremine (@thm:rroc-riemann-roch) ihtiyacınız var. N5'ten eliptik fonksiyonlara ve argüman ilkesine ihtiyacınız var.
