---
title: "Fibonacci'nin tavşanları"
source: content/S20-sequences-and-series/07-recursion-fibonacci/02-rcs-rabbits.md
source_hash: "5f608ce5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Fibonacci diye de bilinen Pisalı Leonardo, hesap kitabı Liber Abaci'yi 1202'de yazdı. Bu kitap, 0'dan 9'a kadar olan rakamları ve bunlarla hesap yapma yöntemlerini Avrupalı okurlara getirdi [@oconnor1998fi]. Kitabın pek çok problemi arasında tavşanlarla ilgili bir problem de vardır. Problem şu sözlerle başlar: “Bir adamın, belli bir çevrili yerde bir çift tavşanı vardı” [@sigler2002, s. 404 ve 405]. Soru, açılıştakine benzer: bir yıl sonra kaç çift tavşan olur?

## Çiftleri sayın

@fig:rcs-opening içindeki resimde olduğu gibi sayarız. 1. ayda bir yavru çift vardır. $n$. aydaki yetişkin çift sayısına $A_n$, yavru çift sayısına $Y_n$ deyin ve bütün çiftlerin sayısını $T_n = A_n + Y_n$ ile gösterin. İki gözlem, bir aydan sonrakine geçişi verir.

1. Her yetişkin çiftin bir yavru çifti olur, bu yüzden $Y_{n+1} = A_n$.
2. $n$. aydaki her çift $n + 1$. ayda yetişkindir, bu yüzden $A_{n+1} = A_n + Y_n = T_n$.

| ay $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| yetişkin çiftler $A_n$ | 0 | 1 | 1 | 2 | 3 | 5 | 8 | 13 |
| yavru çiftler $Y_n$ | 1 | 0 | 1 | 1 | 2 | 3 | 5 | 8 |
| bütün çiftler $T_n$ | 1 | 1 | 2 | 3 | 5 | 8 | 13 | 21 |

Şimdi iki ay ileriye bakın. Bu iki gözleme göre şu eşitlik geçerlidir:
$$ T_{n+2} = A_{n+2} + Y_{n+2} = T_{n+1} + A_{n+1} = T_{n+1} + T_n. $$
Sözle söylersek: $n + 2$. aydaki çiftler, $n + 1$. aydaki çiftler (hepsi yerinde kalır) ile yeni doğan çiftlerdir. Yeni doğan çiftlerden $n$. aydaki her çift için bir tane vardır. Böylece son satırdaki her sayı, kendinden önceki iki sayının toplamıdır.

## Fibonacci sayıları

::: definition def:rcs-fibonacci (Fibonacci dizisi)
Şu indirgeme bağıntısıyla verilen $(F_n)$ dizisine **Fibonacci dizisi** denir:
$$ F_1 = 1, \qquad F_2 = 1, \qquad F_{n+2} = F_{n+1} + F_n \quad \text{koşul: } n \ge 1. $$
Terimlerine Fibonacci sayıları denir.
:::

Her Fibonacci sayısı, kendinden önceki iki sayının toplamıdır. İlk yirmi sayı şunlardır:

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| $F_n$ | 1 | 1 | 2 | 3 | 5 | 8 | 13 | 21 | 34 | 55 |
| $n$ | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 |
| $F_n$ | 89 | 144 | 233 | 377 | 610 | 987 | 1597 | 2584 | 4181 | 6765 |

Tavşan probleminde $T_n = F_n$ olur, bu yüzden 12. ayda 144, tam bir yıl sonra, yani 13. ayda ise 233 çift vardır. Leonardo başka bir yolla saydı. İlk çifti hemen yavru verebiliyordu, bu yüzden sayıları 2, 3, 5, 8 diye gider. On iki ay sonra 377 çifti olur ve bu $F_{14}$'tür. Sayılarını sayfanın kenarına yazdı ve “ilk sayıyı ikinciye ekledik” diye açıkladı [@sigler2002, s. 404 ve 405]. @fig:rcs-margin onun listesini gösteriyor.

::: figure fig:rcs-margin {fig=s20-rcs-margin width=0.85}
Leonardo'nun on iki ayın her birinin başındaki ve sonundaki çift sayıları. Her sayı, kendinden önceki iki sayının toplamıdır. Bir sayıdan başlayıp komşusunun üzerinden geçerek ikisinin toplamına giden bir yay vardır: $2 + 3 = 5$, $3 + 5 = 8$ ve böyle devam ederek $144 + 233 = 377$'ye kadar.
:::

Kural iki adım geriye baktığı için iki ilk terime ihtiyaç duyar. İki ilk terimle bütün diziyi belirler.

::: proposition prop:rcs-two-start (İki başlangıç ve Fibonacci kuralı)
$(a_n)$ ve $(b_n)$ dizilerinin ikisi de her $n \ge 1$ için $x_{n+2} = x_{n+1} + x_n$ kuralına uysun. $a_1 = b_1$ ve $a_2 = b_2$ ise her $n \ge 1$ için $a_n = b_n$ olur.
:::

::: proof
Ardışık terimlerin $(a_n, a_{n+1})$ ikililerine bakın. Kural, bir sonraki $(a_{n+1}, a_{n+2}) = (a_{n+1}, a_{n+1} + a_n)$ ikilisini bir önceki ikiliden hesaplar ve $(b_n, b_{n+1})$ ikilileri için de aynısını yapar. İlk ikililer eşittir. Bu yüzden ikililerin dizilerine @prop:rcs-same-start önermesini uygularsak her $n$ için $(a_n, a_{n+1}) = (b_n, b_{n+1})$ olur. Özel olarak $a_n = b_n$ olur.
:::

::: pitfall pit:rcs-one-start (Tek başlangıç yetmez)
$x_{n+2} = x_{n+1} + x_n$ kuralı yalnızca $x_1 = 1$ ile diziyi belirlemez. $x_2 = 1$ ile Fibonacci sayılarını elde ederiz, ama $x_2 = 3$ ile 1, 3, 4, 7, 11, 18, 29 ve devamını elde ederiz. Bunlar Lucas sayıları $L_n$'dir. $k$ adım geriye bakan bir kural, $k$ ilk terime ihtiyaç duyar.
:::

Kural geriye doğru da işler. $F_2 = F_1 + F_0$ eşitliğinden $F_0 = F_2 - F_1 = 0$ buluruz, $F_1 = F_0 + F_{-1}$ eşitliğinden de $F_{-1} = 1$ buluruz. Diziyi $F_0 = 0$ ile başlatmak çoğu zaman işe yarar.

::: check chk:rcs-rabbits
1. Tabloyu kullanarak $F_{21}$ ve $F_{22}$ değerlerini hesaplayın.
2. Bir dizide $a_1 = 2$, $a_2 = 5$ ve $a_{n+2} = a_{n+1} + a_n$ olsun. Dizinin ilk altı terimini yazın.
3. 10\. ayda kaç yavru tavşan çifti vardır?
4. Kuralı geriye doğru kullanarak $F_{-2}$ ve $F_{-3}$ değerlerini hesaplayın.
:::
