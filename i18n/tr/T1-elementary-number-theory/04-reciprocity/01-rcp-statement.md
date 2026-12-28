---
title: Yasa ve kullanımı
source: content/T1-elementary-number-theory/04-reciprocity/01-rcp-statement.md
source_hash: "de0fa32e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 3, $\left(\frac{a}{p}\right)$ değerini $a$'nın tek bir kuvvetiyle hesapladı. Bu işlem $p$ modülünde yaklaşık $2 \log_2 p$ çarpma gerektirir ve örüntü hakkında hiçbir şey söylemez: hangi $p$ asalları için 3 bir karedir? @fig:qres-pattern içindeki resim, satırlarda açık bir kural göstermez. Bu kısımdaki yasa kuralı verir.

::: theorem thm:rcp-reciprocity (Karesel karşılıklılık)
$p$ ve $q$ birbirinden farklı ve tek sayı olan asallar olsun. O zaman
$$
\left(\frac{p}{q}\right) \left(\frac{q}{p}\right) = (-1)^{\frac{p-1}{2} \cdot \frac{q-1}{2}}.
$$
Yani $p \equiv 1$ ya da $q \equiv 1 \pmod 4$ iken $\left(\frac{q}{p}\right) = \left(\frac{p}{q}\right)$, $p \equiv q \equiv 3 \pmod 4$ iken $\left(\frac{q}{p}\right) = -\left(\frac{p}{q}\right)$ olur.
:::

::: lean thm:rcp-reciprocity
:::

Bu önermeye **karesel karşılıklılık yasası** (law of quadratic reciprocity) denir. $\frac{p-1}{2} \cdot \frac{q-1}{2}$ üssü ancak ve ancak iki çarpan da tek sayı ise, yani $p \equiv q \equiv 3 \pmod 4$ ise tek sayıdır. Bu, ikinci biçimi verir. @sec:rcp-lattice ve @sec:rcp-gauss-proof yasayı iki yolla ispatlar. Burada onu kullanırız. @fig:rcp-table içindeki resim, 50'nin altındaki asallar için $\left(\frac{p}{q}\right)$ sembollerini gösterir: tablo simetriktir, yalnızca ikisi de $\equiv 3 \pmod 4$ olan asal çiftlerinde işaret değiştirir.

::: figure fig:rcp-table {fig=t1-rcp-table width=0.75}
50'nin altındaki ve tek sayı olan $p$ (satır) ve $q$ (sütun) asalları için $\left(\frac{p}{q}\right)$ sembolü: $+1$ için koyu kare, $-1$ için açık kare. Köşegene göre yansıtılınca tablo değerlerini korur, yalnızca $p \equiv q \equiv 3 \pmod 4$ olan (çerçeveli) hücrelerde değerler değişir.
:::

Kısa bir biçim çoğu zaman işe yarar. Tek sayı olan bir $q$ asalı için $q^* = (-1)^{(q-1)/2} q$ alın. Böylece $q \equiv 1 \pmod 4$ için $q^* = q$, $q \equiv 3 \pmod 4$ için $q^* = -q$ olur. O zaman her iki durumda $q^* \equiv 1 \pmod 4$ olur ve şu eşitlik sağlanır:
$$
\left(\frac{q^*}{p}\right) = \left(\frac{-1}{p}\right)^{\frac{q-1}{2}} \left(\frac{q}{p}\right) = (-1)^{\frac{p-1}{2} \cdot \frac{q-1}{2}} \left(\frac{q}{p}\right) = \left(\frac{p}{q}\right).
$$

## Yasayla hesaplama

$\left(\frac{a}{p}\right)$ değerini hesaplamak için $a$'yı $p$ modülünde indirgeyin, çarpanlarına ayırın ve @prop:qres-multiplicative önermesini kullanın. $-1$ ve $2$ çarpanlarını @thm:qres-supplements verir. Tek sayı olan her $q$ asal çarpanı için yasa, $\left(\frac{q}{p}\right)$ yerine $\pm\left(\frac{p}{q}\right)$ koyar ve $p$, daha küçük olan $q$ modülünde indirgenebilir. Sayılar küçülene kadar tekrarlayın.

::: example ex:rcp-219
219, 383 asalı modülünde bir kare midir? Burada $219 = 3 \cdot 73$. $383 \equiv 3 \pmod 4$ ve $3 \equiv 3 \pmod 4$ olduğundan yasa şunu verir:
$$
\left(\frac{3}{383}\right) = -\left(\frac{383}{3}\right) = -\left(\frac{2}{3}\right) = 1.
$$
$73 \equiv 1 \pmod 4$ ve $383 = 5 \cdot 73 + 18$ olduğundan
$$
\left(\frac{73}{383}\right) = \left(\frac{383}{73}\right) = \left(\frac{18}{73}\right) = \left(\frac{2}{73}\right)\left(\frac{3}{73}\right)^2 = 1,
$$
çünkü $73 \equiv 1 \pmod 8$. Böylece $\left(\frac{219}{383}\right) = 1$ olur ve 219, 383 modülünde bir karedir. Yasa, kökün hangi sayı olduğunu söylemez; Tonelli-Shanks algoritması bir kök bulur.
:::

Yöntem $a$'nın çarpanlarını gerektirir. @sec:rcp-jacobi bu gereksinimi Jacobi sembolüyle ortadan kaldırır.

## a hangi asallar modülünde karedir

Yasa, $p$'nin birçok sayı modülündeki sınıfı hakkındaki bir soruyu, $p$'nin tek bir sayı modülündeki sınıfı hakkındaki bir soruya çevirir.

::: proposition prop:rcp-three-five (3 ve 5 ne zaman karedir)
$p$ bir asal olsun.

1. $p > 3$ için ancak ve ancak $p \equiv \pm 1 \pmod{12}$ ise $\left(\frac{3}{p}\right) = 1$ olur.
2. $p \neq 2, 5$ için ancak ve ancak $p \equiv \pm 1 \pmod 5$ ise $\left(\frac{5}{p}\right) = 1$ olur.
:::

::: proof
1. $3^* = -3$ olduğundan $\left(\frac{-3}{p}\right) = \left(\frac{p}{3}\right)$ olur ve bu sembol ancak ve ancak $p \equiv 1 \pmod 3$ ise 1'dir. Ayrıca $\left(\frac{3}{p}\right) = \left(\frac{-1}{p}\right)\left(\frac{p}{3}\right)$ olur. Bu çarpım, $p \equiv 1 \pmod 4$ ve $p \equiv 1 \pmod 3$ iken ya da $p \equiv 3 \pmod 4$ ve $p \equiv 2 \pmod 3$ iken 1'dir. Çin kalan teoremi gereğince bunlar $p \equiv 1$ ve $p \equiv 11 \pmod{12}$ durumlarıdır.
2. $5 \equiv 1 \pmod 4$ olduğundan $\left(\frac{5}{p}\right) = \left(\frac{p}{5}\right)$ olur. 5 modülünde kareler 1 ve 4'tür.
:::

Aynı yol her $a$ için işler. $a$'yı, $q_i$ tek sayı olan asallar olmak üzere, $\pm 2^e q_1 \cdots q_r$ biçiminde yazın. $\left(\frac{\pm 1}{p}\right)$ çarpanı $p$'nin 4 modülündeki sınıfına, $\left(\frac{2}{p}\right)$ çarpanı $p$'nin 8 modülündeki sınıfına, $\left(\frac{q_i}{p}\right) = \left(\frac{-1}{p}\right)^{(q_i-1)/2} \left(\frac{p}{q_i}\right)$ çarpanı ise $p$'nin $4 q_i$ modülündeki sınıfına bağlıdır. Böylece $\left(\frac{a}{p}\right)$ yalnızca $p$'nin $4|a|$ modülündeki sınıfına bağlıdır. Euler yasayı bu biçimiyle, $x^2 - a$ ifadesini bölen asalların tablolarından buldu.

## Tarihçe

Euler yasayı 1740'larda tablolardan buldu ve 1783'te basılan bir makalede ifade etti. Legendre onu 1785'te, kendi sembolüyle de 1798 tarihli *Essai* kitabında ifade etti [@legendre1798]. İspatları, aritmetik dizilerdeki asallar hakkında ispatlayamadığı olgulara dayanıyordu. Gauss yasayı öğrenciyken kendi başına buldu. 8 Nisan 1796'da, on sekiz yaşında ispatladı ve ispatı 1801 tarihli *Disquisitiones Arithmeticae* kitabında bastırdı [@gauss1801]. Orada ona temel teorem dedi. Aynı kitapta ikinci bir ispat ve sonraki yıllarda altı ispat daha verdi.

@fig:rcp-history içindeki resim, ispatlardan bazılarını gösterir. Eisenstein'ın 1844 tarihli ispatı [@eisenstein1844], @sec:rcp-lattice içindeki kafes noktalı ispattır. @sec:rcp-gauss-proof içindeki Gauss toplamlı ispat, Gauss'un dördüncü ve altıncı ispatlarının fikrini izler. Lemmermeyer'in 2000 tarihli kitabı yayımlanmış 196 ispat sıralar [@lemmermeyer2000] ve listesi 2015'e kadar 300'ü aştı. Bunların birçoğu birbirinden çok az farklıdır ama yasa yeni fikirleri çekmeyi sürdürür. Yasanın daha yüksek kuvvetlere ve sayı cisimlerine genellemeleri, yirminci yüzyılın sınıf cismi teorisine götürür.

::: figure fig:rcp-history {fig=t1-rcp-history width=0.95}
Euler'in ifadesinden Lemmermeyer'in ispat sayısına kadar karesel karşılıklılık yasasının zaman çizelgesi.
:::

::: check chk:rcp-statement
1. $\left(\frac{13}{17}\right)$, $\left(\frac{7}{19}\right)$ ve $\left(\frac{-46}{17}\right)$ değerlerini yasayla hesaplayın.
2. 30, 71 asalı modülünde bir kare midir?
3. Hangi $p$ asalları için $-3$, $p$ modülünde bir karedir? Cevabı $p$'nin bir sınıfı olarak verin.
:::
