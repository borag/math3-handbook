---
title: "Zaman-frekans analizi ve belirsizlik ilkesi"
source: content/C6-signal-processing/06-time-frequency/index.md
source_hash: "4eb470e0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir ıslık $500$ Hz'de başlar ve bir saniyede $1500$ Hz'e yükselir. Tersten çalındığında $1500$ Hz'den $500$ Hz'e iner. Kimse iki sesi birbirine karıştırmaz, ama Fourier dönüşümlerinin modülü her frekansta aynıdır (@fig:tfrq-whistles). Bir sesi, hangi notanın ne zaman geldiğini görecek biçimde nasıl yazabiliriz?

::: figure fig:tfrq-whistles {fig=c6-tfrq-whistles width=0.95}
Yükselen bir ıslık (üstte) ve aynı ıslığın tersten çalınmış hâli (altta). Solda: iki sesin ilk $20$ milisaniyesi. Ortada: iki dönüşümün modülleri eşittir. Sağda: her kısa parçanın en güçlü frekansı yönü gösterir.
:::

Bir nota kâğıdı, bir ekseninde zaman, öbür ekseninde frekans bulunan bir sayfayla cevap verir. Bu bölüm sinyaller için böyle sayfalar kurar. Kayan bir pencere sinyali parçalara keser ve her parçanın kendi dönüşümü vardır. Parçalar bütün sinyali içerir ve onu parçalardan yeniden kurabiliriz. Bedeli Heisenberg eşitsizliği belirler: zamanda keskin olan bir sayfa frekansta bulanıktır.

Parçalar örtüşür, dolayısıyla sinyalden daha çok sayı içerirler. Böyle vektör sistemlerini, yani çatıları inceliyoruz ve fazlalığı olmayan bir sistemin aynı işi yapıp yapamayacağını soruyoruz. Balian ve Low'un teoremi üstel fonksiyonlar için hayır der. Kosinüsler için cevap evettir ve ses kodlayıcıları bunu kullanır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir spektrogram hesaplamak ve penceresinin uzunluğunu seçmek;
- bir sinyali kısa zamanlı dönüşümünden yeniden kurmak ve verilen modüller için bir sinyal bulmak;
- bir çatının sınırlarını ve dualini bulmak ve bunlarla iterasyon yoluyla hesap yapmak;
- bir pencerenin taşınmış ve modüle edilmiş kopyalarının ne zaman bir çatı oluşturduğuna karar vermek;
- bu türden hiçbir ortonormal tabanın hem zamanda hem frekansta iyi yerelleşmediğini ispatlamak;
- örtüşen, pencerelenmiş kosinüslerden bir ortonormal taban kurmak;
- bir andaki frekansı analitik sinyalden ve Wigner dağılımından okumak.

## Ön koşullar

N8'den kısa zamanlı Fourier dönüşümü (@def:uncp-stft), $\Delta(f)$ ve $\Delta(\hat f)$ yayılımları (@def:uncp-spread) ve Heisenberg eşitsizliği (@thm:uncp-heisenberg) gerekir. Plancherel teoremi (@thm:plch-plancherel) ve Hilbert dönüşümü (@def:plch-hilbert) de gerekir. N7'den tam ortonormal sistemler (@thm:hilb-parseval), Riesz-Fréchet teoremi (@thm:hilb-riesz-frechet) ve eşlenik operatörler (@def:sptr-hilbert-adjoint) gerekir. N6'dan Fubini teoremi (@thm:fub-fubini) gerekir. Sinyaller ve kayıtlar Bölüm 1'deki gibidir (@def:ltis-signal). Bölüm 3 ayrık dönüşümü, onun hızlı hesabını ve Hann penceresini (@def:fftp-window) verir.

N8'deki gibi $\hat f(\xi) = \int f(t) e^{-2\pi i t \xi} \, dt$ ve $\langle f, g \rangle = \int \overline{f} g$'dir; $\lVert \cdot \rVert$ ise $L^2$'nin ya da $\ell^2$'nin normudur. $f \in L^2(\mathbb{R})$ için $\hat f$, onun Fourier-Plancherel dönüşümüdür. $t$ değişkeni saniye cinsinden bir zaman, $\xi$ ise hertz cinsinden bir frekanstır.
