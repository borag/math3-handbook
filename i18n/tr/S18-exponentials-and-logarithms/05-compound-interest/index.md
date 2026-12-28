---
title: "Kendi kendine büyüyen para: bileşik faiz"
source: content/S18-exponentials-and-logarithms/05-compound-interest/index.md
source_hash: "7e9e3698"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki banka 1000 liralık birikiminizi istiyor. A bankası yılda $\%12$ ödüyor ve faizi yıl sonunda ekliyor. B bankası ayda $\%1$ ödüyor ve faizi her ayın sonunda ekliyor. On iki kez $\%1$, $\%12$ eder; bu yüzden iki teklif aynı görünüyor. Gerçekten aynı mı? Bir yıl sonunda hangi banka size daha çok verir ve ne kadar fazla verir?

::: figure fig:cmpd-opening {fig=s18-cmpd-opening width=1}
1000 lira için bir yıl boyunca iki teklif. (a) A bankası yıl sonunda 120 lira ekler. B bankası her ayın sonunda $\%1$ ekler, bu yüzden tutarı büyüyen 12 küçük adımla yükselir. (b) Bir yılın faizi: A bankasında 120, B bankasında 126.83 lira. (a) resminde düşey eksen 0'dan başlamaz.
:::

B bankası 6.83 lira fazla verir. Her ay, önceki ayların faizine de $\%1$ öder, bu yüzden parası kendi kendine daha sık büyür. Bu fikirle S9'da, faizin yılda bir kez eklendiği bileşik faiz olarak tanışmıştınız. Bu bölümde faizi daha sık ekleyeceğiz, farklı kuralları olan teklifleri karşılaştıracağız ve düzenli olarak para yatırarak birikim yapacağız ve kredi taksitlerini hesaplayacağız. Çarpanı 1'den küçük olan aynı kural, her yıl değer kaybeden bir arabayı anlatır.

::: note {for=teachers}
@sec:cmpd-yearly, S9'daki bileşik faizi hatırlatır ve onu bir çarpanla büyüme olarak yazar; bugünkü değerleri ve faiz oranlarını köklerle bulur. @sec:cmpd-periods faizi yılda $n$ kez ekler ve Bernoulli eşitsizliğiyle, her dönem $k$ eşit döneme bölününce tutarın arttığını ispatlar. @sec:cmpd-effective yıllık efektif faiz oranını tanımlar ve onu teklifleri karşılaştırmak için kullanır. @sec:cmpd-saving, $1 + m + \dots + m^{n-1} = \frac{m^n - 1}{m - 1}$ toplamını ispatlar ve onu birikim planları ve krediler için kullanır. @sec:cmpd-depreciation, azalma çarpanını değer kaybına ve enflasyona uygular ve Bölüm 6'nın cevapladığı bir soruyla biter. Bu bölümdeki tutarlar lira cinsindendir. Hesap kolay olsun diye küçük tutarlar ve düşük faiz oranları seçtik; gerçek fiyatlar ve oranlar daha yüksektir. Yuvarlama genellikle hesabın sonunda, iki ondalık basamağa yapılır; taksitler ise önce kuruşa yuvarlanır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. faizin yılda bir kez ya da yılda $n$ kez eklendiği durumda $t$ yıl sonraki tutarı hesaplamak;
2. gelecekteki bir tutarın bugünkü değerini ve bir tutarı başka bir tutara dönüştüren faiz oranını bulmak;
3. bir teklifin yıllık efektif faiz oranını hesaplamak ve teklifleri bununla karşılaştırmak;
4. her dönem eşit tutar yatırılan bir birikim planının değerini ve bir kredinin eşit taksidini bulmak;
5. değer kaybını ve enflasyonu bir azalma çarpanıyla anlatmak.

## Başlamadan önce

S9, Bölüm 8'den [[simple-interest|basit faiz]] ve [[compound-interest|bileşik faiz]] kavramlarına ihtiyacınız var. Bölüm 1'den [[growth-factor|büyüme çarpanı]] ve [[decay-factor|azalma çarpanı]] kavramlarına, ikiye katlanma toplamına (@prop:dbl-sum) ve Bernoulli eşitsizliğine (@prop:dbl-bernoulli) ihtiyacınız var. Bölüm 2 ve 3'ten, $2^{1/10}$ gibi, [[rational-exponent|rasyonel üslü]] ve [[real-exponent|gerçek sayı üslü]] kuvvetlere ihtiyacınız var.
