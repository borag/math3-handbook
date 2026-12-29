---
title: Volterra denklemleri ve rezolvent çekirdekleri
source: content/N24-integral-equations/01-volterra-equations/index.md
source_hash: "732a6197"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir lamba gece gündüz yanar ve her ampul, bozulduğu anda değiştirilir. Bir ampulün ömrü rastgeledir. @fig:volt-lamps, ömrün $f$ yoğunluğunu ve ampullerin değiştirilme hızı olan $h$'yi gösterir. Ortalama ömür 2 zaman birimidir ve hız bir yarım değerine yerleşir. İspat bu bölümün sonundadır.

::: figure fig:volt-lamps {fig=n24-volt-lamps width=0.72}
Bir ampulün ortalaması 2 olan ömrünün $f(t) = t e^{-t}$ yoğunluğu ve $t$ anındaki $h(t)$ değiştirme hızı. Noktalar, @sec:volt-opening kısmındaki tablonun değerleridir. Kesikli doğrunun yüksekliği $\frac12$'dir.
:::

$h$ fonksiyonu, kendisinin 0'dan $t$'ye bir integralin altında yer aldığı bir denklemi çözer. Demek ki $h(t)$ yalnızca geçmişe bağlıdır. Böyle denklemler Vito Volterra'nın adını taşır. Bölümün ilk yarısı, çekirdeği sürekli olan ikinci tür doğrusal bir Volterra denkleminin tam olarak bir sürekli çözümü olduğunu gösterir. Yeni bir çekirdek, yani rezolvent çekirdeği, bu çözümü her sağ taraf için verir.

İkinci yarı, büyük $t$ için ne olduğunu sorar. Çekirdek yalnızca zamanların farkına bağlıysa, rezolvent çekirdeğinin integralinin sonlu olup olmadığına Laplace dönüşümü karar verir. R. Paley ile N. Wiener'in bu teoremi, 0'a yakınsayan ve ortalaması sonlu olan her sınırlı yoğunluk için $h$'nin limitini verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- başlangıç değerleri verilmiş doğrusal bir diferansiyel denklemi ikinci tür bir Volterra denklemi olarak yazmak;
- rezolvent çekirdeğini yinelenmiş çekirdeklerden bulmak ve onu denklemi çözmek için kullanmak;
- çekirdeğinin $(t - s)^{\beta - 1}$ gibi zayıf bir tekilliği olan bir denklemi çözmek ve Mittag-Leffler fonksiyonunu hesaplamak;
- bir integral eşitsizliğini sağlayan bir fonksiyonu sınırlamak ve çözümün verilerle nasıl değiştiğini söylemek;
- birinci tür bir denklemi ikinci tür bir denkleme dönüştürmek ve bunun ne zaman başarısız olduğunu söylemek;
- bir evrişim çekirdeğinin rezolventinin integralinin sonlu olup olmadığına $1 - \hat a$'nın sıfırlarından karar vermek;
- yoğunluğu ve sonlu bir ortalaması olan bir ömür için yenileme teoremini ispatlamak.

## Ön koşullar

N3'ten Neumann serisi (@prop:cmap-neumann) ve bir alıştırma için Banach sabit nokta teoremi (@thm:cmap-banach) gerekir. N6'dan Tonelli ve Fubini teoremleri (@thm:fub-tonelli, @thm:fub-fubini), baskın yakınsaklık (@thm:mct-dominated) ve evrişimler (@prop:fub-convolution-l1) gerekir. Basamak fonksiyonları $L^1$'de yoğundur ve öteleme orada süreklidir (@thm:lsp-dense, @prop:lsp-translation). @sec:volt-first-kind kısmı mutlak sürekli fonksiyonları kullanır (@def:ldiff-absolutely-continuous, @thm:ldiff-ftc).

@sec:volt-weak kısmı N5'in gama ve beta fonksiyonlarını kullanır (@prop:gz-beta-gamma). @sec:volt-paley-wiener kısmı N7'den Banach cebirlerini (@lem:gelf-character-norm, @prop:gelf-maximal), N5'ten Morera teoremini (@thm:cif-morera) ve argüman ilkesini (@thm:argp-argument-principle) kullanır. @sec:volt-renewal kısmı N8'den bir olguya ihtiyaç duyar: integrallenebilir bir fonksiyonu Fourier dönüşümü belirler (@cor:ftr-injective). İki alıştırma özdeşlik teoremini (@thm:cif-identity) ve düzgün sınırlılık ilkesini (@thm:baire-uniform-boundedness) kullanır.

Metin “gerçek” demiyorsa fonksiyonların değerleri karmaşıktır. İntegraller Lebesgue integralleridir ve $L^1$'deki, hemen her yerde eşit olan fonksiyonlar aynı sayılır. N6'nın gerçek fonksiyonlar için teoremleri gerçek kısma ve sanal kısma uygulanır. Bu bölümde başlangıç sayfalarındaki $\lambda$ çarpanı çekirdeğe aittir.
