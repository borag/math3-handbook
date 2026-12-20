---
title: Parçadan bütüne
source: content/S9-ratio-and-rate/06-percent/04-whole-from-a-part.md
source_hash: "7ce26d79"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir okulda öğrencilerin %30'u okula yürüyerek gidiyor ve yürüyerek giden 42 öğrenci var. Okulda kaç öğrenci var? Burada bir parçayı ve onun yüzdesini biliyorsunuz, bütünü bulmanız gerekiyor. Yüzde şeridinde geriye doğru çalışabilirsiniz.

## Şeritte geriye doğru çalışmak

@fig:pct-whole içindeki resim yüzde şeridini gösteriyor. 42 parçası %30'un altındadır, %100'ün altındaki bütün ise bilinmeyendir.

::: figure fig:pct-whole {fig=s9-pct-whole width=1}
Parçadan bütüne. Öğrencilerin %30'u 42 öğrencidir. %10, %30'un üçte biridir, yani 42'nin üçte biridir ve bu 14 eder. %100'ün altındaki bütün, 14'lük 10 adımdır.
:::

%10'a gidin: %30, %10'luk 3 adımdır, bu yüzden bir adım $42 \div 3 = 14$ öğrencidir. Bütün, %10'luk 10 adımdır, yani $10 \times 14 = 140$ öğrencidir. Kontrol edin: 140'ın %30'u $0.3 \times 140 = 42$ eder.

@fig:pct-table içindeki [[ratio-table]] aynı hamleleri gösteriyor. Şerit kalabalık olacaksa tablo işe yarar.

::: figure fig:pct-table {fig=s9-pct-table width=0.8}
Aynı problem bir oran tablosunda. %30'dan %10'a gitmek için iki satırı da 3'e bölün, sonra %10'dan %100'e gitmek için iki satırı da 10 ile çarpın.
:::

## Kural

::: proposition prop:pct-whole (Parçadan bütüne)
$a$ parçası, $w$ bütününün $\%p$'si olsun ve $p$ sıfırdan büyük olsun. O zaman $w = a \times \tfrac{100}{p}$ olur, bu da $a \div \tfrac{p}{100}$ demektir.
:::

::: proof
@prop:pct-of gereğince $a = \tfrac{p}{100} \times w$ olur. İki tarafı $\tfrac{100}{p}$ ile çarpın: $a \times \tfrac{100}{p} = \tfrac{100}{p} \times \tfrac{p}{100} \times w = w$. $\tfrac{100}{p}$ ile çarpmak, $\tfrac{p}{100}$'e bölmekle aynıdır, bu yüzden ikinci biçim de çıkar.
:::

Okul için: $w = 42 \times \tfrac{100}{30} = 42 \div 0.3 = 140$. Şeridin adımları aynı şeyi iki hamlede yapar: 3'e bölün, sonra 10 ile çarpın.

::: example ex:pct-whole-1 (Bir su deposu)
Bir depo %40 dolu ve içinde 18 L su var. Depo doluyken içinde kaç litre su olur?

Şeritte %40'ın üstünde 18 L vardır. %10, %40'ın dörtte biridir, yani $18 \div 4 = 4.5$ L eder. Dolu depo 10 adımdır: $10 \times 4.5 = 45$ L. Kuralla: $18 \div 0.4 = 45$ L.
:::

::: example ex:pct-whole-2 (Geriye kalan parça)
Leo bir kitabın %65'ini okudu ve okuyacağı 84 sayfa kaldı. Kitap kaç sayfa?

Geriye kalan sayfalar kitabın $\%(100 - 65) = \%35$'idir. Yani %35, 84 sayfadır. %5, %35'in yedide biridir, yani $84 \div 7 = 12$ sayfa eder. Kitap %5'lik 20 adımdır, bu yüzden $20 \times 12 = 240$ sayfadır. Kontrol edin: 240'ın %65'i 156 eder ve $156 + 84 = 240$.
:::

@ex:pct-whole-2 örneğinde, hikâyedeki sayı, Leo'nun okuduğu sayfalara değil, geriye kalan sayfalara aittir. Geriye doğru çalışmadan önce her sayıyı kendi yüzdesiyle eşleştirin.

::: pitfall pit:pct-wrong-whole (Parçanın yüzdesini almayın)
Öğrencilerin %30'u yürüyerek gidiyor ve yürüyerek giden 42 öğrenci var. Mai 42'nin %30'unu buluyor, yani 12.6'yı, ve bunu 42'ye ekliyor. Bu yanlıştır: 42 parçadır, bütün değildir, bu yüzden %30'unu alacağınız sayı değildir. Bütün bilinmiyor. Geriye doğru çalışın: %10'luk bir adım $42 \div 3 = 14$'tür ve bütün $10 \times 14 = 140$'tır. Bir kontrol işe yarar: yüzde 100'den küçükse bütün, parçadan büyük olmalıdır.
:::

::: check chk:pct-whole
1. Bir sayının %20'si 15'tir. Sayı kaçtır?
2. Bir sürahi %60 doluyken içinde 1.2 L var. Doluyken içinde kaç litre olur?
3. Bir sınavda Mai puanların %75'ini aldı ve 10 puan kaybetti. Sınav kaç puan üzerindendi?
:::
