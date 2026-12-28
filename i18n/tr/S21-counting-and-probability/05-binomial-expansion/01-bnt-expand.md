---
title: "Parantezleri açın"
source: content/S21-counting-and-probability/05-binomial-expansion/01-bnt-expand.md
source_hash: "808a887c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S15'te $(a + b)^2$ ifadesini açmıştınız. Şimdi bir kuvvet yukarı çıkalım ve her terimin nereden geldiğini izleyelim.

## İlk kuvvetler

$(a + b)^2 = a^2 + 2ab + b^2$ ifadesini $a + b$ ile çarpın:
$$ (a + b)^3 = a^3 + 2a^2 b + ab^2 + a^2 b + 2ab^2 + b^3 = a^3 + 3a^2 b + 3ab^2 + b^3. $$
Bir kez daha $a + b$ ile çarpın:
$$ (a + b)^4 = a^4 + 4a^3 b + 6a^2 b^2 + 4ab^3 + b^4. $$
Terimlerin önündeki sayılar önce 1, 2, 1, sonra 1, 3, 3, 1, sonra 1, 4, 6, 4, 1'dir. Bunlar Pascal üçgeninin 2, 3 ve 4. satırlarıdır. Bu yöntem her kuvveti bir öncekinden verir ama $(a + b)^{10}$ için yavaştır. Bu sayıları önceden bilmek istiyoruz.

## Her parantezden bir harf

$(a + b)^3$ ifadesini üç parantezin çarpımı olarak yazın: $(a + b)(a + b)(a + b)$. Bunu açmak için birinci parantezden bir harf, ikinciden bir harf, üçüncüden bir harf alırız ve üç harfi çarparız. Bunu olası bütün yollarla yaparız ve bütün çarpımları toplarız.

Harfleri almanın her yolu, a ve b harflerinden oluşan üç harfli bir dizgidir. Örneğin $aba$ dizgisi birinci parantezden $a$, ikinciden $b$, üçüncüden $a$ alır ve $a \cdot b \cdot a = a^2 b$ çarpımını verir. @fig:bnt-tree bütün dizgileri bir ağaç olarak gösteriyor. Çarpma yoluyla sayma ilkesine göre $2 \cdot 2 \cdot 2 = 8$ dizgi vardır. Yani benzer terimler birleştirilmeden önce $(a + b)^3$, 8 çarpımın toplamıdır.

::: figure fig:bnt-tree {fig=s21-bnt-tree width=0.8}
$(a + b)(a + b)(a + b)$ için seçim ağacı. Ağaç her parantezde $a$ ya da $b$ alır. 8 uç, 8 dizgidir ve her dizgi bir çarpım verir. Bir dizgi $a^3$, üç dizgi $a^2 b$, üç dizgi $ab^2$ ve bir dizgi $b^3$ verir.
:::

Şimdi benzer terimleri birleştirin. Bir dizginin çarpımı yalnızca dizgide kaç tane $b$ harfi olduğuna bağlıdır. $aab$, $aba$ ve $baa$ dizgilerinde bir tane $b$ harfi vardır ve üçü de $a^2 b$ verir. Yani $a^2 b$ teriminin katsayısı 3'tür. Bu sayı, tam olarak bir tane $b$ içeren dizgilerin sayısıdır. Aynı biçimde $ab^2$ teriminin katsayısı, tam olarak iki tane $b$ harfi içeren dizgilerin sayısıdır ve bu da 3'tür.

::: proposition prop:bnt-strings ($(a + b)^n$ içindeki çarpımlar)
$n \ge 1$ olsun. $(a + b)^n$ ifadesini $n$ parantezin çarpımı olarak açın ve terimleri henüz toplamayın. O zaman a ve b harflerinden oluşan $n$ harfli her dizgi için bir çarpım vardır, yani $2^n$ çarpım vardır. $k$ tane b ve $n - k$ tane a harfi olan bir dizginin çarpımı $a^{n-k} b^k$'dir. Bu yüzden $(a + b)^n$ içinde $a^{n-k} b^k$ teriminin katsayısı, uzunluğu $n$ olan ve tam olarak $k$ tane b harfi içeren dizgilerin sayısıdır.
:::

::: proof
Parantezlerin çarpımını açmak şu demektir: her parantezden olası her yolla bir terim alın, aldığınız terimleri çarpın ve bütün çarpımları toplayın. $n$ parantezin her birinden bir harf almanın her yolu, uzunluğu $n$ olan bir dizgidir: dizginin $i$ numaralı harfi, $i$ numaralı parantezden aldığımız harftir. Çarpma yoluyla sayma ilkesine göre böyle $2^n$ dizgi vardır. Bir çarpımda çarpanların sırası önemli değildir, bu yüzden $k$ tane b ve $n - k$ tane a harfi olan bir dizgi $a^{n-k} b^k$ verir. Terimleri toplarken $a^{n-k} b^k$ terimi, böyle her dizgi için bir tane kazanır.
:::

::: example ex:bnt-four ($(a + b)^4$ ifadesinin $a^2 b^2$ terimi)
Uzunluğu 4 olan ve tam olarak iki tane b harfi içeren dizgiler şunlardır:
$$ aabb, \quad abab, \quad abba, \quad baab, \quad baba, \quad bbaa. $$
Bunlardan 6 tane vardır, bu yüzden $(a + b)^4$ içinde $a^2 b^2$ teriminin katsayısı 6'dır. Çarparak da böyle bulmuştuk.
:::

Demek ki “$a^{n-k} b^k$ teriminin katsayısı nedir?” sorusu bir sayma sorusudur. @thm:cmb-formula bu soruyu cevaplamıştı: $k$ tane b harfi olan bir dizgi, b harflerinin $n$ yer içindeki $k$ yeriyle belirlenir ve bunları seçmenin $\binom{n}{k}$ yolu vardır. Bir sonraki kısım bunu bir teorem olarak yazar.

::: pitfall pit:bnt-freshman (Bir toplamın kuvveti, kuvvetlerin toplamı değildir)
Birçok öğrenci $(a + b)^2 = a^2 + b^2$ ya da $(a + b)^3 = a^3 + b^3$ yazar. Sayılarla deneyin: $(1 + 1)^3 = 8$ ama $1^3 + 1^3 = 2$. Dizgiler neyin kaybolduğunu gösterir. $a^n$ ve $b^n$ terimleri $aa \dots a$ ve $bb \dots b$ dizgilerinden gelir. Geri kalan $2^n - 2$ dizgi karışık terimleri verir ve çarpımların çoğu bunlardır.
:::

::: check chk:bnt-expand
1. $(a + b)^4$ ifadesini $a + b$ ile çarpın ve $(a + b)^5$ ifadesini bulun.
2. Uzunluğu 4 olan ve tam olarak bir tane b harfi içeren dizgileri sıralayın. $(a + b)^4$ içinde $a^3 b$ teriminin katsayısı kaçtır?
3. Terimleri toplamadan önce $(a + b)^6$ ifadesinde kaç çarpım vardır? Bunların kaç tanesi $a^3 b^3$'tür?
4. $(x + 2)^2 = x^2 + 4$ eşitliği her $x$ için doğru mudur? Doğru olduğu bütün $x$ değerlerini bulun.
:::
