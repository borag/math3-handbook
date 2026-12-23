---
title: "Demetler ve yerel halkalı uzaylar"
source: content/G13-schemes/01-locally-ringed-spaces/index.md
source_hash: "7d9fb339"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$y = 0$ doğrusu $y = x^2$ parabolüne orijinde değer, $y = 1$ doğrusu ise onu iki noktada keser. İkinci doğruyu, birincinin üzerine gelecek biçimde aşağı kaydırın. İki nokta birbirine yaklaşıp birleşir ve sonunda tek bir ortak nokta kalır. Bu nokta size doğrunun teğet olduğunu söylemez. Denklemler söyler: $k$ cisminde $1 + 1 \ne 0$ ise birinci doğru için $k[x]/(x^2)$, ikincisi için $k \times k$ halkasını verirler. İki halkanın da $k$ üzerindeki boyutu $2$'dir (@fig:lrs-opening).

::: figure fig:lrs-opening {fig=g13-lrs-opening width=0.95}
$1 + 1 \ne 0$ olan bir $k$ cismi üzerinde, $y = 0$ ve $y = 1$ doğrularıyla birlikte $y = x^2$ parabolü. Solda: tek bir değme noktası ve iki kesişim noktası. Sağda: parabolün $k[x]$ halkası ve iki bölüm halkası, her birinin $k$ üzerindeki bir tabanıyla.
:::

Demek ki yalnız bir noktası olan ve fonksiyonlar halkası $k[x]/(x^2)$ olan bir uzay istiyoruz. Üzerindeki $x$ fonksiyonunun biricik noktadaki değeri $0$'dır ve yine de $0$ fonksiyonu değildir. Bir fonksiyon değerleriyle belirlenmediğinde, fonksiyonlu uzay nedir?

Bu bölüm iki adımda cevap verir. Bir halka demeti her açık kümeye bir halka verir ve böyle demetleri küçük parçalardan kurmayı öğreniriz. Sonra tek bir koşul değerleri geri verir: her sapın yalnız bir maksimal ideali olmalıdır. Sonuç bir yerel halkalı uzaydır ve Bölüm 3'ün şemaları bu türdendir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir demeti, açık kümelerden oluşan bir taban üzerindeki değerlerinden kurmak ve demetleri bir açık örtü boyunca yapıştırmak;
- sapları ve destekleri bulmak ve direkt ve ters görüntülerin bir tam diziye ne yaptığını söylemek;
- yerel halkalı uzayların bir morfizmasını halkalı uzayların başka morfizmalarından ayırt etmek ve böyle uzayları yapıştırmak;
- bir fonksiyonun değerini, $X_f$ açık kümesini ve idempotent fonksiyonları kullanmak;
- sonlu bir uzay üzerindeki bir demetin kesitlerini bir matrisin çekirdeği olarak hesaplamak.

## Ön koşullar

F6, Bölüm 12'nin, @sec:g13-recall kısmında etiketleriyle listelenen [[sheaf|demetleri]] ve [[stalk|sapları]] ile G7, Kısım 12.2'nin [[space-with-functions|fonksiyonlu uzayları]] gerekir. A6 ve A7'den [[local-ring|yerel halkalar]], bir asal idealde [[ring-localization|yerelleştirme]] ve [[discrete-valuation-ring|ayrık değerleme halkaları]] gerekir. G1'den bir [[topological-space|topolojinin tabanı]] ve [[top-connected-space|bağlantılı uzaylar]] gerekir.
