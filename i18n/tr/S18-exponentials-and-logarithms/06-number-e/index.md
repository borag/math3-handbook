---
title: e sayısı
source: content/S18-exponentials-and-logarithms/06-number-e/index.md
source_hash: "a33c6779"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir banka yılda $\%100$ faiz ödüyor. 1 lira yatırırsanız bir yıl sonra 2 liranız olur. Şimdi bankadan faizin yarısını altı ay sonra eklemesini isteyin, böylece bu yarı da faiz kazansın. $1.5^2 = 2.25$ elde edersiniz. Faizin yılda dört kez eklenmesini isteyin, sonra her ay, her gün, her saniye. Para sınırsız büyür mü?

::: figure fig:enum-opening {fig=s18-enum-opening width=1}
Yıllık $\%100$ faizle 1 lira. (a) Faiz $n$ kez eklendiğinde yıl sonundaki tutar, $n = 1, 2, 4, 12$ ve 365 için. (b) $n = 1, \dots, 40$ için $(n, (1 + \frac1n)^n)$ noktaları. Yükselirler ama $2.718\ldots$ yüksekliğindeki kesikli çizginin altında kalırlar.
:::

Cevap hayır. Tutarlar büyür ama gittikçe daha yavaş büyür ve $2.72$'yi hiç geçmez. Tek bir sayıya, $2.718\,281\,828\ldots$ sayısına, gittikçe yaklaşırlar ve bu sayının adı $e$'dir. Bu bölümde tutarların arttığını ve 3'ün altında kaldığını ispatlayacağız ve $e$'yi iki sayı dizisinin arasına sıkıştıracağız. Sonra $e$'yi her an eklenen faiz için kullanacağız ve $y = e^x$ fonksiyonunun grafiğini çizeceğiz. Bu grafik $y$ eksenini 1 eğimiyle keser ve bu, $e$'yi bütün analiz için doğal taban yapar.

::: note {for=teachers}
@sec:enum-more-often $(1 + \frac1n)^n$ ifadesini hesaplar ve Bölüm 1'deki Bernoulli eşitsizliğiyle bu ifadenin arttığını ispatlar. @sec:enum-limit $(1 + \frac1n)^{n+1}$ ifadesinin azaldığını ispatlar, $e$'yi iki dizinin arasına sıkıştırır ve $e$'yi Bölüm 3'teki gerçek sayıların tamlığıyla tanımlar. “Limit” sözcüğü yalnızca notlarda geçer. @sec:enum-continuous sürekli bileşik faiz için $P e^{rt}$ formülünü çıkarır. @sec:enum-natural-exp $e^x > 1 + x$ eşitsizliğini yalnızca $x = \pm\frac1k$ sayıları için ispatlar ($k$ pozitif bir doğal sayı; her gerçek sayı için ispat N1 Analiz'dedir) ve kirişlerin eğimlerini sıkıştırarak $y = e^x$ eğrisinin $(0, 1)$ noktasındaki eğiminin 1 olduğunu gösterir. @sec:enum-series $(1 + \frac1n)^n$ ifadesini sayarak açar ve $e$ için seriyi verir. @sec:enum-more-often içindeki “$1^{\text{büyük}} = 1$” tuzağı sınıfta tartışmaya değer.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. $(1 + \frac1n)^n$ ve $(1 + \frac1n)^{n+1}$ ifadelerini hesaplamak ve birinci dizinin arttığını, ikincinin azaldığını ispatlamak;
2. $e$ sayısının ne olduğunu açıklamak ve onu üç ondalık basamakla vermek;
3. faizin sürekli eklendiği bir tutarı, $P e^{rt}$ ile hesaplamak ve onu diğer bileşik faiz türleriyle karşılaştırmak;
4. $y = e^x$ grafiğini $y = 2^x$ ile $y = 3^x$ arasında çizmek ve $(0, 1)$ noktasındaki eğiminin neden 1 olduğunu açıklamak;
5. $e$'yi $1 + 1 + \frac{1}{2!} + \frac{1}{3!} + \dots$ serisinden birkaç ondalık basamakla hesaplamak.

## Başlamadan önce

S9, Bölüm 8'den [[compound-interest|bileşik faiz]] konusuna ihtiyacınız var. Bu kitabın Bölüm 1'inden [[growth-factor|büyüme çarpanı]] kavramına ve Bernoulli eşitsizliğine (@prop:dbl-bernoulli) ihtiyacınız var. Bölüm 3'ten [[real-exponent|gerçek sayı üslere]], sıralama kuralına (@prop:rexp-order-real) ve gerçek sayıların tamlığına (@rem:rexp-complete) ihtiyacınız var. S14'ten bir doğrunun eğimine ihtiyacınız var.
