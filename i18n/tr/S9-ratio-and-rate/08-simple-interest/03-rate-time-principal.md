---
title: Oran, süre ve anapara
source: content/S9-ratio-and-rate/08-simple-interest/03-rate-time-principal.md
source_hash: "8447bbd3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$I = P \times \tfrac{r}{100} \times t$ formülü dört sayıyı birbirine bağlar: faiz, anapara, faiz oranı ve süre. Bunlardan üçünü biliyorsanız dördüncüyü bulabilirsiniz. Bu kısımdaki her problem bunlardan birini sorar.

## Faiz oranını bulmak

Bir banka 1500 lira için bir yılda 90 lira faiz ödüyor. Faiz oranı kaçtır? Faiz oranı, 90'ın 1500'ün yüzde kaçı olduğudur. @fig:sint-find-rate içindeki resim bunu bir çift sayı doğrusu üzerinde buluyor.

::: figure fig:sint-find-rate {fig=s9-sint-find-rate width=1}
Faiz oranını bulmak. 1500 liranın %1'i 15 liradır. 90 lira faiz, 15 liralık 6 adımdır, yani anaparanın %6'sıdır.
:::

@prop:pct-what ile: $\tfrac{90}{1500} \times 100 = 6$, yani faiz oranı yılda %6'dır. Süre bir yıldan uzunsa bir yıllık faizi bulmak için önce faizi süreye bölün.

::: proposition prop:sint-unknowns (Faiz oranı, süre ve anapara)
$I$, bir $P$ anaparasının yıllık $\%r$ ile $t$ yıllık basit faizi olsun; $P$, $r$ ve $t$ 0 değil. O zaman
$$r = \frac{100 \times I}{P \times t}, \qquad t = \frac{100 \times I}{P \times r}, \qquad P = \frac{100 \times I}{r \times t}.$$
:::

::: proof
@prop:sint-formula uyarınca $I = P \times \tfrac{r}{100} \times t$ olur. İki tarafı 100 ile çarpalım: $100 \times I = P \times r \times t$. $r$'yi bulmak için iki tarafı $P \times t$ ile böleriz. $t$'yi bulmak için iki tarafı $P \times r$ ile böleriz. $P$'yi bulmak için iki tarafı $r \times t$ ile böleriz.
:::

Üç biçimi ezberlemeniz gerekmez. $100 \times I = P \times r \times t$ eşitliğinden başlayın ve bildiğiniz iki sayıya bölün.

::: example ex:sint-find-rate (Bir borcun faiz oranı)
3 yıllık 2000 liralık bir borcun basit faizi 360 liradır. Faiz oranı kaçtır?

Bir yıllık faiz $360 \div 3 = 120$ liradır. $\tfrac{120}{2000} \times 100 = 6$ olur. Faiz oranı yılda %6'dır. @prop:sint-unknowns içindeki biçimle: $r = \tfrac{100 \times 360}{2000 \times 3} = \tfrac{36\,000}{6000} = 6$.
:::

## Süreyi bulmak

Mai 800 lirayı yılda %5 faizle bankaya yatırıyor. Parasının 1000 liraya çıkması kaç yıl sürer? Bir yıllık faiz, 800 liranın %5'idir, yani 40 liradır. Ona $1000 - 800 = 200$ lira faiz gerekir. @fig:sint-find-time içindeki resim yılları sayıyor.

::: figure fig:sint-find-time {fig=s9-sint-find-time width=1}
Süreyi bulmak. Her yıl 40 lira ekler. 800 liradan 1000 liraya kadar 40 liralık 5 adım vardır, yani 5 yıl sürer.
:::

Tek adımda: $t = \tfrac{100 \times 200}{800 \times 5} = \tfrac{20\,000}{4000} = 5$ yıl.

::: example ex:sint-double (İki katına çıkma süresi)
Yılda %4 basit faizle bir para kaç yılda iki katına çıkar?

İki katına çıkmak için paranın anaparaya eşit faiz getirmesi gerekir: $I = P$. Her yıl $P$'nin %4'ü kadar ekler. Bu yüzden $100 \div 4 = 25$ yıl gerekir. Cevap anaparaya bağlı değildir.
:::

## Anaparayı bulmak

Leo, yılda %5 faizle 3 yılda 150 lira faiz kazanmak istiyor. Bankaya ne kadar yatırmalı? Bir yıllık faiz $150 \div 3 = 50$ liradır. 50 lira da anaparanın %5'idir. @prop:pct-whole ile anapara $50 \times \tfrac{100}{5} = 1000$ liradır.

::: example ex:sint-find-principal (Bankaya ne kadar yatırmalı)
Bir aile, yılda %3 faiz veren bir bankadan her yıl 600 lira faiz almak istiyor. Bankaya ne kadar yatırmalı?

600 lira, anaparanın %3'üdür. %1'i $600 \div 3 = 200$ liradır, yani %100'ü $100 \times 200 = 20\,000$ liradır. Aile bankaya $20\,000$ lira yatırmalıdır.
:::

::: pitfall pit:sint-time-first (Bir yıllık faizi kullanın)
1000 liralık bir borç 4 yılda 240 lira faiz getiriyor. Leo, faiz oranının $\tfrac{240}{1000} \times 100 = 24$, yani %24 olduğunu söylüyor. Ama 240 lira, 4 yıllık faizdir, faiz oranı ise bir yıl içindir. Bir yıllık faiz $240 \div 4 = 60$ liradır, yani faiz oranı yılda %6'dır.
:::

::: check chk:sint-unknowns
1. 2500 lira, 4 yılda 300 lira basit faiz getiriyor. Faiz oranını bulun.
2. Yılda %5 faizle 1200 liranın 240 lira basit faiz getirmesi kaç yıl sürer?
3. Yılda %3 faizle 2 yılda 90 lira basit faiz getiren anapara kaç liradır?
:::
