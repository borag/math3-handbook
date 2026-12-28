---
title: Her iki kasaba arasındaki bağlantı ne kadar güçlüdür?
source: content/C7-combinatorial-optimization/04-flows-cuts/01-fcut-opening.md
source_hash: "9f466c1f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kilometrelerin yerine kamyonlar

@sec:gopt-opening kısmındaki haritayı alın. Uzunlukları unutun. Artık her yolun bir *kapasitesi* vardır: her yönde dakikada taşıyabileceği kamyon sayısı.

| yol | AB | AC | AH | BC | BE | BH | CD | CF | DE | DG | EH | FG |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| dakikadaki kamyon sayısı | 2 | 4 | 3 | 1 | 5 | 5 | 1 | 1 | 1 | 3 | 3 | 4 |

A'dan F'ye dakikada üç kamyon gönderebilir misiniz? Okumaya devam etmeden önce deneyin. Bir çözüm A, C, F ve A, C, D, G, F ve A, H, E, D, G, F rotalarını, her birinde bir kamyonla kullanır. O zaman AC yolu iki kamyon taşır, DG ve FG de öyle. Öbür yolların hepsi en çok bir kamyon taşır.

Dört kamyon olanaksızdır. @fig:fcut-opening içindeki D, F ve G kasabalarına bakın. F'ye giden her kamyon bu gruba girmek zorundadır ve gruba yalnızca CD, CF ve DE yolları girer. Bunlar birlikte 3 kamyon taşır. *F'yi içeren ve A'yı içermeyen bir kasaba grubu, daha fazla kamyonun varamayacağının bir ispatıdır*. Böyle bir grup, kaynağı A ve kuyusu F olmak üzere, D12'deki bir [[s-t-cut|s-t kesimi]]nin kuyu tarafıdır.

İki kasaba $x$ ve $y$ için $\lambda(x, y)$, bunların tam olarak birini içeren bir grubun en küçük kapasitesi olsun. Bir grubun kapasitesi, gruptan çıkan yollar üzerinden toplamdır. Bir yol iki yönde de kullanılabilir, dolayısıyla grubun ve tümleyeninin kapasitesi aynıdır ve $\lambda(x, y) = \lambda(y, x)$'tir. Her yolun yerine, her yönde bir tane olmak üzere iki yay koyun. @thm:flw-max-flow-min-cut gereğince $\lambda(x, y)$ sayısı, $x$'ten $y$'ye dakikada gidebilen en büyük kamyon sayısıdır da. Bir yolda kamyonlar karşı karşıya gelirse ikisini de geri çevirin: akış aynı kalır ve yolun trafiği azalır.

## Yirmi sekiz soru

28 kasaba çifti vardır. Hepsi için $\lambda$ aşağıdadır.

| | B | C | D | E | F | G | H |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | 7 | 6 | 3 | 7 | 3 | 3 | 7 |
| B | | 6 | 3 | 9 | 3 | 3 | 11 |
| C | | | 3 | 6 | 3 | 3 | 6 |
| D | | | | 3 | 4 | 4 | 3 |
| E | | | | | 3 | 3 | 9 |
| F | | | | | | 5 | 3 |
| G | | | | | | | 3 |

Bir elemanı elle kontrol edin. H'deki yollar $3 + 5 + 3 = 11$, B'deki yollar $2 + 1 + 5 + 5 = 13$ kamyon taşır. Demek ki $\lambda(B, H) \le 11$'dir. Ve B'den H'ye 11 kamyon gidebilir: 5'i doğrudan yoldan, 3'ü E üzerinden, 2'si A üzerinden, biri de C ve A üzerinden. AH yolu $2 + 1 = 3$ kamyon taşır.

Tabloda 28 eleman ama yalnızca yedi farklı sayı vardır: 3, 4, 5, 6, 7, 9 ve 11. 3 sayısı 15 kez görünür. Bu, haritanın bir rastlantısı mıdır? Üç kasabaya, örneğin A, B ve D'ye bakın. Sayılar $\lambda(A, B) = 7$ ve $\lambda(A, D) = \lambda(B, D) = 3$'tür. Her üçlüde en küçük iki sayı eşittir. Nedeni şudur. $x$ ve $z$'den tam olarak birini içeren bir grup, $y$ kasabası nerede olursa olsun, $x$ ve $y$'den tam olarak birini ya da $y$ ve $z$'den tam olarak birini de içerir. Demek ki
$$ \lambda(x, z) \ge \min(\lambda(x, y), \lambda(y, z)) . $$ {#eq:fcut-ultra}
$\lambda(x, z)$ için üç sayının en küçüğünü alın. O zaman sağdaki minimum ondan büyük değildir ve öbür iki sayıdan biri ona eşittir.

## Yedi sayılı bir ağaç

@eq:fcut-ultra eşitsizliğinin şaşırtıcı bir sonucu vardır. Kasabalar arasındaki 28 bağlantının hepsini çizin ve $xy$ bağlantısına $\lambda(x, y)$ ağırlığını verin. Toplam ağırlığı en büyük olan bir $T$ kapsayan ağacı alın. $x$ ve $y$ iki kasaba olsun ve $T$'de aralarındaki yolu izleyin.

- @eq:fcut-ultra yol boyunca tekrar tekrar kullanılırsa, $\lambda(x, y)$ en az yolun en küçük ağırlığıdır.
- $\lambda(x, y)$ yoldaki bir ağırlıktan büyük olsaydı, $T$'nin bu ayrıtını $xy$ ile değiştirip daha ağır bir ağaç elde edebilirdik.

Demek ki $\lambda(x, y)$ tam olarak yolun en küçük ağırlığıdır. Sekiz kasabalı bir ağacın yedi ayrıtı vardır. *Demek ki en çok yedi farklı sayı vardır ve bir ağaç hepsini gösterir.* Bu, kapasiteli her çizge için geçerlidir: $n$ köşe için en çok $n - 1$ farklı sayı.

Böyle bir ağacın ayrıtları AB 7, AC 6, CD 3, BE 9, DG 4, FG 5 ve BH 11'dir. $\lambda(E, F)$'yi okuyun: yol E, B, A, C, D, G, F'dir, sayıları 9, 7, 6, 3, 4, 5'tir ve en küçüğü 3'tür. Ağaç daha fazlasını da gösterir. CD ayrıtını ondan çıkarın. İki parça $\{A, B, C, E, H\}$ ve $\{D, F, G\}$'dir ve ikincisi @fig:fcut-opening içindeki gruptur. @sec:fcut-gomory-hu kısmında bunun da rastlantı olmadığını göreceğiz; @fig:fcut-tree ağacı gösterir.

::: pitfall pit:fcut-weak-town (Bir kasabadaki yollar, bağlantılarını söylemez)
A'daki yollar 9, G'deki yollar 7 kamyon taşır. Ama $\lambda(A, G) = 3$'tür. $x$'teki ve $y$'deki yolların kapasitesi $\lambda(x, y)$ için bir üst sınır verir, daha fazlasını vermez.
:::

## Bu bölümün soruları

Tablo dört soru doğurur ve her birinin bu bölümde bir yeri vardır.

1. *Bir çift.* D12 en büyük akışı artırıcı yollarla buldu. Hiç yol aramayan bir yöntem var mıdır? Bu, @sec:fcut-push-relabel kısmıdır.
2. *Maliyetler.* İki plan aynı sayıda kamyonu taşıyabilir ve biri daha ucuz olabilir. En ucuzu hangisidir ve sertifikası nedir? Bu, @sec:fcut-costs kısmıdır; algoritmaları ondan sonraki iki kısım verir.
3. *Bütün çiftler.* Yukarıdaki ağaç 28 sayının hepsinden elde edildi. Onu yedi akış hesabıyla bulabilir miyiz? Bu, @sec:fcut-gomory-hu kısmıdır.
4. *Hiçbir çift.* Tablodaki en küçük sayı 3'tür. Bu, bütün gruplar arasında en zayıfının kapasitesidir. Sekiz kasabayı boş olmayan iki gruba ayırmanın $2^7 - 1 = 127$ biçimi vardır. En iyisine giden doğrudan bir yol var mıdır? Bu, @sec:fcut-global kısmıdır.

::: check chk:fcut-opening
1. $\lambda(A, B) \le 7$ olduğunu ispatlayan bir grup bulun. Hangi yollar ondan çıkar?
2. Biri $x$, $y$ ve $z$ kasabaları arasında $\lambda(x, y) = 5$, $\lambda(y, z) = 8$ ve $\lambda(x, z) = 6$ sayılarını ölçüyor. Neden bir hata vardır?
3. DE yolu kapatılıyor. A'nın satırındaki hangi sayılar değişir ve ne olur?
:::
