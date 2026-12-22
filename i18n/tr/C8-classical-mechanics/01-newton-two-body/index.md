---
title: "Newton denklemleri ve iki cisim problemi"
source: content/C8-classical-mechanics/01-newton-two-body/index.md
source_hash: "0dac769f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gezegenler neden bir odağında Güneş'in bulunduğu elipsler üzerinde hareket eder? Bir cismi, onu $1/r^2$ kuvvetiyle çeken bir merkezden $1$ uzaklığında harekete başlatın ve $1.2$ hızıyla yana doğru itin. Bir bilgisayar hareketi adım adım izler ve adımlar, @fig:nwtn-opening içindeki resimde görüldüğü gibi, bir elips üzerine düşer. Bu bölüm, öyle olmak zorunda olduklarını ispatlar.

::: figure fig:nwtn-opening {fig=c8-nwtn-opening width=0.8}
Bölüm boyunca izlenen örnek yörünge. Bir birim kütle, $-\mathbf{x}/\lvert \mathbf{x} \rvert^3$ alanında, $\mathbf{x}_0 = (1, 0)$'dan $\mathbf{v}_0 = (0, 1.2)$ hız vektörüyle başlar. Noktalar, Runge-Kutta yönteminin adımlarıdır. Eğri, $F$ odağı merkezde olan $r = 1.44/(1 + 0.44 \cos\theta)$ elipsidir. Noktalar $10^{-6}$ duyarlıkla onun üzerindedir.
:::

Newton denklemleri ikinci mertebeden bir diferansiyel denklem sistemidir ve N4 her başlangıç durumu için biricik bir hareket verir. Merkezî bir alanda açısal momentum hareketi bir düzlemde tutar, enerji de onu bir serbestlik derecesine indirger. İki cisim, sabit bir merkez etrafındaki tek bir cisim gibi hareket eder. $1/r^2$ kuvveti için Runge-Lenz vektörü yörüngeyi hiç integral almadan verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- eylemsiz referans çerçevelerini ve Galilei grubunu betimlemek ve Galilei değişmezliğinin kuvvet yasasını nelere zorladığını söylemek;
- bir noktalar sistemi için Newton denklemlerini yazmak ve doğrusal momentumun, açısal momentumun ve toplam enerjinin korunumunu ispatlamak;
- bir serbestlik dereceli bir hareketin, örneğin sarkacınkinin, periyodunu bulmak;
- merkezî bir alandaki bir hareketi düzleme ve etkin potansiyelle bir serbestlik derecesine indirgemek;
- iki cisim problemini indirgenmiş kütleyle merkezî bir probleme indirgemek;
- Kepler problemini Binet denklemiyle ve Runge-Lenz vektörüyle çözmek ve Kepler'in üç yasasını ispatlamak;
- bir konumdan ve bir hız vektöründen bir yörüngenin elemanlarını, Kepler denkleminden de verilen bir andaki konumu hesaplamak.

## Ön koşullar

N4'ten Picard-Lindelöf teoremi (@thm:exu-picard-lindelof), bir otonom sistemin akışı (@def:exu-flow) ve [[first-integral|ilk integraller]] (@def:exu-first-integral) gerekir. @alg:foe-rk4 yöntemi de gerekir. N4, Bölüm 11'den düzlemdeki korunumlu sistemler (@def:phpl-conservative), enerji integrali (@thm:phpl-energy) ve kapalı bir yörüngenin periyodu (@prop:phpl-period) gerekir. N2'den [[centre-of-mass|kütle merkezi]] (@def:centre-of-mass) ve [[conservative-field|korunumlu alanlar]] (@def:conservative-field, @thm:conservative-iff-path-independent) gerekir. A1'den [[cross-product|vektörel çarpım]] ve kuralları (@def:cross-product, @prop:cross-rules) gerekir. S24'ten [[eccentricity|dış merkezlik]] ve bir koniğin kutupsal denklemi (@thm:fdx-eccentricity, @thm:plr-conic) gerekir.
