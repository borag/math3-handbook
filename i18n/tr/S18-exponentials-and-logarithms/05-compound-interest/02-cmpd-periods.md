---
title: "Yılda birden çok kez faiz"
source: content/S18-exponentials-and-logarithms/05-compound-interest/02-cmpd-periods.md
source_hash: "dcc15271"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açılıştaki B bankası faizini her ay ekler. Birçok banka bunu yapar, bazıları da faizi üç ayda bir ya da her gün ekler. Faiz oranı yine yıllık verilir, ama banka onu eşit parçalara böler. Bu kısımda herhangi bir parça sayısı için tutarı buluyoruz ve her parça yeniden eşit parçalara bölününce tutarın arttığını ispatlıyoruz.

## Faiz dönemi

::: definition def:cmpd-period (Faiz dönemi)
Banka bir hesaba yılda $n$ kez, eşit aralıklarla faiz ekler. Her aralık bir **faiz dönemi**dir. Yıllık oran $r$ ise bir dönemin oranı $\frac{r}{n}$ olur.
:::

Yani yıllık $\%12$ oran, aylık eklenirse $n = 12$ olur ve her ay $\frac{0.12}{12} = 0.01$, yani $\%1$ öder. Üç ayda bir eklenirse $n = 4$ olur ve her üç ayda $\%3$ öder. Bu türden bir teklifin yıllık oranı $r$, nominal orandır: bankanın söylediği orandır.

::: proposition prop:cmpd-periods (Yılda $n$ kez faiz)
Bir $P$ anaparası yıllık $r$ oranıyla faiz getirir ve faiz yılda $n$ kez anaparaya eklenir. $nt$ bir doğal sayı olmak üzere $t$ yıl sonra tutar şudur:
$$ A = P\left(1 + \frac{r}{n}\right)^{nt}. $$
:::

::: proof
Her dönem tutarı $1 + \frac{r}{n}$ ile çarpar, yani tutar her dönemde bu çarpanla bir adım büyür. $t$ yılda $nt$ dönem vardır ve @prop:dbl-formula önermesi tutarı $P\left(1 + \frac{r}{n}\right)^{nt}$ olarak verir.
:::

::: example ex:cmpd-quarterly
Kim, bankaya 3 yıllığına 5000 lira yatırıyor. Yıllık faiz oranı $\%4$ ve faiz üç ayda bir ekleniyor. Sonunda ne kadar parası olur?

Burada $n = 4$ olduğundan her üç ayda $\frac{0.04}{4} = 0.01$ oranında faiz eklenir. 3 yılda 12 dönem vardır. Tutar $5000 \cdot 1.01^{12} \approx 5634.13$ lira olur. Faiz yılda bir kez eklenseydi $5000 \cdot 1.04^3 = 5624.32$ lira olurdu.
:::

@fig:cmpd-steps, 1000 liranın yıllık $\%12$ faizle iki yıl boyunca tutarını gösteriyor; faiz yılda bir, üç ayda bir ve ayda bir ekleniyor. İki dönem arasında tutar değişmez, bu yüzden her grafik bir merdivendir.

::: figure fig:cmpd-steps {fig=s18-cmpd-steps width=0.9}
1000 lira, yıllık $\%12$ faizle 2 yıl. Yıllık merdivenin 2 basamağı vardır ve 1254.40'ta biter. Üç aylık merdivenin 8 basamağı vardır ve 1266.77'de biter. Aylık merdivenin 24 küçük basamağı vardır ve 1269.73'te biter. Düşey eksen 0'dan başlamaz.
:::

::: pitfall pit:cmpd-rate-per-period (Dönem başına oran)
Eren, 1000 lirayı yıllık $\%6$ faizle, faiz aylık eklenmek üzere yatırıyor ve bir yıl sonra $1000 \cdot 1.06^{12} \approx 2012.20$ lira buluyor. Her ay için yıllık oranı kullanmış. Aylık oran $\frac{0.06}{12} = 0.005$ ve tutar $1000 \cdot 1.005^{12} \approx 1061.68$ lira olur. Cevabınızın mantıklı olup olmadığını kontrol edin: 1000'in $\%6$'sı 60'tır, bu yüzden bir yıl sonraki tutar 1060'a yakın olmalıdır.
:::

## Dönem sayısı arttıkça kazanç artar

Tablo, 1000 liranın yıllık $\%12$ faizle bir yıl sonraki tutarını $n$'nin çeşitli değerleri için gösteriyor. Tutarlar $n$ ile birlikte artar, ama gitgide daha yavaş.

| $n$ | 1 | 2 | 4 | 12 | 52 | 365 |
|---|---|---|---|---|---|---|
| tutar | 1120.00 | 1123.60 | 1125.51 | 1126.83 | 1127.34 | 1127.47 |

Kısa dönem neden daha çok öder? Oranı $s$ olan bir dönemi, her birinin oranı $\frac{s}{2}$ olan iki eşit döneme bölün. Bir dönem $1 + s$ çarpanını verir. İki kısa dönem ise şu çarpanı verir:
$$ \left(1 + \frac{s}{2}\right)^2 = 1 + s + \frac{s^2}{4}. $$
Fazladan gelen $\frac{s^2}{4}$ terimi, ikinci kısa dönemin birinci kısa dönemin faizi üzerinden kazandığı faizdir. @fig:cmpd-split bunu köşedeki küçük kare olarak gösteriyor.

::: figure fig:cmpd-split {fig=s18-cmpd-split width=0.6}
İki eşit döneme bölünen bir dönem için kenarı $1 + \frac{s}{2}$ olan bir kare. Alanı $\left(1 + \frac{s}{2}\right)^2$, iki kısa dönemin çarpanıdır. Bu alan, 1 karesinden, alanı $\frac{s}{2}$ olan iki şeritten ve dönemin içindeki faizin faizi olan $\frac{s^2}{4}$ küçük karesinden oluşur.
:::

Bernoulli eşitsizliği bu resmi her bölme için bir ispata dönüştürür.

::: proposition prop:cmpd-split (Kısa dönemler daha çok öder)
$r > 0$ olsun ve $n$ ile $k$, $n \ge 1$ ve $k \ge 2$ olan doğal sayılar olsun. O zaman şu eşitsizlik geçerlidir:
$$ \left(1 + \frac{r}{kn}\right)^{kn} > \left(1 + \frac{r}{n}\right)^{n}. $$
Yani her dönem $k$ eşit döneme bölünürse bir yıl sonraki tutar büyür.
:::

::: proof
$s = \frac{r}{kn} > 0$ olsun. @prop:cmpd-beats-simple önermesini $t = k \ge 2$ ile uygularsak $(1 + s)^k > 1 + ks = 1 + \frac{r}{n}$ olur. İki taraf da pozitiftir, bu yüzden $n$. kuvvetlerini alırsak sıralama korunur (@prop:rtx-power-order):
$$ \left(1 + \frac{r}{kn}\right)^{kn} = \left((1 + s)^k\right)^n > \left(1 + \frac{r}{n}\right)^n. $$
:::

Demek ki aylık faiz üç aylık faizden ($k = 3$), üç aylık faiz de yıllık faizden ($k = 4$) daha çok öder. $n = 365$ ile günlük faiz yıllık faizden daha çok öder, ama 365, 12'nin katı olmadığı için önerme onu aylık faizle karşılaştırmaz. @exr:cmpd-not-multiple alıştırması orada da sıralamanın geçerli kaldığını gösterir.

@fig:cmpd-often, bir yıl sonraki tutarı $n$'ye göre çiziyor. Noktalar yükselir, ama 1128'in altında kalıyor gibi görünür. Bir tavanda mı duruyorlar, yoksa banka faizi her saat, her saniye ya da daha sık eklerse sonsuza kadar mı büyüyorlar? Bu soruya bölümün sonunda döneceğiz.

::: figure fig:cmpd-often {fig=s18-cmpd-often width=0.85}
1000 liranın yıllık $\%12$ faizle bir yıl sonraki tutarı; faiz yılda $n$ kez eklenir, $n = 1, 2, 3, \dots, 24$ ve $n = 52$, $n = 365$ için. Noktalar gitgide daha yavaş yükselir. Kesikli çizgi 1127.50 düzeyindedir. Düşey eksen 0'dan başlamaz; yatay eksen 24 ile 52 ve 52 ile 365 arasında kesilmiştir.
:::

::: check chk:cmpd-periods
1. 8000 liranın yıllık $\%6$ faizle, faiz aylık eklenmek üzere 2 yıl sonraki tutarını bulun.
2. Bir hesap yıllık $\%5$ öder ve faiz altı ayda bir eklenir. Bir dönemin oranı kaçtır ve 4 yılda kaç dönem vardır?
3. $1.02^{6}$ ile $1.01^{12}$ sayılarından hangisi büyüktür? @prop:cmpd-split önermesiyle cevaplayın, sonra hesap makinesiyle kontrol edin.
4. Oran küçükken bölmeden gelen kazancın neden küçük olduğunu fazladan gelen $\frac{s^2}{4}$ terimiyle açıklayın.
:::
