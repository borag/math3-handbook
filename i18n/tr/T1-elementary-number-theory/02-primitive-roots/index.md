---
title: Mertebeler ve ilkel kökler
source: content/T1-elementary-number-theory/02-primitive-roots/index.md
source_hash: "ab8abc61"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

2'nin kuvvetlerini 11 modülünde hesaplayın: $1, 2, 4, 8, 5, 10, 9, 7, 3, 6$; sonra $2^{10} \equiv 1$ ile liste yeniden başlar. 11 modülündeki on tersinir elemanın her biri bir kez görünür. @fig:ord-opening içindeki resimde olduğu gibi, tersinir elemanları bir saat üzerine yerleştirin ve her kuvveti bir sonrakine bağlayın. Yol her tersinir elemandan geçer ve kapanır. 3'ün kuvvetleri farklı davranır: $1, 3, 9, 5, 4$; sonra $3^5 \equiv 1$. Bunlar tersinir elemanların yalnızca yarısından geçer.

::: figure fig:ord-opening {fig=t1-ord-opening width=0.45}
11 modülünde 2'nin kuvvetleri. Her $2^k$ kuvvetinden $2^{k+1}$ kuvvetine bir ok gider. $1, 2, 4, 8, 5, 10, 9, 7, 3, 6$ yolu on tersinir elemanın hepsinden geçer ve 1'e döner; bu yüzden her tersinir eleman 2'nin bir kuvvetidir.
:::

Euler teoremine göre her $a$ tersinir elemanı için $a^{\varphi(n)} \equiv 1 \pmod n$ olur. Bu bölüm, 1 veren en küçük üssü, yani $a$'nın mertebesini arar. Mertebesi olabilecek en büyük değer olan $\varphi(n)$'ye eşit olan tersinir elemana ilkel kök denir; 2, 11 modülünde bir ilkel köktür. O zaman her tersinir eleman onun bir kuvvetidir ve üs bir logaritma gibi işler. Tersinir elemanların çarpımları üslerin toplamlarına dönüşür ve bir $x^k \equiv a$ denkliği doğrusal bir denkliğe dönüşür.

Ana teorem, hangi modüllerin ilkel kökü olduğunu söyler: 2, 4, tek sayı olan asalların kuvvetleri ve bunların iki katları. Asal modül için ispat, Bölüm 1'deki köklerin sayısına ilişkin Lagrange sınırını kullanır. Bölüm daha sonra uygulamalara geçer. İndeksler kuvvet denkliklerini çözer, bebek adım-dev adım yöntemi indeksleri hızlı hesaplar ve Diffie-Hellman anahtar değişimi, büyük asallar için indekslerin hızlı hesaplanamayacağı inancına dayanır. İlkel kökü olmayan modüller için en iyi üssü Carmichael fonksiyonu verir. $1/p$ sayısının ondalık açılımının periyodu, 10'un $p$ modülündeki mertebesidir; bu da bir yüzyıl sonra hâlâ açık olan Artin sanısına götürür.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir tersinir elemanın mertebesini hesaplamak ve mertebenin 1 veren her üssü böldüğünü kullanmak;
- bir asal modülünde her mertebeden tersinir elemanları saymak ve her asalın bir ilkel kökü olduğunu ispatlamak;
- bir sayının ilkel kök olup olmadığını test etmek ve en küçük ilkel kökü bir programla bulmak;
- hangi modüllerin ilkel kökü olduğuna karar vermek ve $2^k$ modülündeki tersinir elemanları betimlemek;
- $x^k \equiv a$ ve $a^x \equiv b$ denkliklerini indekslerle çözmek ve hangi tersinir elemanların $k$. kuvvet olduğuna karar vermek;
- yaklaşık $2\sqrt{p}$ çarpmayla bir ayrık logaritma hesaplamak ve Diffie-Hellman anahtar değişimini açıklamak;
- Carmichael fonksiyonunu ve $1/n$ sayısının ondalık açılımının periyodunu hesaplamak.

## Ön koşullar

Bölüm 1'den [[unit-mod-n|$n$ modülünde tersinir elemanlar]], [[reduced-residue-system|indirgenmiş kalan sistemleri]], [[lagrange-root-bound|polinom denklikleri için Lagrange teoremi]], bir dönüşüm olarak Çin kalan teoremi (@thm:zn-crt-map), doğrusal denklikler (@thm:zn-linear-congruence) ve [[modular-exponentiation|ardışık kare alma]] gerekir. F1, Bölüm 9'dan [[euler-phi|Euler phi fonksiyonu]] ve [[euler-theorem|Euler teoremi]] gerekir. Ayrıca [[least-common-multiple|en küçük ortak kat]] (F1, Bölüm 8) ve binom teoremi gerekir.
