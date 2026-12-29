---
title: Acele etmeyen bir dizi
source: content/F13-proof-theory/06-indp-unprovable/01-indp-opening.md
source_hash: "371f465a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Pozitif bir sayı, içinde 1 ve 2'den başka hiçbir sayının geçmediği bir kuvvetler toplamı olarak yazılabilir. Onu 2 tabanında yazarız, sonra üsleri 2 tabanında yazarız, sonra üslerin üslerini, ve böyle devam ederiz. 100 için bu şunu verir:
$$ 100 = 2^6 + 2^5 + 2^2 = 2^{2^2 + 2} + 2^{2^2 + 1} + 2^2 . $$
Bu, 2 tabanında *kalıtsal yazımdır*. 3 tabanında 1 ve 2 katsayılarına, $b$ tabanında $1, \dots, b - 1$ katsayılarına izin verilir. Demek ki $26 = 3^2 \cdot 2 + 3 \cdot 2 + 2$. @fig:indp-hereditary, 100'ün yazımını bir ağaç olarak gösterir.

::: figure fig:indp-hereditary {fig=f13-indp-hereditary width=0.95}
Bir ağaç olarak 100 sayısı. Her düğüm bir kuvvetler toplamının yerine geçer, çocukları da üslerdir. Taban olarak 2 alınınca ağaç 100 sayısıdır. Taban olarak $\omega$ alınınca aynı ağaç $\omega^{\omega^\omega + \omega} + \omega^{\omega^\omega + 1} + \omega^\omega$ ordinalidir.
:::

F3'ün böyle bir yazımla yaptığı iki şeyi @eq:oar-bump ifadesinden hatırlayın. $B_b(m)$ *artırması*, $m$'yi kalıtsal $b$ tabanında yazıp her $b$'nin yerine $b + 1$ koyunca çıkan sayıdır. $o_b(m)$ ise her $b$'nin yerine $\omega$ koyunca çıkan ordinaldir. Demek ki $B_2(4) = 3^3 = 27$ ve $o_2(4) = \omega^\omega$. Şekil $o_2(100)$'ü gösterir.

## Kural

$m$'den başlayan *Goodstein dizisi*, 2 tabanındaki $m$ ile başlar (@def:oar-goodstein). Her adımda $b$ tabanı $b + 1$ olur, sayı artırılır ve sonra 1 çıkarılır. Sayı 0 olunca dizi bitmiştir.

::: example ex:indp-from-three (3'ten başlayan dizi)
2 tabanında $3 = 2 + 1$'dir. Artırma $3 + 1 = 4$ verir ve 1 çıkarınca bu 3'tür. 3 tabanında 3 sayısı $3^1$'dir. Artırılınca 4 olur, sonra yine 3 olur. 4 tabanında 3 sayısı bir basamaktır ve artırma basamaklara bir şey yapmaz.

| Taban | Sayı | Ordinal |
| --- | --- | --- |
| 2 | $3 = 2 + 1$ | $\omega + 1$ |
| 3 | $3 = 3$ | $\omega$ |
| 4 | $3$ | $3$ |
| 5 | $2$ | $2$ |
| 6 | $1$ | $1$ |
| 7 | $0$ | $0$ |

Dizi 7 tabanında biter. 5 adım atmıştır, çünkü her adım tabana 1 ekler ve ilk taban 2'dir.
:::

Biten her dizi için iki sayıyı birbirinden ayırırız. *Son taban*, 0 olan ilk terimin tabanıdır. *Adım sayısı*, son taban eksi 2'dir. 3'ten başlayınca son taban 7, adım sayısı 5'tir. Aynı biçimde, 1 ve 2 başlangıçları için, 1 ve 3 adımla, 3 ve 5 son tabanlarını bulursunuz. 0 başlangıcı için yapılacak bir şey yoktur: son taban 2'dir.

Şimdi 4 ile başlayın.

| Taban | Sayı | Bu tabanda | Ordinal |
| --- | --- | --- | --- |
| 2 | 4 | $2^2$ | $\omega^\omega$ |
| 3 | 26 | $3^2 \cdot 2 + 3 \cdot 2 + 2$ | $\omega^2 \cdot 2 + \omega \cdot 2 + 2$ |
| 4 | 41 | $4^2 \cdot 2 + 4 \cdot 2 + 1$ | $\omega^2 \cdot 2 + \omega \cdot 2 + 1$ |
| 5 | 60 | $5^2 \cdot 2 + 5 \cdot 2$ | $\omega^2 \cdot 2 + \omega \cdot 2$ |
| 6 | 83 | $6^2 \cdot 2 + 6 + 5$ | $\omega^2 \cdot 2 + \omega + 5$ |
| 7 | 109 | $7^2 \cdot 2 + 7 + 4$ | $\omega^2 \cdot 2 + \omega + 4$ |
| 8 | 139 | $8^2 \cdot 2 + 8 + 3$ | $\omega^2 \cdot 2 + \omega + 3$ |
| 9 | 173 | $9^2 \cdot 2 + 9 + 2$ | $\omega^2 \cdot 2 + \omega + 2$ |
| 10 | 211 | $10^2 \cdot 2 + 10 + 1$ | $\omega^2 \cdot 2 + \omega + 1$ |

Sayılar bu adımların her birinde yükselir ve yükselmeyi sürdürür. Üçüncü sütuna bakın. Büyük parça olan $b^2 \cdot 2$ tabanla birlikte büyür, 1 çıkarmak ise küçük uçtan yalnızca biraz alır. Son sütun başka bir hikâye anlatır. Orada tabanın hiçbir etkisi yoktur, çünkü yerinde $\omega$ durur ve bir adımın yaptığı tek şey çıkarmaktır. Ordinaller düşer.

Bu, her dizinin bittiğinin ispatının tamamıdır. @lem:oar-hereditary gereğince artırma ordinali değiştirmez ve aynı tabanda daha küçük bir sayının daha küçük bir ordinali vardır. Demek ki terimlerin ordinalleri kesin olarak azalır ve ordinaller sonsuza kadar azalamaz (@thm:oar-goodstein).

## “Sonsuza kadar” ne kadar uzundur?

4'ten başlayan dizi ne zaman biter? Sayıları değil ordinalleri sorarsak bilgisayar bunu bize söyleyebilir. $\omega^2 \cdot 2 + \omega$ ordinali 11 tabanında, $\omega^2 \cdot 2$ ise 23 tabanında gelir. Sonra iki kareden biri bozulur. Ordinalin $\omega^2$ olduğu taban
$$ 402\,653\,183 = 3 \cdot 2^{27} - 1 , $$
ve son taban
$$ 3 \cdot 2^{402\,653\,211} - 1 . $$ {#eq:indp-last-base-four}
sayısıdır. Bu sayının $121\,210\,695$ basamağı vardır. Onu daha önce gördünüz: @eq:ptot-f3-of-2 içindeki, hızlı büyüyen hiyerarşinin $F_3(2)$ değeridir. 402 653 183 sayısı $F_2(F_2(2))$'dir. Bu bir rastlantı olamaz ve sonraki kısım bunu açıklar.

Ordinallerle yapılan ispat böyle sayılar hakkında hiçbir ipucu vermez. Dizinin bittiğini söyler ve süre hakkında bir şey söylemez. Yalnızca sonlu nesnelere güvenen bir okur, ispatın yalnızca sayılarla yapılıp yapılamayacağını sorabilir. Bu kesin bir sorudur, çünkü sonlu nesnelerin bir teorisini biliyoruz: Peano aritmetiği. Geriye üç soru kalır.

- Başlangıcın bir fonksiyonu olarak son taban nedir?
- $\mathsf{PA}$, 4'ten başlayan dizinin bittiğini ispatlar mı? 100'den başlayanın? Her $m$'den başlayanın?
- Bu, garip bir dizi hakkında ilginç bir olgu mudur, yoksa başka ifadeler de aynı biçimde mi davranır?

::: check chk:indp-opening

1. 2'den başlayan Goodstein dizisini bütün tabanlar ve ordinallerle hesaplayın.
2. 19'un 2 tabanındaki ve 3 tabanındaki kalıtsal yazımları nelerdir?
3. 10 tabanında, 4'ten başlayan dizi 211'dedir. Sonraki iki terimi hesaplayın.
4. $m$'den başlayan dizi 1000 adım sonra biter. Son tabanı nedir?
:::
