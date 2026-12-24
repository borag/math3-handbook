---
title: "Dallanmamış ve tam dallanan genişlemeler"
source: content/T5-local-fields/06-unramified-ramified/index.md
source_hash: "971665bb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Q}_2$'nin kaç kuadratik genişlemesi vardır? Bu soruyu kare sınıfları cevaplar: bunlardan sekiz tane vardır (@ex:lcdv-square-classes-two) ve $1$'in sınıfı dışında hepsi bir cisim verir. @fig:lunr-opening bu yedi cismi gösterir. Bunlardan biri ötekilerden farklıdır.

::: figure fig:lunr-opening {fig=t5-lunr-opening width=0.95}
$\mathbb{Q}_2$'nin yedi kuadratik $\mathbb{Q}_2(\sqrt d)$ genişlemesi. $d = 5$ için, $e = 1$ ve $f = 2$ ile, kalan sınıfı cismi $\mathbb{F}_2$'den $\mathbb{F}_4$'e büyür. Öteki altı $d$ için, $e = 2$ ve $f = 1$ ile, yeni bir $\frac12$ düzeyi ortaya çıkar. Her cismin altındaki sayı, tam sayılar halkasının bir üretecinin minimal polinomunun diskriminantının değerlemesidir.
:::

Bir genişleme iki yönde büyüyebilir: kalan sınıfı cisminde ya da değer grubunda. Bu bölüm iki saf durumu inceler. Yalnızca kalan sınıfı cismi büyüyorsa genişleme, kalan sınıfı cisimlerinin bir genişlemesinin bir kopyasıdır. Onun hakkında bilinecek başka bir şey yoktur. Yalnızca değer grubu büyüyorsa genişlemeyi bir Eisenstein polinomunun bir kökü üretir.

Bir yerel cismin her sonlu genişlemesi bu iki adımdan oluşur. Demek ki küçük bir dereceden bütün genişlemeleri listeleyebiliriz. Sonunda onlarla hesap yapıyoruz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir yerel cismin bütün dallanmamış genişlemelerini birim köklerle betimlemek ve Frobenius otomorfizmasının etkisini betimlemek;
- sonlu bir genişlemeyi dallanmamış bir adıma ve tam dallanan bir adıma ayırmak;
- bir Eisenstein polinomuyla bir yerel üreteci ve tam sayılar halkasını bulmak;
- uysal bir genişlemeyi bir yerel üretecin bir köküyle yazmak ve Galois grubunu hesaplamak;
- karakteristiği $0$ olan bir yerel cismin neden her dereceden yalnızca sonlu sayıda genişlemesi olduğunu söylemek ve bunları küçük durumlarda listelemek;
- $\mathbb{Q}_p$ üzerindeki birim kök cisimleri için $e$'yi, $f$'yi ve tam sayılar halkasını bulmak.

## Ön koşullar

Bölüm 3'ten çeşitli biçimleriyle Hensel lemması (@thm:lhen-factorization, @prop:lhen-newton, @prop:lhen-powers) ve birim kökler (@prop:lhen-roots-of-unity) gerekir. Bölüm 4'ten birimlerin filtrasyonu (@prop:lcdv-filtration) ve kare sınıfları (@cor:lcdv-square-classes) gerekir. Bölüm 5'ten tabanıyla birlikte $n = ef$ formülü (@thm:lext-ef), Newton çokgeni (@thm:lext-newton-polygon) ve yakın polinomlar (@prop:lext-near-polynomials) gerekir. A5'ten sonlu cisimler ve Galois teorisi gerekir.

Bu bölümde $K$; $v_K$ ayrık değerlemesi, $\mathcal{O}_K$ değerleme halkası, bir $\pi$ yerel üreteci ve $k$ kalan sınıfı cismi olan tam bir cisimdir. @cor:lext-conjugates sonucundaki mutlak değerle bir $\bar K$ cebirsel kapanışını sabit tutuyoruz. Aksini söylemedikçe $K$'nin bütün cebirsel genişlemeleri $\bar K$'nin alt cisimleridir. $v_K$'nin $\bar K$'ye genişlemesi için $v$ yazıyoruz. Demek ki $v(\pi) = 1$'dir ve sonlu bir $L$ genişlemesinin bir $\Pi$ yerel üreteci için $v(\Pi) = \frac1e$'dir. $L$'nin kalan sınıfı cismi $\ell$'dir.
