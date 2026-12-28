---
title: "Kuvvetlere karşı yarış"
source: content/S18-exponentials-and-logarithms/04-exponential-functions/05-expf-vs-powers.md
source_hash: "69799b01"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açılış resmi $y = 2^x$ ve $y = x^2$ eğrilerinin üç kez kesiştiğini gösterdi. $x = 2$ ile $x = 4$ arasında parabol daha yukarıdadır: $3^2 = 9$, $2^3 = 8$'den büyüktür. $x = 4$'ten sonra üstel fonksiyon öne geçer. Parabol onu bir daha yakalar mı? Bu kısımda, $x \ge 5$ için yakalayamayacağını ve tabanı 1'den büyük her üstel fonksiyonun, sonunda $x$'in her kuvvetini geride bıraktığını ispatlayacağız.

## İkiye katlanma kareyi geçer

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 10 | 20 |
|---|---|---|---|---|---|---|---|---|---|---|
| $n^2$ | 1 | 4 | 9 | 16 | 25 | 36 | 49 | 64 | 100 | 400 |
| $2^n$ | 2 | 4 | 8 | 16 | 32 | 64 | 128 | 256 | 1024 | 1 048 576 |

Tablo, $n = 5$'ten itibaren $2^n > n^2$ olduğunu düşündürür. Bir tabloyla her $n$ değerini kontrol edemeyiz. Ama Bernoulli eşitsizliğinin ispatındaki merdiven yöntemi, yani tümevarım, her $n$ için geçerli bir ispat verir.

::: proposition prop:expf-square (İkiye katlanma kareyi geçer)
$n \ge 5$ olan her $n$ doğal sayısı için $2^n > n^2$ olur.
:::

::: proof
İlk basamak: $2^5 = 32 > 25 = 5^2$. Bir basamaktan sonrakine geçiş: $n \ge 5$ ve $2^n > n^2$ olsun. O zaman şu eşitsizlik geçerlidir:
$$ 2^{n+1} = 2 \cdot 2^n > 2n^2 = n^2 + n^2 \ge n^2 + 5n > n^2 + 2n + 1 = (n + 1)^2, $$
çünkü $n \ge 5$ için $n^2 \ge 5n$ ve $5n > 2n + 1$ olur. Böylece eşitsizlik her basamaktan sonrakine çıkar ve her $n \ge 5$ için geçerlidir. @fig:expf-ladder ilk basamakları gösterir.
:::

::: figure fig:expf-ladder {fig=s18-expf-ladder width=0.8}
$n = 1$ ile $8$ arasında $n^2$ (açık renkli sütunlar) ve $2^n$ (koyu renkli sütunlar) değerleri. Sütunlar $n = 2$ ve $n = 4$'te eşittir, $n = 3$'te kare öndedir. $n = 5$'ten itibaren koyu sütun daha yüksektir ve aradaki fark her adımda büyür.
:::

Bu önerme doğal sayılar hakkındadır. Ardışık iki doğal sayının arasındaki $x$ değerleri için başka bir fikir gerekir, çünkü orada basamak basamak ilerleyemeyiz.

::: proposition prop:expf-square-real (İkiye katlanma gerçek sayılarda da kareyi geçer)
$x \ge 5$ olan her $x$ gerçek sayısı için $2^x > x^2$ olur.
:::

::: proof
Önce $x \ge 6$ olsun ve $n$, $n \le x < n + 1$ koşulunu sağlayan doğal sayı olsun. $n \ge 6$ için $2^n > (n + 1)^2$ olduğunu bir merdivenle gösteririz. İlk basamak $2^6 = 64 > 49$'dur. $2^n > (n + 1)^2$ ise $2^{n + 1} > 2(n + 1)^2$ olur ve $2(n + 1)^2 - (n + 2)^2 = n^2 - 2 > 0$ olur. Böylece sıralama kuralına göre $2^x \ge 2^n > (n + 1)^2 > x^2$ olur.

$5 \le x < 6$ için aralığı tam ortasından 2'ye bölün. $5 \le x \le 5.5$ için $2^x \ge 2^5 = 32 > 30.25 = 5.5^2 \ge x^2$ elde ederiz. $5.5 \le x < 6$ için $2^x \ge 2^{5.5} = 32\sqrt{2} > 45 > 36 > x^2$ elde ederiz.
:::

Aynı yöntem $4.75 \le x \le 5$ için de eşitsizliği ispatlar. Ama $x = 4$ yakınında iki eğri o kadar yaklaşır ki N1 Analiz'in araçlarına ihtiyacımız olur. @fig:expf-race içindeki grafikler sonucu gösterir: 4'teki kesişimden sonra iki eğri bir daha kesişmez.

::: figure fig:expf-race {fig=s18-expf-race width=0.9}
Yarış. (a) $-2 \le x \le 6$ için $y = 2^x$ ve $y = x^2$; kesişimler yaklaşık $-0.767$'de, 2'de ve 4'tedir. (b) $y = x^3$ de eklenmiş olarak $x = 12$'ye kadar yarış. Küp, yaklaşık $x = 1.37$'den yaklaşık $x = 9.94$'e kadar öndedir; sonra $2^x$ öne geçer ve hep önde kalır.
:::

## Her taban, her kuvvet

Tabanı $1.1$ gibi 1'e yakın olan bir üstel fonksiyon yavaş büyür. $x = 10$'da $1.1^{10} \approx 2.59$ değeri $10^2 = 100$'ün çok altındadır. Yine de üstel fonksiyon sonunda kazanır.

::: theorem thm:expf-beats-powers (Üstel büyüme her kuvveti geçer)
$b > 1$ olsun ve $k \ge 1$ bir doğal sayı olsun. O zaman yeterince büyük her $n$ doğal sayısı için $b^n > n^k$ olur.
:::

::: proof
$c = b^{1/k}$ olsun. O zaman @thm:expf-shape gereği $c > 1$ olur. @prop:dbl-wins gereği $c$ çarpanıyla büyüme, sabit bir miktarla büyümeyi geçer: her $n \ge N$ için $c^n > n$ olan bir $N$ doğal sayısı vardır. İki taraf da pozitiftir, bu yüzden $k$. kuvvetini almak sıralamayı korur (@prop:rexp-base-order). Böylece her $n \ge N$ için $b^n = \left(c^n\right)^k > n^k$ olur.
:::

Aynı şey yeterince büyük gerçek $x$ sayıları için de doğrudur. Teoremi $k + 1$ kuvvetiyle kullanalım ve $n \ge 2^k$ alalım: $b^n > n^{k+1} = n \cdot n^k \ge (2n)^k \ge (n + 1)^k$. $n \le x < n + 1$ ise $b^x \ge b^n > (n + 1)^k > x^k$ olur. İspat, @prop:dbl-wins önermesinden $N$ için bir sınır verir. $b = 1.1$ ve $k = 2$ için bu büyük bir sayıdır ve gerçek kesişim daha erken gelir: $1.1^x$ yaklaşık $x = 95.7$'de $x^2$'yi geçer. @fig:expf-slow bu yarışı gösterir. Uzun süre yavaş üstel fonksiyon kaybediyor gibi görünür, sonra kazanır.

::: figure fig:expf-slow {fig=s18-expf-slow width=0.75}
$0 \le x \le 110$ için $y = 1.1^x$ ve $y = x^2$ arasındaki yavaş yarış. Parabol uzun süre öndedir. Yaklaşık $x = 95.7$'de $1.1^x$ eğrisi onu geçer ve ondan sonra sonsuza kadar öndedir.
:::

::: pitfall pit:expf-fast (Üstel demek hızlı demektir)
Eren şöyle diyor: “Üstel büyüme hızlı büyümedir.” Ama $1.001^x$, 100 adımda az büyür: yaklaşık $\%10$, yani doğrusal $1 + 0.002x$'ten daha az. Üstel sözcüğü değişkenin nerede olduğunu söyler, niceliğin başlangıçta ne kadar hızlı büyüdüğünü değil. @thm:expf-beats-powers yalnızca üstel fonksiyonun sonunda öne geçeceğini söyler.
:::

İkiye katlanan bir niceliğe bir süre sonra yer yetmemesinin nedeni budur. Sabit bir çarpanla büyüyen bir nüfus, bir borç ya da bir salgın, ne kadar yavaş başlarsa başlasın her doğrusal ve her polinom büyümeyi geçer.

::: check chk:expf-vs-powers
1. $2^n > n^2$ eşitsizliğinin $n = 3$ için sağlanmadığını, $n = 5$, $6$ ve $7$ için sağlandığını sayılarla kontrol edin.
2. $n \ge 4$ olan her doğal sayı için $3^n > n^3$ olduğunu bir merdivenle ispatlayın.
3. @thm:expf-beats-powers ispatında $b = 4$ ve $k = 2$ için $c$ kaçtır?
4. $1.01^{1000}$ ve $1000^2$ sayılarından hangisi daha büyüktür? Hesap makinesi kullanın.
:::
