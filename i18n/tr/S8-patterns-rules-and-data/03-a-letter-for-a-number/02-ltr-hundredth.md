---
title: 100. adım
source: content/S8-patterns-rules-and-data/03-a-letter-for-a-number/02-ltr-hundredth.md
source_hash: "c4e18cef"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık Kim öğretmene cevap verebilir. Sırada 100 kare var, yani adım numarası 100'dür. Kim, @fig:ltr-swap içindeki gibi $n$'nin yerine 100 koyuyor.

::: figure fig:ltr-swap {fig=s8-ltr-swap width=1}
Kuralı kullanmak için $n$ harfini çıkarın ve onun yerine adım numarasını koyun.
:::

$$3 \times n + 1 \quad\text{ve } n = 100: \quad 3 \times 100 + 1 = 300 + 1 = 301.$$

Sınıfın 301 çubuk alması gerekiyor. Bir harfin yerine bir sayı koyup sonucu bulmaya, ifadenin o sayı için değerini bulmak denir.

::: example ex:ltr-step-fifty (Artıların 50. adımı)
Artıların kuralı $4 \times n + 1$'dir. $n = 50$ için: $4 \times 50 + 1 = 200 + 1 = 201$ karo.
:::

::: example ex:ltr-table (Bir kuraldan bir liste)
$5 \times n + 2$ kuralı bir liste verir. $n = 1$ için: $5 + 2 = 7$. $n = 2$ için: $10 + 2 = 12$. $n = 3$ için: $15 + 2 = 17$. Liste 7, 12, 17'dir ve beşer beşer artar.
:::

Harfli bir kuralda birden fazla işlem vardır, bu yüzden sıra önemlidir. @fig:ltr-order $3 \times n + 1$ için sırayı gösteriyor: önce adım numarasını 3 ile çarpın, sonra 1 ekleyin. Bu, S4'te öğrendiğiniz sıradır: toplama ve çıkarmadan önce çarpma ve bölme yapın.

::: figure fig:ltr-order {fig=s8-ltr-order width=1}
$3 \times n + 1$ kuralının sırası. Adım numarası girer, 3 ile çarpılır, sonra 1 eklenir.
:::

::: pitfall pit:ltr-order (Önce toplamak)
Eren $n = 100$ için $3 \times n + 1$'i $3 \times 101 = 303$ diye hesaplıyor. Önce toplamış. Önce çarpın: $3 \times 100 = 300$, sonra $300 + 1 = 301$. Sayabileceğiniz küçük bir adımla kontrol edin: $n = 1$ için kural 6 değil, 4 çubuk vermelidir.
:::

::: example ex:ltr-two-sizes (İki kural, bir adım)
100\. adımda Kim'in L şekillerinde $2 \times 100 + 1 = 201$ nokta, Canan'ın artılarında $4 \times 100 + 1 = 401$ karo var. Artılar daha hızlı büyür, çünkü artıların 4 kolu, L şekillerinin 2 kolu var.
:::

::: check chk:ltr-hundredth
1. $6 \times n + 3$ ifadesinin değerini $n = 10$ ve $n = 100$ için bulun.
2. $2 \times n + 5$ ifadesinin değerini $n = 1$, 2, 3 ve 4 için bulun. Listenin sıçraması kaçtır?
3. Canan $4 \times n + 1$ kuralını $n = 20$ için hesaplıyor ve 84 buluyor. Neyi yanlış yaptı? Doğru sonuç kaçtır?
:::
