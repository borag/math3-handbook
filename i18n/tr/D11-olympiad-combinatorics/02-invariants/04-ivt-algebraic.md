---
title: Cebirsel değişmezler
source: content/D11-olympiad-combinatorics/02-invariants/04-ivt-algebraic.md
source_hash: "63f0bdf1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Durum bir gerçek sayı topluluğuysa ve bir hamle bu sayılardan bazılarını bir formülle birleştiriyorsa, değişmez bir kalan olmak yerine kesin bir nicelik olabilir. Bir toplam, bir kareler toplamı ya da bir çarpım, karmaşık görünen bir hamlenin ardından da korunabilir. Onu bulmanın yolu hamlenin formülüne bakmak ve şunu sormaktır: eski sayılardaki hangi ifade, yeni sayılardaki aynı ifadeye eşittir?

## Kılık değiştirmiş bir çarpım

Bir tahtada $1, \frac12, \frac13, \dots, \frac{1}{100}$ sayıları duruyor. Bir hamle, iki sayıyı, $a$ ve $b$'yi siler ve $a + b + ab$ yazar. 99 hamleden sonra tahtada tek bir sayı kalır. Bu sayı ne olabilir?

Önce küçük bir durumu deneyin: $1$ ve $\frac12$ sayıları $1 + \frac12 + \frac12 = 2$ verir. $1, \frac12, \frac13$ ile önce 1 ile $\frac12$'yi birleştirip 2 elde edebiliriz, sonra 2 ile $\frac13$'ü birleştirip $2 + \frac13 + \frac23 = 3$ elde ederiz. Başka bir sıra önce $\frac12 + \frac13 + \frac16 = 1$ verir, sonra $1 + 1 + 1 = 3$ olur. İki sıra da 3 verir.

$a + b + ab$ formülü neredeyse bir çarpımdır: ona 1 eklemek şunu verir:
$$ 1 + a + b + ab = (1 + a)(1 + b) . $$
Demek ki tahtadaki her $x$ sayısına $1 + x$ çarpanını iliştirirsek, bir hamle $(1 + a)(1 + b)$ çarpanlarını $1 + (a + b + ab)$ tek çarpanıyla değiştirir ve bu aynı çarpımdır.

::: proposition prop:ivt-product-board (Kaydırılmış sayıların çarpımı)
Bir sayı tahtasında bir hamle $a$ ve $b$'yi silsin ve $a + b + ab$ yazsın. O zaman tahtadaki $x$ sayıları üzerinden $1 + x$ çarpımı bir değişmezdir. $1, \frac12, \dots, \frac1n$ tahtasında, hamlelerin sırası ne olursa olsun son sayı $n$'dir.
:::

::: proof
İlk iddia yukarıdaki özdeşliktir: çarpımın öbür çarpanları değişmez. Başlangıçta çarpım şudur:
$$ \Bigl(1 + \frac11\Bigr)\Bigl(1 + \frac12\Bigr) \cdots \Bigl(1 + \frac1n\Bigr) = \frac21 \cdot \frac32 \cdots \frac{n+1}{n} = n + 1 . $$
Sonda tahtada tek bir $x$ sayısı vardır ve çarpım $1 + x$'tir. Böylece $1 + x = n + 1$ olur ve $x = n$ bulunur.
:::

::: lean prop:ivt-product-board
:::

Burada değişmez, hedefleri yasaklamaktan fazlasını yapar: sonda durum tek bir sayıdır ve değişmez o sayıyı belirler. Son durumların serbestliği bu kadar azsa, değişmez cevabı doğrudan verir.

## Bir kareler toplamı

Bir tahtada $3, 4, 12$ sayıları duruyor. Bir hamle bunlardan ikisini, $a$ ve $b$'yi seçer ve yerlerine şunları koyar:
$$ \tfrac35 a - \tfrac45 b \qquad \text{ve} \qquad \tfrac45 a + \tfrac35 b . $$
Tahtada hiç $4, 6, 12$ görünebilir mi?

Hamle, $(a, b)$ noktasının düzlemde orijin etrafında bir dönmesidir. Dönme orijine olan uzaklığı korur, yani $a^2 + b^2$'yi korur. Sembollerle,
$$ \bigl(\tfrac35 a - \tfrac45 b\bigr)^2 + \bigl(\tfrac45 a + \tfrac35 b\bigr)^2 = \tfrac{9 + 16}{25} a^2 + \tfrac{16 + 9}{25} b^2 = a^2 + b^2 , $$
çünkü $ab$ içeren terimler birbirini götürür. Üç sayının karelerinin toplamı bir değişmezdir. Başlangıçta $9 + 16 + 144 = 169$, hedefte $16 + 36 + 144 = 196$ olur, bu yüzden hedefe ulaşılamaz.

## Simetrik ifadeler

Her iki örnekte de tahtada bir sayı topluluğu vardır ve sayıların diziliş sırası önemli değildir. Bu yüzden bir değişmez, sayıların simetrik bir ifadesi olmalıdır: her sayının aynı $g$ fonksiyonuyla alınan bir $\sum g(x)$ toplamı ya da $\prod g(x)$ çarpımı, ya da bunların bir bileşimi. Bu, aramayı daraltır. $a, b \mapsto c$ hamlesi verildiğinde şunu sağlayan bir $g$ fonksiyonu arayın:
$$ g(a) + g(b) = g(c) \qquad \text{ya da} \qquad g(a) \, g(b) = g(c) . $$

$c = a + b + ab$ için çarpım biçimi $g(x) = 1 + x$ ile işe yarar. $c = \frac{ab}{a + b}$ için toplam biçimi $g(x) = \frac1x$ ile işe yarar, çünkü $\frac{a + b}{ab} = \frac1a + \frac1b$. Kısım 1'deki $c = \lvert a - b \rvert$ için tam olarak işleyen bir $g$ yoktur, ama $g(x) = x$ 2 modülünde işe yarar. Dönmede olduğu gibi hamle iki sayıyı iki sayıya götürüyorsa, bunun yerine $g(a) + g(b) = g(a') + g(b')$ koşulunu ararız.

::: check chk:ivt-algebraic
1. $1, 2, 3, 4$ tahtasında bir hamle $a$ ve $b$'yi siliyor ve $a + b + ab$ yazıyor. Son sayı kaçtır?
2. $\frac12, \frac13, \frac16$ tahtasında bir hamle $a$ ve $b$'yi siliyor ve $\frac{ab}{a + b}$ yazıyor. Son sayı kaçtır?
3. Üç sayının çarpımının dönme hamlesinin bir değişmezi olmadığını bir örnekle gösterin.
:::
