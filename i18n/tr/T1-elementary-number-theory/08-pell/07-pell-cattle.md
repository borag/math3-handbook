---
title: Arşimet'in sığır problemi
source: content/T1-elementary-number-theory/08-pell/07-pell-cattle.md
source_hash: "1557e0e4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1773'te Lessing, Wolfenbüttel kütüphanesinde bulduğu Yunanca bir şiiri yayımladı [@lenstra2002]. Eratosthenes'e seslenen ve 22 elejik beyitten oluşan bu şiir, Güneş tanrısının sığırlarının sayısını sorar. Şiir bugün genel olarak Arşimet'e atfedilir. Cevabı bir Pell denkleminin çözümüdür ve bu kısım Lenstra'nın anlatımını izler [@lenstra2002].

## Koşullar

Dört boğa sürüsü vardır: beyaz, siyah, alacalı ve kahverengi; boğa sayıları sırasıyla $W$, $X$, $Y$ ve $Z$'dir. Aynı renklerdeki ineklerin sayıları $w$, $x$, $y$ ve $z$'dir. İlk yedi koşul doğrusaldır:
$$
\begin{aligned} W &= \left(\tfrac12 + \tfrac13\right) X + Z, & X &= \left(\tfrac14 + \tfrac15\right) Y + Z, & Y &= \left(\tfrac16 + \tfrac17\right) W + Z, \\ w &= \left(\tfrac13 + \tfrac14\right)(X + x), & x &= \left(\tfrac14 + \tfrac15\right)(Y + y), \\ y &= \left(\tfrac15 + \tfrac16\right)(Z + z), & z &= \left(\tfrac16 + \tfrac17\right)(W + w). \end{aligned}
$$
Boğalar ilk üç koşulu ancak ve ancak pozitif bir $m$ tam sayısı için $(W, X, Y, Z) = m(2226, 1602, 1580, 891)$ ise sağlar. O zaman inek sayıları ancak ve ancak $4657 \mid m$ ise tam sayıdır. $m = 4657 l$ ile inek sayıları $l(7\,206\,360, 4\,893\,246, 3\,515\,820, 5\,439\,213)$ olur. Şiire göre bunu çözen kişi yetkindir ama henüz bilge değildir.

Bilgelik için iki koşul daha vardır: $W + X$ bir kare, $Y + Z$ ise bir üçgensel sayı olmalıdır. Burada $W + X = 4657 \cdot 3828 \, l$ ve $4657 \cdot 3828 = 2^2 \cdot 3 \cdot 11 \cdot 29 \cdot 4657$ olur. Dolayısıyla $W + X$ ancak ve ancak $a = 3 \cdot 11 \cdot 29 \cdot 4657$ ve bir $t$ tam sayısı için $l = a t^2$ ise karedir. Bir $T$ sayısı ancak ve ancak $8T + 1$ bir kare ise üçgenseldir. $T = Y + Z = 4657 \cdot 2471 \, l$ ile bu koşul şuna dönüşür:
$$
h^2 - D t^2 = 1, \qquad D = 2 \cdot 3 \cdot 7 \cdot 11 \cdot 29 \cdot 353 \cdot (2 \cdot 4657)^2 = 410286423278424 .
$$
@thm:pell-existence gereğince problemin sonsuz sayıda çözümü vardır.

## Cevabın büyüklüğü

$\sqrt D$ sayısının periyodunun uzunluğu 203 254'tür, bu yüzden @alg:pell-fundamental algoritması elle uygulanamaz. 1880'de Amthor, $D$'nin kare çarpanından yararlandı. $D = D_0 \cdot 9314^2$ yazın, burada $D_0 = 4\,729\,494$'tür. $\sqrt{D_0}$ sayısının periyodunun uzunluğu yalnızca 92'dir ve bu, $x^2 - D_0 y^2 = 1$ denkleminin 45 basamaklı bir tam sayı olan $u$ esas çözümünü verir. $u^n = h + 9314 t\sqrt{D_0}$ çözümü, sığır denklemini ancak ve ancak $9314$, $\sqrt{D_0}$'ın katsayısını bölerse çözer. Bu koşulu sağlayan en küçük $n$ 2329'dur [@lenstra2002].

Böylece en küçük $h$ 103 273 basamaklıdır ve en küçük sığır sayısı $50\,389\,082 \, a t^2$ olur. Amthor bunun 206 545 basamaklı olduğunu buldu. İlk dört basamağını 7766 diye verdi ama dördüncüsü yanlıştı. Sayının tamamı ilk kez 1965'te Waterloo Üniversitesi'nde Williams, German ve Zarnke tarafından hesaplandı [@williams1965]. Sayının ilk basamakları 77602714, son basamakları 55081800 olur ve dökümü 47 sayfa tutar [@lenstra2002].

Lenstra, cevabın kısa bir kapalı biçimi olduğuna dikkat çekti [@lenstra2002]. Şu sayıyı alalım:
$$
w = 300426607914281713365\sqrt{609} + 84129507677858393258\sqrt{7766},
$$
bu sayı için $w^2 = u$ olur ve $j$'inci çözümde $l = k_j$ değeri şudur:
$$
k_j = \frac{\left(w^{4658 j} - w^{-4658 j}\right)^2}{368238304} .
$$
Bu çözümdeki toplam sığır sayısı $50\,389\,082 \, k_j$ olur. Yani cevabı bir sayfaya yazılamayan bir problemin cevabı iki satıra yazılabilir. Bir denklemi çözmekle çözümünü basamaklarla yazmak arasındaki fark, Lenstra'nın derlemesinin konusudur.

::: check chk:pell-cattle
1. $(W, X, Y, Z) = (2226, 1602, 1580, 891)$ değerlerinin boğalara ilişkin üç koşulu sağladığını kontrol edin.
2. $T$ neden ancak ve ancak $8T + 1$ bir kare ise üçgenseldir?
3. $609 \cdot 7766 = 4\,729\,494$ olduğunu kontrol edin.
:::
