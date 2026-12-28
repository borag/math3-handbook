---
title: "$2^3$'ten $2^0$'a ve $2^{-3}$'e: üs kuralları"
source: content/S15-polynomials-and-quadratic-equations/01-exponents/index.md
source_hash: "7754b46f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

0.1 mm kalınlığında bir kâğıt alın ve ikiye katlayın. Şimdi 2 kat var. Bir kez daha katlayın, 4 kat olur. 3 katlamadan sonra $2 \times 2 \times 2 = 8$ kat, 5 katlamadan sonra 32 kat olur (@fig:exp-opening). Her katlama kalınlığı iki katına çıkarır ve üst yüzün alanını yarıya indirir. $2 \times 2 \times 2 \times 2 \times 2$ çarpımını $2^5$ diye yazarız, bu yüzden $n$ katlamadan sonra kâğıdın $2^n$ katı olur.

::: figure fig:exp-opening {fig=s15-exp-opening width=1}
Defalarca yarıya katlanan bir kâğıt. (a) 0-5 katlama sonrasındaki kat sayısı: her sütun kendinden öncekinin iki katı yüksekliktedir. (b) Katlanmış kâğıdın üst yüzü: her katlama onu yarıya indirir. 3 katlamadan sonra kâğıdın $\frac{1}{8}$ kadarıdır.
:::

Şimdi geriye gidin. Kâğıdı bir kez açın, kat sayısı yarıya iner: 8'den 4'e, sonra 2'ye, sonra 1'e. İlk katlamadan önce 1 kat vardır. O hâlde “$n$ katlamadan sonra $2^n$ kat” kuralı $n = 0$ için de geçerli olacaksa, $2^0$ sayısı 0 değil, 1 olmalıdır. Üst yüzün alanı öbür yönde benzer bir hikâye anlatır. 3 katlamadan sonra kâğıdın $\frac{1}{8}$ kadarıdır, bu yüzden $\frac{1}{8}$ değerini $2^{-3}$ diye yazmak doğaldır.

Bu bölümde bu fikirleri tanımlarla açıklıyoruz. Üssü pozitif bir doğal sayı olan kuvvetlerle başlarız ve onlar için üs kurallarını ispatlarız. Sonra aynı kuralların doğru kalması için $a^0$ ve $a^{-n}$ ifadelerinin anlamını seçeriz. Sonunda 10'un kuvvetleri, büyük sayıları ve 0'a yakın küçük sayıları yazmak için bize kısa bir yol verir.

::: note {for=teachers}
Bölüm, $n \ge 1$ doğal sayısı için $a^n$ ifadesini $n$ çarpanlı bir çarpım olarak tanımlar, beş kuralı çarpanları sayarak ispatlar, sonra $a^0 = 1$ ve $a^{-n} = \frac{1}{a^n}$ tanımlarını verir. Kısım 3, bu tanımların keyfî olmadığını gösterir: çarpım kuralını koruyan tanımlar yalnızca bunlardır (@thm:exp-laws-integers). Kuralların bütün tam sayı üsleri için ispatı durumlara ayrılarak yapılır ve cildin ilk uzun ispatıdır. Durumlardan ikisi ya da üçü sınıfta çalışılırsa öğrenciler öbürlerini kendileri okuyabilir. Sık görülen hatalar şunlardır: $-3^2 = 9$ (@pit:exp-minus-square), $2^3 \cdot 2^4 = 4^7$ (@pit:exp-multiply-bases), $(a + b)^2 = a^2 + b^2$ (@pit:exp-sum-power) ve $2^{-3} = -8$ (@pit:exp-negative-sign). Birinci ve üçüncü hata kitabın geri kalanında sık sık karşımıza çıkar.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. $a^n$ biçimindeki kuvvetleri okumak ve hesaplamak, tabanı ve üssü ayırt etmek;
2. negatif bir sayının kuvvetinin işaretini bulmak ve $(-3)^2$ ile $-3^2$ ifadelerini ayırt etmek;
3. pozitif doğal sayı üsler için beş üs kuralını yazmak ve ispatlamak;
4. $a \ne 0$ için $a^0 = 1$ ve $a^{-n} = \frac{1}{a^n}$ eşitliklerinin nedenini açıklamak ve kuralları bütün tam sayı üsler için kullanmak;
5. büyük sayıları ve 0'a yakın küçük sayıları bilimsel gösterimle yazmak, bunları çarpmak ve bölmek.

## Başlamadan önce

İşaret kurallarını bilmeniz gerekir: $(-a)(-b) = ab$ ve $(-a)b = -ab$ (S10, Bölüm 5). Kesirleri, kesirlerin çarpımını ve bölümünü bilmeniz gerekir (S10, Bölüm 9). İşlem önceliğini de bilmeniz gerekir: kuvvetler çarpımlardan önce gelir (S10, Bölüm 10). $2^3 = 8$ ve $10^2 = 100$ gibi küçük tam sayı üslü kuvvetleri S10, Bölüm 10'dan biliyorsunuz. Ayrıca aritmetiğin kurallarını kullanırız: çarpmanın değişme ve birleşme özellikleri ile dağılma özelliği.
