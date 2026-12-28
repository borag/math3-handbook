---
title: Çarpımın logaritması
source: content/S18-exponentials-and-logarithms/08-laws-of-logarithms/01-logl-product.md
source_hash: "639ee54d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Girişte 512 ile 4096'yı üslerini toplayarak çarptık. Logaritma diliyle $\log_2 512 = 9$ ve $\log_2 4096 = 12$ olur, çarpımın logaritması ise $21 = 9 + 12$'dir. Yani çarpımın logaritması, logaritmaların toplamı oldu. Bu kısımda bunun her zaman doğru olduğunu ispatlayacağız.

## İki dünya

Yan yana iki dünya düşünün. Sayılar dünyasında çarparız. Üsler dünyasında toplarız. $y \mapsto b^y$ fonksiyonu bizi üslerden sayılara götürür, $x \mapsto \log_b x$ logaritması ise bizi geri getirir. $b^m \cdot b^n = b^{m+n}$ kuralı, üsler dünyasındaki bir toplamanın sayılar dünyasında bir çarpmaya dönüştüğünü söyler. @fig:logl-bridge, 2 tabanı için iki dünyayı gösteriyor.

::: figure fig:logl-bridge {fig=s18-logl-bridge width=0.9}
2 tabanı için iki dünya. Altta 3 ve 5 üsleri ile toplamları 8. Üstte $2^3 = 8$ ve $2^5 = 32$ sayıları ile çarpımları $256 = 2^8$. Yukarı oklar 2'nin kuvvetleridir, aşağı oklar ise 2 tabanına göre logaritmalardır. Altta toplamak, üstte çarpmaya karşılık gelir.
:::

Logaritma ters yöne gider, bu yüzden çarpımları toplamlara çevirmelidir. İşte kesin ifade.

::: theorem thm:logl-product (Çarpım kuralı)
$b > 0$ ve $b \ne 1$ olsun, ayrıca $x > 0$ ve $y > 0$ olsun. O zaman şu eşitlik geçerlidir:
$$ \log_b (xy) = \log_b x + \log_b y. $$
:::

::: proof
$m = \log_b x$ ve $n = \log_b y$ olsun. Logaritmanın tanımına göre $b^m = x$ ve $b^n = y$ olur. Gerçek sayı üsler için çarpım kuralına (@thm:rexp-laws) göre şu eşitlik geçerlidir:
$$ xy = b^m \cdot b^n = b^{m + n}. $$
Yani $m + n$, $b$ tabanından $xy$'yi veren üstür. Logaritmanın tanımına göre $\log_b (xy) = m + n = \log_b x + \log_b y$ olur.
:::

İspat yalnızca iki bilgiyi kullanır: logaritmanın tanımını ve üs kurallarından birini. Bu bölümdeki her ispatın kalıbı budur. Her logaritma kuralı, öbür dünyadan görülen bir üs kuralıdır.

::: example ex:logl-product-check (Sayılarla bir kontrol)
$\log_3 (9 \cdot 27)$ için çarpım kuralını kontrol edin.

Sol tarafta $9 \cdot 27 = 243 = 3^5$ olduğundan $\log_3 243 = 5$ olur. Sağ tarafta $\log_3 9 = 2$ ve $\log_3 27 = 3$ olur, $2 + 3 = 5$ eder. İki taraf da 5'tir.
:::

## İkiden çok çarpanlı kural

Çarpım kuralı ikiden fazla çarpan için de geçerlidir. Üç pozitif çarpan için şu eşitlik geçerlidir:
$$ \log_b (xyz) = \log_b (xy) + \log_b z = \log_b x + \log_b y + \log_b z. $$
Kuralı iki kez kullandık: önce $xy$ ve $z$ çarpanları için, sonra $x$ ve $y$ için. Aynı biçimde, $k$ tane pozitif sayının çarpımının logaritması, bu sayıların logaritmalarının toplamıdır.

::: example ex:logl-split (Bir sayıyı parçalamak)
$\log 2 \approx 0.3010$ ve $\log 3 \approx 0.4771$ verilmiş. Hesap makinesi kullanmadan $\log 6$, $\log 18$ ve $\log 600$ değerlerini bulun.

Her sayıyı, logaritması bilinen çarpanlara ayırırız. $6 = 2 \cdot 3$ olduğundan $\log 6 \approx 0.3010 + 0.4771 = 0.7781$ olur. $18 = 2 \cdot 3 \cdot 3$ olduğundan $\log 18 \approx 0.3010 + 2 \cdot 0.4771 = 1.2552$ olur. $600 = 6 \cdot 100$ ve $\log 100 = 2$ olduğundan $\log 600 \approx 2.7781$ olur.
:::

Son örnek, onluk logaritmanın bir özelliğini gösterir. Bir sayıyı 10 ile çarpmak logaritmasına 1 ekler, çünkü $\log 10 = 1$'dir. Bu yüzden 6, 60, 600 ve 6000 sayılarının logaritmaları $0.7781$, $1.7781$, $2.7781$ ve $3.7781$'dir. Yalnızca tam kısım değişir. @sec:logl-tables bu özelliği logaritma tabloları için kullanır.

## Çarpan bir cetvel

@fig:logl-ruler, her $x$ sayısının sol uçtan $\log x$ uzaklığında durduğu bir cetveli gösteriyor. Logaritması 1 olan sayı için 10 cm alınmıştır. 1 sayısı 0'da durur, çünkü $\log 1 = 0$'dır. 2 sayısı 3.01 cm'de, 3 sayısı 4.77 cm'de durur. Çarpım kuralına göre 6'nın uzaklığı bu iki uzaklığın toplamıdır. Yani bu cetvelde iki sayıyı, iki uzunluğu uç uca koyarak çarparız.

::: figure fig:logl-ruler {fig=s18-logl-ruler width=1}
1'den 10'a logaritmik ölçekli bir cetvel. Her $x$ sayısı, 1 işaretinden $10 \log x$ cm uzaklıkta durur. 1'den 2'ye uzunluk ile 1'den 3'e uzunluk birlikte 1'den 6'ya uzunluğu verir, çünkü $\log 2 + \log 3 = \log 6$'dır.
:::

Bu cetveldeki işaretler eşit aralıklı değildir. 1 ile 2 arasındaki boşluk, 9 ile 10 arasındakinden geniştir. Ama eşit oranlar eşit boşluklar verir: 1'den 2'ye, 2'den 4'e ve 4'ten 8'e boşluk aynıdır, 3.01 cm, çünkü her adım 2 ile çarpar. Bölüm 11 bu türden ölçekleri ses ve depremler için kullanır.

## 1'in ve bir sayının çarpmaya göre tersinin logaritması

Çarpım kuralından iki özel durum çıkar. $b^0 = 1$ olduğundan $\log_b 1 = 0$'dır. Şimdi çarpım kuralında $y = \frac{1}{x}$ alın:
$$ \log_b x + \log_b \frac{1}{x} = \log_b \left(x \cdot \frac{1}{x}\right) = \log_b 1 = 0. $$

::: proposition prop:logl-reciprocal (Çarpmaya göre tersin logaritması)
$b > 0$ ve $b \ne 1$ olsun, ayrıca $x > 0$ olsun. O zaman $\log_b \dfrac{1}{x} = -\log_b x$ olur.
:::

::: proof
Yukarıdaki hesap $\log_b x + \log_b \frac{1}{x} = 0$ verir. İki taraftan $\log_b x$ çıkarın.
:::

Böylece $\log_2 \frac{1}{8} = -3$ ve $\log 0.01 = -2$ olur. Taban 1'den büyükse 0 ile 1 arasındaki bir sayının logaritması negatiftir, çünkü onun çarpmaya göre tersi 1'den büyüktür ve logaritması pozitiftir.

::: check chk:logl-product
1. $\log_2 (16 \cdot 32)$ için çarpım kuralını kontrol edin.
2. $\log 2 \approx 0.3010$ ve $\log 3 \approx 0.4771$ verilmiş. $\log 12$ ve $\log 0.5$ değerlerini bulun.
3. $\log_5 4 + \log_5 6.25$ ifadesini bir doğal sayı olarak yazın.
4. @fig:logl-ruler içindeki cetvelde 4 işareti, 1 işaretinden ne kadar uzaktadır? Neden 2 işaretinin iki katı kadar uzaktadır?
:::
