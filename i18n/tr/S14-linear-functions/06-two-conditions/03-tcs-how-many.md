---
title: Tek çözüm, çözümsüz ya da sonsuz çoklukta çözüm
source: content/S14-linear-functions/06-two-conditions/03-tcs-how-many.md
source_hash: "92ed5bab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tuan'ın 20 parası var ve her hafta 5 biriktiriyor. Canan'ın 12 parası var ve o da her hafta 5 biriktiriyor. $x$ hafta sonra Tuan'ın parası $y = 5x + 20$, Canan'ın parası $y = 5x + 12$ olur. Paraları ne zaman eşit olur? Hiçbir zaman: Tuan her zaman 8 öndedir. $y = 5x + 20$, $y = 5x + 12$ sisteminin çözümü yoktur ve iki doğrusu paraleldir. Bu kısımda, iki birinci dereceden denklemden oluşan bir sistemin ya tam olarak bir çözümü olduğunu, ya hiç çözümü olmadığını, ya da sonsuz çoklukta çözümü olduğunu ispatlıyoruz ve bu üç durumu denklemlere bakarak ayırt ediyoruz.

## Üç durum

@fig:tcs-three-cases, bir düzlemdeki iki doğrunun durabileceği üç biçimi gösteriyor. Doğrular tek bir noktada kesişebilir. Paralel olabilir ve ortak noktaları olmaz. Ya da iki denklem aynı doğruyu verebilir, o zaman doğrunun her noktası ortaktır.

::: figure fig:tcs-three-cases {fig=s14-tcs-three-cases width=0.95}
Üç sistem. Solda: $y = x + 1$ ve $y = -x + 3$ doğruları $(1, 2)$ noktasında kesişir, tek çözüm vardır. Ortada: $y = \tfrac{1}{2}x + 2$ ve $y = \tfrac{1}{2}x - 1$ paraleldir, çözüm yoktur. Sağda: $x + 2y = 2$ ve $2x + 4y = 4$ aynı doğruyu verir, sonsuz çoklukta çözüm vardır.
:::

::: theorem thm:tcs-how-many (Çözüm sayısı)
$y = m_1 x + b_1$, $y = m_2 x + b_2$ sistemini düşünün.

1. $m_1 \neq m_2$ ise sistemin tam olarak bir çözümü vardır. Bu çözümün birinci koordinatı $x = \frac{b_2 - b_1}{m_1 - m_2}$ olur.
2. $m_1 = m_2$ ve $b_1 \neq b_2$ ise sistemin çözümü yoktur.
3. $m_1 = m_2$ ve $b_1 = b_2$ ise $y = m_1 x + b_1$ doğrusunun her noktası bir çözümdür, yani sistemin sonsuz çoklukta çözümü vardır.
:::

::: proof
$(x, y)$ ikilisinin bir çözüm olması için gerek ve yeter koşul, $y = m_1 x + b_1$ ve $m_1 x + b_1 = m_2 x + b_2$ olmasıdır. İkinci koşul şudur:
$$(m_1 - m_2)x = b_2 - b_1.$$

Durum 1. $m_1 \neq m_2$ ise bu denklemin tam olarak bir çözümü vardır: $x = \frac{b_2 - b_1}{m_1 - m_2}$. Birinci koşul bu $x$ için tam olarak bir $y$ verir. Demek ki sistemin tam olarak bir çözümü vardır.

Durum 2. $m_1 = m_2$ ve $b_1 \neq b_2$ ise denklem $0 \times x = b_2 - b_1$ olur. Sol taraf her $x$ için 0'dır, sağ taraf ise 0 değildir. Hiçbir $x$ sağlamaz, bu yüzden sistemin çözümü yoktur.

Durum 3. $m_1 = m_2$ ve $b_1 = b_2$ ise iki denklem aynıdır ve denklem $0 \times x = 0$ olur. Bu, her $x$ için doğrudur. Her $x$ sayısı $(x, m_1 x + b_1)$ çözümünü verir ve farklı $x$ sayıları farklı ikililer verir. Bu yüzden sonsuz çoklukta çözüm vardır.
:::

Düşey doğrular da aynı resme uyar. $x = k$ düşey doğrusu ile $y = mx + b$ doğrusu tam olarak bir noktada, $(k, mk + b)$ noktasında kesişir. $x = k_1$ ve $x = k_2$ düşey doğrularının ortak noktası, $k_1 \neq k_2$ iken yoktur. $k_1 = k_2$ iken ise aynı doğrudurlar.

## Hiçbir zaman tam iki çözüm yok

Teorem, iki birinci dereceden denklemden oluşan bir sistemin tam olarak iki ya da tam olarak üç çözümü olmasına yer bırakmaz. Bunu Bölüm 4'ten de doğrudan görebiliriz.

::: proposition prop:tcs-two-solutions (İki çözüm sonsuz çoklukta çözüm verir)
$x$ ve $y$ cinsinden iki birinci dereceden denklemden oluşan bir sistemin iki farklı çözümü olsun. O zaman iki denklemin grafiği de aynı doğrudur ve sistemin sonsuz çoklukta çözümü vardır.
:::

::: proof
$A$ ve $B$ iki farklı çözüm olsun ve bunları nokta olarak düşünelim. @prop:tcs-meet gereğince iki nokta da hem birinci doğru üzerindedir hem ikinci doğru üzerindedir. Bölüm 4'e göre iki farklı noktadan tam olarak bir doğru geçer. Demek ki iki doğru aynı doğrudur. Yine @prop:tcs-meet gereğince bu doğrunun her noktası bir çözümdür ve bir doğrunun sonsuz çoklukta noktası vardır.
:::

S15'te bir doğru bir parabolü keser ve o sistemin tam olarak iki çözümü olabilir. Önerme, iki doğru için bunun hiç olmadığını söyler.

## Çözümleri saymak

Bir sistemin çözümlerini saymak için iki denklemi eğim-kesişim biçiminde yazın, sonra eğimleri ve kesişimleri karşılaştırın.

::: example ex:tcs-count (Kaç çözüm var?)
$2x + y = 3$ denkleminin $4x + 2y = 6$, $4x + 2y = 10$ ve $x - y = 3$ denklemlerinin her biriyle oluşturduğu sistemin çözümlerini sayın.

Adım 1. $2x + y = 3$ denklemini $y = -2x + 3$ biçiminde yazın.

Adım 2. $4x + 2y = 6$ denklemi $2y = -4x + 6$ verir, yani $y = -2x + 3$. Eğim ve kesişim aynıdır, bu yüzden sistemin sonsuz çoklukta çözümü vardır, doğrunun her noktası bir çözümdür.

Adım 3. $4x + 2y = 10$ denklemi $y = -2x + 5$ verir. Eğim aynıdır ($-2$), ama 3 ve 5 kesişimleri farklıdır. Doğrular paraleldir ve sistemin çözümü yoktur.

Adım 4. $x - y = 3$ denklemi $y = x - 3$ verir. $-2$ ve 1 eğimleri farklıdır, bu yüzden sistemin tam olarak bir çözümü vardır. $-2x + 3 = x - 3$ denkleminden $3x = 6$ bulunur, yani $x = 2$ ve $y = -1$. Kontrol edin: $2 \times 2 + (-1) = 3$ ve $2 - (-1) = 3$.
:::

Adım 2'de $4x + 2y = 6$ denklemi, $2x + y = 3$ denkleminin iki tarafının da ikiyle çarpılmış hâlidir. Böyle bir ikinci denklem aynı doğruyu verir ve yeni bir şey söylemez. Adım 3'te sol taraflar ikiyle çarpılmış, sağ taraflar çarpılmamıştır, bu yüzden iki bilgi birbiriyle çelişir.

::: example ex:tcs-not-none (Örnek olmayan bir durum: her kural çifti çelişmez)
$y = 2x + 1$ ve $y = 2x + 1$ denklemlerinin eğimi aynıdır ama bu sistem, çözümün olmadığı durum değildir. Kesişimleri de eşittir, bu yüzden iki denklem tek bir doğru verir ve doğrunun her noktası bir çözümdür. Eğimlerin eşit olması yalnızca doğruların tek bir noktada kesişmediğini söyler.
:::

::: pitfall pit:tcs-same-slope (Eğim aynı, o hâlde çözüm yok mu?)
Mai, $x + 2y = 2$, $2x + 4y = 4$ sisteminin iki denkleminde de $-\tfrac{1}{2}$ eğimini görüyor ve “çözüm yok” yazıyor. Oysa iki denklem de kesişimi aynı olan $y = -\tfrac{1}{2}x + 1$ doğrusunu verir. Sistemin sonsuz çoklukta çözümü vardır. Eğimler eşit çıkınca her zaman kesişimleri de karşılaştırın.
:::

::: check chk:tcs-how-many
1. $y = 3x + 1$, $y = 3x - 2$ sisteminin kaç çözümü vardır?
2. $x - 2y = 4$, $-2x + 4y = -8$ sisteminin kaç çözümü vardır?
3. $y = 4x$, $y = -x + 5$ sisteminin kaç çözümü vardır? Çözümleri bulun.
4. $b$ hangi sayı olduğunda $y = 2x + b$, $6x - 3y = 9$ sisteminin sonsuz çoklukta çözümü vardır? $b$'nin diğer değerleri için kaç çözümü vardır?
:::
