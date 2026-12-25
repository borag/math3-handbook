---
title: Çıkarma ne sorar?
source: content/S10-integers-and-rational-numbers/04-subtracting-integers/01-what-subtraction-asks.md
source_hash: "83e2540f"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

$7 - 3$ kaçtır? Cevabın 4 olduğunu biliyorsunuz, ama neden? Nedenlerden biri $3 + 4 = 7$ olmasıdır. $7 - 3$ farkı, 7 elde etmek için 3'e eklediğiniz sayıdır. Önceki kitaplarda bu düşünceyi bir çıkarmayı toplamayla kontrol etmek için kullandınız. Bu kısımda bu düşünce, bütün sayılar için çıkarmanın anlamı olur.

## Verilmeyen toplanan

Doğal sayılarda bazı çıkarmaların cevabı yoktur. 2 elde etmek için 5'e ekleyebileceğiniz bir doğal sayı yoktur. Ama artık negatif sayıları biliyoruz. 5'e $-3$ eklerseniz $5 + (-3) = 2$ elde edersiniz. Böylece “2 elde etmek için 5'e ne eklemeliyim?” sorusunun bir cevabı vardır ve cevap $-3$'tür.

::: definition def:isb-difference (Fark) {lean="none: the school meaning of a - b as the missing addend; Mathlib defines subtraction on Int and Rat directly"}
$a$ ve $b$ sayıları için $a - b$ farkı, $a$'yı elde etmek için $b$'ye eklediğiniz sayıdır. Yani $b + (a - b) = a$.
:::

Örneğin $3 + 4 = 7$ olduğu için $7 - 3 = 4$, $5 + (-3) = 2$ olduğu için de $2 - 5 = -3$ olur.

## Sayı doğrusunda çıkarma

Bölüm 3'te $b + c$ toplamı bir hareketti: $b$'den başlayın ve $c$ kadar ilerleyin. $a - b$ farkı, sizi $b$'den $a$'ya götüren $c$ hareketidir. Bunu bulmak için $b$'ye ve $a$'ya birer nokta koyun. Sonra birinci noktadan ikinci noktaya olan harekete bakın.

::: proposition prop:isb-move (Fark bir harekettir)
$a - b$ farkı, sayı doğrusunda $b$'den $a$'ya harekettir. $a$, $b$'nin sağındaysa bu fark pozitif, solundaysa negatif, $a = b$ ise 0'dır. Büyüklüğü, $b$'den $a$'ya kadar olan birim sayısıdır.
:::

::: proof
Tanıma göre $b + (a - b) = a$. Sözle: $b$'den başlayıp $a - b$ kadar ilerlerseniz $a$'ya varırsınız. Demek ki $a - b$, $b$'den $a$'ya harekettir. Bölüm 3'teki gibi sağa hareket pozitif bir sayı, sola hareket ise bir [[negative-number|negatif sayı]] olur. Başladığı yerde biten bir hareket 0'dır.
:::

@fig:isb-missing üç farkı hareket olarak gösteriyor. Her hareket $b$'deki içi boş bir noktada başlar, $a$'daki içi dolu bir noktada biter.

::: figure fig:isb-missing {fig=s10-isb-missing width=1}
Fark bir harekettir. (a) $7 - 3$: 3'ten 7'ye hareket $+4$'tür. (b) $2 - 5$: 5'ten 2'ye hareket $-3$'tür. (c) $-1 - (-4)$: $-4$'ten $-1$'e hareket $+3$'tür.
:::

::: example ex:isb-missing (Hareket olarak farklar)
1. $7 - 3 = 4$. 3'ten 7'ye hareket 4 birim sağa gider. Kontrol: $3 + 4 = 7$.
2. $2 - 5 = -3$. 5'ten 2'ye hareket 3 birim sola gider. Kontrol: $5 + (-3) = 2$.
3. $-1 - (-4) = 3$. $-4$'ten $-1$'e hareket 3 birim sağa gider. Kontrol: $-4 + 3 = -1$.
4. $-6 - 2 = -8$. 2'den $-6$'ya hareket 0'a kadar 2 birim, sonra 6 birim daha sola gider. Kontrol: $2 + (-8) = -6$.
:::

::: example ex:isb-missing-non (Örnek olmayan bir durum)
Leo şöyle diyor: “$2 - 5$ işleminin cevabı yok, çünkü 2'den 5 çıkarılamaz.” Doğal sayılar için Leo haklıdır. Ama çıkarmanın sorusu şudur: “2 elde etmek için 5'e ne eklemeliyim?” Tam sayılar için bu sorunun bir cevabı vardır. Cevap $-3$'tür, çünkü $5 + (-3) = 2$. Tam sayılarda her çıkarmanın bir cevabı vardır.
:::

## Hareketlerle bir yöntem

::: example ex:isb-move-method (Hareketle çıkarma)
$-4 - 3$ farkını bulun.

Adım 1. Eksi işaretinden sonraki sayı $b = 3$. 3'e içi boş bir nokta koyun. Hareket burada başlar.

Adım 2. Birinci sayı $a = -4$. $-4$'e içi dolu bir nokta koyun. Hareket burada biter.

Adım 3. 3'ten $-4$'e kadar olan birimleri sayın. 3'ten 0'a 3 birim, 0'dan $-4$'e 4 birim daha var. Toplam 7 birim, sola doğru.

Adım 4. Sola 7 birimlik hareket $-7$'dir. Yani $-4 - 3 = -7$.

Adım 5. Toplamayla kontrol edin: $3 + (-7) = -4$. Bu doğrudur.
:::

::: pitfall pit:isb-order (Hareket hangi yöne gider?)
$a - b$ farkı, $b$'den $a$'ya, yani ikinci sayıdan birinci sayıya harekettir. $a$'dan $b$'ye olan hareket değildir. Sıra önemlidir: $2 - 5 = -3$, ama $5 - 2 = 3$. Emin değilseniz toplamayla kontrol edin: $b + (a - b)$, $a$'ya eşit olmalıdır.
:::

::: check chk:isb-what-subtraction-asks
1. Her farkı sayı doğrusunda bir hareketle bulun: $6 - 9$, $-2 - 5$ ve $-3 - (-8)$.
2. 3 elde etmek için $-4$'e hangi sayıyı eklersiniz? Soruyu bir çıkarma işlemi olarak yazın.
3. $4 - 4$ ve $-4 - (-4)$ farklarını bulun.
4. $9 - 12$ pozitif mi, negatif mi? Hesap yapmadan sayı doğrusuyla açıklayın.
:::
