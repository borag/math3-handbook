---
title: Yazılamayacak kadar uzun sayılar
source: content/F13-proof-theory/09-bounded-arithmetic/01-barm-opening.md
source_hash: "f15705f6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x$'ten başlar ve yalnızca toplayıp çarpabilirseniz bir sayı ne kadar büyüyebilir? Büyüklüğü çok artar, ama basamak sayısı küçük kalır. Büyüklük ile uzunluk arasındaki bu fark, bölümün konusudur.

## Uzunluklar

Bu kısımda, kâğıt üzerindeki gibi, ondalık basamakları sayıyoruz. $x$'in beş basamağı olsun. O zaman $x \cdot x$'in en çok on basamağı vardır. $x \cdot x \cdot x$ çarpımının en çok on beş basamağı vardır ve iki sayının toplamının basamak sayısı, uzun olanınkinden en çok bir fazladır. Demek ki $x$'ten $+$ ve $\cdot$ ile yapılan bir terimin uzunluğu, en çok $x$'in uzunluğunun sabit bir katı artı bir sabittir. Sabitler terime bağlıdır, $x$'e bağlı değildir.

Peki $2^x$? $x = 99\,999$ için 30 103 basamağı vardır. On basamaklı bir $x$ için üç milyardan fazla basamağı olabilir. Bunu hiçbir sabit çarpan açıklamaz.

::: example ex:barm-lengths (Dört sayı)
Sonraki kısımlardan başlayarak *ikili* basamakları sayacağız, çünkü makineler öyle yapar. Burada $x$'in üç değeri için iki sayım da vardır. $x \mathbin{\#} x$ sayısı yenidir. Bu, $n$, $x$'in ikili basamaklarının sayısı olmak üzere $2^{n \cdot n}$'dir ve onu neden istediğimizi @sec:barm-smash açıklar.

| $x$ | şu sayının basamakları: | $x$ | $x \cdot x$ | $x \mathbin{\#} x$ | $2^x$ |
| --- | --- | --- | --- | --- | --- |
| 5 | ikili | 3 | 5 | 10 | 6 |
| | ondalık | 1 | 2 | 3 | 2 |
| 99 | ikili | 7 | 14 | 50 | 100 |
| | ondalık | 2 | 4 | 15 | 30 |
| 99 999 | ikili | 17 | 34 | 290 | 100 000 |
| | ondalık | 5 | 10 | 87 | 30 103 |

$x = 5$ için dört sayının en büyüğü $x \mathbin{\#} x$'tir. $x = 99$ için bu değişmiştir.
:::

290 basamaklı sayılarla uzun bölmeyi ya da çarpmayı birkaç yaprak kâğıtta yapabilirsiniz. 30 103 basamakta vazgeçerdiniz ve biraz daha büyük bir $x$ için bir bilgisayar da vazgeçmek zorundadır.

## Zayıf bir teori $2^x$'ten söz edebilir mi?

Şimdi, terimleri yalnızca $+$ ve $\cdot$ ile yapılan bir teori düşünün. Bu teori $2^x$'ten söz edebilir mi? Burada iki soru vardır ve cevapları farklıdır.

Birincisi *söylemekle* ilgilidir. Ancak ve ancak $y = 2^x$ ise doğru olan bir formül var mıdır? Burada, her niceleyicinin bir sınırı olması gerekse bile, cevap evettir (@sec:barm-parikh). Biri size hem $x$'i hem $y$'yi verirse $y$'nin doğru kuvvet olup olmadığını kontrol edebilirsiniz ve kontrolün gerektirdiği bütün sayılar $x$ ve $y$'nin bir terimiyle sınırlıdır.

İkincisi *ispatlamakla* ilgilidir. Teori, her $x$ için böyle bir $y$'nin var olduğunu ispatlayabilir mi? $\theta$'nın sınırlı olduğu bütün $\exists y \, \theta$ formülleri için tümevarımı varsa, @ex:frag-witness-power içinde gördüğümüz gibi, ispatlayabilir. Şimdi bir tümevarımdaki her formülün, niceleyicilerinin her biri için bir sınırı olması gerektiğini varsayalım. Bir tümevarımda $2^x$'ten söz etmek için ona bir sınır gerekir ve yeterince büyük bir terimimiz yoktur. Bu, bir ispat olmadığını henüz göstermez, çünkü başka bir ispat $2^x$'e dolaylı bir yoldan ulaşabilirdi. Sonraki kısımdaki Parikh teoremi bütün dolaylı yolları bir kerede dışlar.

## Bu bölümün teorileri

Böyle tümevarımları olan bir teoriye **sınırlı aritmetik** (bounded arithmetic) teorisi denir. Bunlardan koca bir merdivenle karşılaşacağız. İlk üçü şunlardır. Son sütun, teori bir sayının $n$ basamaklı her $x$ için var olduğunu ispatlarsa sayının ne kadar uzun olabileceğini söyler.

| Teori | Semboller | Tümevarım | Hangi formüller için | Değerlerin uzunluğu |
| --- | --- | --- | --- | --- |
| $\mathsf{I}\Delta_0$ | $0, S, +, \cdot$ | $x$'ten $x + 1$'e | bütün sınırlı formüller | en çok $c \cdot n + c$ |
| $\mathsf{S}^1_2$ | polinom zamanlı fonksiyonlar | $x$'in yarısından $x$'e | $\exists y \le t \; B$ | en çok $n$'nin bir polinomu |
| $\mathsf{T}^1_2$ | polinom zamanlı fonksiyonlar | $x$'ten $x + 1$'e | $\exists y \le t \; B$ | en çok $n$'nin bir polinomu |

Son iki satırda $B$, niceleyicisiz bir formüldür. $\mathsf{I}\Delta_0$'da daha eski fikir vardır: bütün niceleyicileri sınırlayın ve geriye kalan her tümevarıma izin verin. Öbür iki teori niceleyicilerin sayısını da sınırlar. Birbirlerinden yalnızca bir şeyde, tümevarımın tırmanma biçiminde ayrılırlar. Adım sayısı burada devreye girer: $\mathsf{S}^1_2$, $n$ basamaklı bir sayı için $n$ adım gerektirir, $\mathsf{T}^1_2$ ise neredeyse $2^n$ adım gerektirebilir.

Bu dört sayının yanında bir fonksiyon da bölüm boyunca bize eşlik edecek. Bu, tam sayı karekök, yani $y \cdot y \le x$ olan en büyük $y$'dir. Değeri kısadır, bu yüzden uzunluk sorun değildir. Ama sırayla $y = 0, 1, 2, \dots$ değerlerini denerseniz süre bir sorundur. 100 ondalık basamaklı bir $x$ için yaklaşık $10^{50}$ sayı denemeniz gerekirdi. $\mathsf{S}^1_2$'de karekökün var olduğunun bir ispatını bulacak ve ondan hızlı bir program okuyacağız.

::: check chk:barm-opening

1. $x$ sayısının beş ondalık basamağı vardır. $(x \cdot x + x) \cdot x$'in en çok kaç basamağı olabilir?
2. @ex:barm-lengths içindeki ilk satır, büyük $x$'ler için $2^x$'in $x \mathbin{\#} x$'ten uzun olduğu iddiasıyla neden çelişmez?
3. Bir algoritma 0'dan $\sqrt{x}$'e kadar bütün sayıları dener. Adımlarının sayısı $x$'in bir polinomuyla sınırlı mıdır? $x$'in basamak sayısının bir polinomuyla sınırlı mıdır?
:::
