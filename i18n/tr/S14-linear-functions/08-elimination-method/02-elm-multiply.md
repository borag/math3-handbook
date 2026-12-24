---
title: Önce çarpmak
source: content/S14-linear-functions/08-elimination-method/02-elm-multiply.md
source_hash: "0ab11347"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x + 2y = 7$, $3x - y = 7$ sistemini alın. Toplamak $4x + y = 14$ verir, çıkarmak $-2x + 3y = 0$ verir. İkisi de bir bilinmeyeni yok etmez. Ama $y$'nin katsayıları 2 ve $-1$'dir. İkinci denklemi 2 ile çarparsak katsayılar 2 ve $-2$ olur ve bunlar ters işaretlidir. Bu kısımda önce çarpacak, sonra toplayacak ya da çıkaracağız.

## Çarpmaya neden izin var

::: proposition prop:elm-multiply (Çarpın, sonra toplayın)
$a$, $b$, $c$, $d$, $e$, $f$, $h$ ve $k$ birer sayı olsun ve $h \neq 0$ olsun. $ax + by = c$, $dx + ey = f$ sisteminin çözümleri ile şu sistemin çözümleri aynıdır:
$$ax + by = c, \qquad (hd + ka)x + (he + kb)y = hf + kc.$$
:::

::: proof
$h \neq 0$ olduğu için ikinci denklemi $h$ ile çarpmak, Bölüm 6'ya göre çözümleri değiştirmez. Demek ki sistemin çözümleri, $ax + by = c$, $hdx + hey = hf$ sisteminin çözümleriyle aynıdır. @thm:elm-add gereğince, birinci denklemin $k$ katını ikinci denkleme eklemek de çözümleri değiştirmez. Bu, önermedeki ikinci sistemi verir.
:::

$h \neq 0$ koşulu önemlidir. Bir denklemi 0 ile çarparsak $0 = 0$ elde ederiz ve o denklemdeki bilgi kaybolur.

## Örnekler

@fig:elm-multiply, başlangıçtaki sistemi ve yok etme yönteminin verdiği doğruyu gösteriyor.

::: figure fig:elm-multiply {fig=s14-elm-multiply width=0.55}
$x + 2y = 7$ ve $3x - y = 7$ doğruları $(3, 2)$ noktasında kesişir. İkinci denklemin iki katını birinciye eklemek $7x = 21$ verir. Bu denklemin doğrusu olan $x = 3$ de aynı noktadan geçer.
:::

::: example ex:elm-roadmap (Bir denklemi çarpın)
$x + 2y = 7$, $3x - y = 7$ sistemini çözün.

Adım 1. İkinci denklemi 2 ile çarpın: $6x - 2y = 14$. Şimdi $y$'nin katsayıları 2 ve $-2$ olur.

Adım 2. Bunu birinci denkleme ekleyin: $7x = 21$.

Adım 3. Buradan $x = 3$ bulunur.

Adım 4. $x = 3$ değerini birinci denklemde yerine koyun: $3 + 2y = 7$, yani $y = 2$.

Kontrol: $3 + 4 = 7$ ve $9 - 2 = 7$. Çözüm $(3, 2)$'dir.
:::

::: example ex:elm-both (İki denklemi de çarpın)
$2x + 3y = 12$, $5x - 4y = 7$ sistemini çözün.

Adım 1. $y$'yi yok etmek için katsayılarını 12 ve $-12$ yapın. Birinci denklemi 4 ile, ikinciyi 3 ile çarpın: $8x + 12y = 48$ ve $15x - 12y = 21$.

Adım 2. Toplayın: $23x = 69$.

Adım 3. Buradan $x = 3$ bulunur.

Adım 4. $x = 3$ değerini birinci denklemde yerine koyun: $6 + 3y = 12$, yani $y = 2$.

Kontrol: $6 + 6 = 12$ ve $15 - 8 = 7$. Çözüm $(3, 2)$'dir.
:::

Bölüm 7'de aynı sistemi yerine koyma yöntemiyle çözmüştük ve 1. adımda bir kesir çıkmıştı. Burada hiç kesir çıkmıyor. $x$'i yok etmek isterseniz 5 ile ve 2 ile çarpın, katsayıları 10 ve 10 yapın, sonra çıkarın.

::: example ex:elm-zero-times (Örnek olmayan bir durum: 0 ile çarpmak)
Tuan, $x + 2y = 7$, $3x - y = 7$ sisteminden $x$'i yok etmek istiyor. İkinci denklemi 0 ile çarpıyor ve $0 = 0$ buluyor. Bu doğrudur, ama $x + 2y = 7$, $0 = 0$ sisteminin $(7, 0)$ ve $(1, 3)$ gibi sonsuz çoklukta çözümü vardır. Tuan ikinci denklemi kaybetti. @prop:elm-multiply için $h \neq 0$ gerekir. $x$'i yok etmek için birinci denklemi 3 ile çarpın ve ikinci denklemden çıkarın: $-7y = -14$, yani $y = 2$.
:::

::: pitfall pit:elm-both-sides (İki tarafı da çarpın)
Canan, $3x - y = 7$ denklemini 2 ile çarpıyor ve $6x - 2y = 7$ yazıyor. Sol tarafı çarptı ama sağ tarafı çarpmadı. Yeni denklem $6x - 2y = 14$ olmalıdır. Denklemin her terimini, iki tarafta da çarpın.
:::

::: check chk:elm-multiply
1. $x + 3y = 10$, $2x - y = 6$ sistemini çözün.
2. $3x + 2y = 12$, $2x + 3y = 13$ sistemini çözün.
3. $4x - 3y = 1$, $3x + 2y = 22$ sistemini çözün.
4. Mai, $2x + y = 5$ denklemini 3 ile çarpıyor ve $6x + 3y = 5$ yazıyor. Hatası nedir?
:::
