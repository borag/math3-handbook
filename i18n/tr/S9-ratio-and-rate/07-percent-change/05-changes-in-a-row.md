---
title: Art arda değişimler
source: content/S9-ratio-and-rate/07-percent-change/05-changes-in-a-row.md
source_hash: "f10bc93d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ceketin fiyatı 200 lira. Dükkân fiyatı %10 artırıyor. Bir ay sonra yeni fiyattan %10 indirim yapıyor. Ceket yeniden 200 lira oldu mu? Pek çok kişi öyle düşünür. @fig:pch-row içindeki resim iki değişimi gösteriyor.

::: figure fig:pch-row {fig=s9-pch-row width=1}
%10 artış, sonra %10 azalış. İlk değişim 200 liranın %10'udur, yani 20 liradır, bu yüzden fiyat 220 lira olur. İkinci değişim 220 liranın %10'udur, yani 22 liradır, bu yüzden fiyat 198 lira olur. İkinci bütün daha büyüktür, bu yüzden ikinci değişim de daha büyüktür.
:::

Fiyat $1.1 \times 200 = 220$ lira olur. Sonra 220 liranın %10'u kadar, yani 22 lira düşer ve $220 - 22 = 198$ lira olur. İki değişimin yüzdesi aynıdır ama bütünleri aynı değildir. Bu yüzden birbirini yok etmezler.

## Değişim çarpanları çarpılır

::: proposition prop:pch-row (Art arda iki değişim)
Bir nicelik $m$ değişim çarpanıyla değişiyor, sonra yeni değeri $n$ değişim çarpanıyla değişiyor. O zaman iki değişimin birlikte değişim çarpanı $m \times n$ olur.
:::

::: proof
İlk değer $x$ olsun. İlk değişimden sonra değer $m \times x$ olur. İkinci değişimden sonra $n \times (m \times x)$ olur. Çarpmanın özelliklerine göre $n \times (m \times x) = (m \times n) \times x$ olur.
:::

Ceket için iki değişimin değişim çarpanı $1.1 \times 0.9 = 0.99$ olur. Yani son fiyat ilk fiyatın %99'udur: $0.99 \times 200 = 198$ lira. İki değişim birlikte %1'lik bir azalış demektir.

::: example ex:pch-two-rises (İki artış)
Bir dairenin kirası 800 liraydı. Bir yıl %5, ertesi yıl %10 arttı. Kira şimdi kaç lira olur ve iki yıldaki yüzde değişim kaçtır?

Değişim çarpanı $1.05 \times 1.1 = 1.155$ olur. Kira şimdi $1.155 \times 800 = 924$ lira olur. Yüzde değişim $1.155 - 1 = 0.155$ olur, yani %15.5. Bu, $\%(5 + 10) = \%15$'ten fazladır, çünkü ikinci artış daha büyük bir kiranın %10'udur.
:::

Demek ki art arda değişimlerin yüzdelerini toplayamazsınız. Her değişimin kendi bütünü vardır: ondan hemen önceki değer. Değişim çarpanlarının çarpımı her değişim için doğru bütünü kullanır.

## Aynı yüzdeyle artış ve azalış

::: proposition prop:pch-up-down (Aynı yüzdeyle artış, sonra azalış)
Bir nicelik $\%p$ artıyor, sonra $\%p$ azalıyor. Burada $p$ en çok 100'dür. O zaman iki değişim birlikte $\%\tfrac{p^2}{100}$ azalış demektir. Azalış önce gelirse de aynısı doğrudur.
:::

::: proof
$r = \tfrac{p}{100}$ olsun. Değişim çarpanları $1 + r$ ve $1 - r$ olur. @prop:pch-row uyarınca iki değişimin değişim çarpanı $(1 + r) \times (1 - r) = 1 - r + r - r^2 = 1 - r^2$ olur. Yani değer, kendisinin $r^2 = \tfrac{p^2}{100^2}$ kadarı azalır, bu da $\%\tfrac{p^2}{100}$ eder. $(1 - r) \times (1 + r)$ çarpımı aynı sayıdır, bu yüzden sıra önemli değildir.
:::

$p = 10$ için kayıp, ceketteki gibi $\%\tfrac{100}{100} = \%1$'dir. $p = 50$ için kayıp $\%\tfrac{2500}{100} = \%25$'tir: 100 lira olan bir fiyat 150 liraya çıkar, sonra 75 liraya düşer. @fig:pch-square içindeki resim $(1 + r) \times (1 - r)$ çarpımını bir alan olarak gösteriyor.

::: figure fig:pch-square {fig=s9-pch-square width=1}
$(1 + r) \times (1 - r)$ çarpımının alan resmi. Bir birim kare, bir yanından $r$ genişliğinde bir şerit kaybeder ve öbür yanında $r$ genişliğinde bir şerit kazanır. Yeni şerit daha kısadır: 1 değil, $1 - r$ uzunluğundadır. Bu yüzden dikdörtgen $r \times r = r^2$ olan köşe karesini eksik bırakır.
:::

## Sıra önemli değildir

$m \times n$ çarpımı $n \times m$ çarpımına eşittir. Bu yüzden art arda iki değişim, hangi sırayla gelirse gelsin aynı sonucu verir. @fig:pch-order içindeki resim, %20 artan ve %50 azalan 100 liralık bir fiyatı iki sırayla da gösteriyor.

::: figure fig:pch-order {fig=s9-pch-order width=1}
İki sırayla iki değişim. Üstte: %20 artışla 120 lira, sonra %50 azalışla 60 lira. Altta: %50 azalışla 50 lira, sonra %20 artışla 60 lira. İkisi de 60 lirada biter, çünkü $1.2 \times 0.5 = 0.5 \times 1.2 = 0.6$.
:::

::: example ex:pch-sale-tax (İndirim ve vergi)
Bir dükkân 150 lira olan bir fiyattan %20 indirim yapıyor, sonra %10 vergi ekliyor. Bir müşteri önce verginin, sonra indirimin uygulanmasını istiyor. Daha az mı öder?

Hayır. Değişim çarpanı bir sırada $0.8 \times 1.1 = 0.88$, öbür sırada $1.1 \times 0.8 = 0.88$ olur. Müşteri her iki durumda da $0.88 \times 150 = 132$ lira öder.
:::

::: pitfall pit:pch-add-percents (Art arda değişimlerin yüzdelerini toplamayın)
Bir fiyat %30 düşüyor, sonra bir %20 daha düşüyor. Leo, fiyatın toplam %50 düştüğünü söylüyor. Oysa değişim çarpanı $0.7 \times 0.8 = 0.56$ olur, yani fiyat %44 düşmüştür. İkinci indirim daha küçük bir fiyatın %20'sidir.
:::

::: check chk:pch-row
1. 500 lira olan bir fiyat %20 artıyor, sonra %20 azalıyor. Son fiyatı ve toplam yüzde değişimi bulun.
2. %10 artış, sonra bir %10 artış daha için tek bir değişim çarpanı bulun. Toplam yüzde değişim kaçtır?
3. Bir dükkân %10 indirim yapıyor, sonra bir %10 indirim daha yapıyor. Bu, %20 indirimle aynı mıdır? Nedenini açıklayın.
:::
