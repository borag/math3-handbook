---
title: "Nesnelerin bir kısmı sıralı"
source: content/S21-counting-and-probability/02-lining-up/03-pmn-some.md
source_hash: "55961bbe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir finalde sekiz koşucu yarışıyor. İlk üç koşucu altın, gümüş ve bronz madalya alıyor. Beraberlik yoksa madalyalar koşuculara kaç farklı biçimde verilebilir?

Altın madalya 8 koşucudan herhangi birine gidebilir. Altını kazanan her koşucu için gümüş madalya, kalan 7 koşucudan herhangi birine gidebilir. Sonra bronz madalya, geriye kalan 6 koşucudan herhangi birine gidebilir. @cor:mpr-steps ile $8 \cdot 7 \cdot 6 = 336$ farklı biçim vardır. Burada 8 koşucudan yalnızca 3'ünü sıraya koyuyoruz.

::: definition def:pmn-permutation (n nesneden k nesnenin permütasyonu)
$S$, $n$ nesneden oluşan bir küme olsun ve $0 \le k \le n$ olsun. $S$'den $k$ nesnenin bir **permütasyon**u, $S$'nin birbirinden farklı $k$ nesnesinin sıralı bir listesidir.
:::

Finalin sonuçları, 8 koşucudan oluşan kümenin 3 nesnelik permütasyonlarıdır. @sec:pmn-orders kısmındaki gibi $S$'nin bir sıralaması, $S$'nin bütün $n$ nesnesinin bir permütasyonudur.

## Permütasyonların sayısı

::: theorem thm:pmn-some (Permütasyonların sayısı)
$0 \le k \le n$ olsun. $n$ nesneden oluşan bir kümenin $k$ nesnelik permütasyonlarının sayısı şudur:
$$ n \cdot (n - 1) \cdots (n - k + 1) = \frac{n!}{(n - k)!}. $$
Soldaki çarpımda $k$ çarpan vardır. $k = 0$ için bu, değeri 1 olan boş çarpımdır. Okul kitaplarında bu sayı $P(n, k)$ ile gösterilir.
:::

::: proof
Listenin $k$ yerini soldan başlayarak dolduralım. İlk $j - 1$ yerin her doldurulma biçimi için $j$. yer, henüz kullanılmamış $n - (j - 1)$ nesnenin herhangi birini alabilir. @cor:mpr-steps ile listelerin sayısı $n, n - 1, \dots, n - k + 1$ sayılarının çarpımıdır. $k = 0$ için tek bir liste vardır: boş liste.

İkinci biçim için $n!$ sayısını, $n$'den $n - k + 1$'e kadar olan çarpanların ve $n - k$'dan 1'e kadar olan çarpanların çarpımı olarak yazalım:
$$ n! = \bigl(n \cdot (n - 1) \cdots (n - k + 1)\bigr) \cdot (n - k)!. $$
Her iki tarafı $(n - k)!$ ile bölün.
:::

$k = n$ için teorem, sıralamaların sayısı olan $\frac{n!}{0!} = n!$ değerini verir. $k = 1$ için $n$ verir, çünkü bir nesnelik liste tek bir nesnedir.

Sayımın iki biçiminin kullanım yerleri farklıdır. Hesap için çarpım daha iyidir: 100 nesneden 3 nesnenin permütasyonlarının sayısı $100 \cdot 99 \cdot 98 = 970\,200$'dür ve kimsenin $100!$ hesaplamasına gerek yoktur. Faktöriyellerin bölümü ise Bölüm 3'teki gibi cebir için daha iyidir.

::: example ex:pmn-officers (Bir kulübün yöneticileri)
20 üyeli bir kulüp bir başkan, bir sekreter ve bir sayman seçiyor. Bunlar üç farklı kişidir. Kulüp bu üç görevi kaç farklı biçimde doldurabilir?

Bir sonuç, farklı 3 üyenin listesidir: önce başkan, sonra sekreter, sonra sayman. Sıra önemlidir, çünkü Ayşe başkan ve Bo sekreter olduğunda çıkan sonuç, Bo başkan ve Ayşe sekreter olduğunda çıkan sonuçla aynı değildir. @thm:pmn-some ile $20 \cdot 19 \cdot 18 = 6840$ sonuç vardır.
:::

::: example ex:pmn-digits (Rakamları farklı sayılar)
1'den 9'a kadar olan rakamlarla, hiçbir rakam tekrar etmeden kaç tane 4 basamaklı sayı yazabilirsiniz?

Bir sayı, 9 rakamdan 4 rakamın bir permütasyonudur. Demek ki $9 \cdot 8 \cdot 7 \cdot 6 = 3024$ sayı vardır. Bunu, 0 rakamına da izin verilen @ex:mpr-codes örneği ile karşılaştırın.
:::

## Sıra önemli olmadığında

::: pitfall pit:pmn-order-matters (Bir grup, bir liste değildir)
“8 koşucudan üçü bir sonraki yarışa geçiyor. Bu üçü kaç farklı biçimde seçilebilir?” Cevap 336 değildir. $\{A, B, C\}$ gibi üç koşucudan oluşan bir grup, permütasyonların listesinde 6 kez görünür: $ABC$, $ACB$, $BAC$, $BCA$, $CAB$ ve $CBA$. Bu yüzden grupların sayısı $\frac{336}{6} = 56$'dır. Permütasyonları yalnızca seçilen nesnelerin sırası önemliyse kullanın. Grupları Bölüm 3'te sayacağız.
:::

::: check chk:pmn-some
1. 5 koşucunun katıldığı bir yarışta, beraberlik olmadan ilk iki yer kaç farklı biçimde doldurulabilir?
2. 10 nesneden 2 nesnenin ve 10 nesneden 10 nesnenin permütasyonlarının sayısını hesaplayın.
3. Alfabemizin 29 harfinden, birbirinden farklı 3 harfli kaç dizgi vardır?
4. Bu sayımlardan hangisi permütasyon kullanır: (a) bir kilit için rakamları farklı 4 rakamlı şifreler, (b) bir sınıftan 3 oyunculu takımlar?
:::
