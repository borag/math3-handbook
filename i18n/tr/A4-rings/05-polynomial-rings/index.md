---
title: Polinom halkaları ve Gauss lemması
source: content/A4-rings/05-polynomial-rings/index.md
source_hash: "422cc4ed"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tam sayı katsayılı $f = 6x^2 + 10x + 15$ ve $g = 10x + 3$ polinomlarını alın. Hiçbir asal sayı $f$'nin bütün katsayılarını bölmez: $2$ asalı $15$'i, $3$ asalı $10$'u, $5$ asalı $6$'yı bölmez. Hiçbir asal sayı $g$'nin iki katsayısını birden bölmez. Çarpımları
$$ fg = 60x^3 + 118x^2 + 180x + 45 , $$
olur ve yine hiçbir asal sayı dört katsayının hepsini bölmez. Bu bir rastlantı değildir. Bir $p$ asalı modülünde indirgeyin. $\bar f$ ve $\bar g$ indirgemeleri sıfır değildir ve $\mathbb{F}_p[x]$ bir tamlık bölgesidir, bu yüzden $\bar f \bar g \neq 0$ olur. @fig:pring-opening içindeki resim, $p = 2$, $3$ ve $5$ için üç indirgemeyi gösteriyor.

::: figure fig:pring-opening {fig=a4-pring-opening width=0.9}
$f = 6x^2 + 10x + 15$, $g = 10x + 3$ ve $fg$ polinomları, her asal için bir satır olacak biçimde $2$, $3$ ve $5$ modülünde okunmuş. Her hücre bir katsayının o asal modülündeki değerini tutar ve boyalı hücreler sıfır değildir. Her asal, $f$ içinde ve $g$ içinde boyalı bir hücre bırakır, bu yüzden $fg$ içinde de bir tane bırakır.
:::

Bu, Gauss lemmasıdır: iki ilkel polinomun çarpımı ilkeldir. Lemma bu bölümün ana aracıdır. Onunla bir polinomun $\mathbb{Z}$ üzerindeki ve $\mathbb{Q}$ üzerindeki çarpanlara ayrılışlarını karşılaştırırız ve $R$'de çarpanlara ayırma tek türlüyse $R[x]$'te de tek türlü olduğunu ispatlarız. Böylece $\mathbb{Z}[x]$ ve $F[x, y]$, esas ideal bölgesi olmadıkları hâlde tek türlü çarpanlama bölgeleridir.

Bölüm, bir $R$ değişmeli halkası üzerindeki $R[x]$ polinom halkasıyla başlar. Derece, tersinir elemanlar ve $R[x]$'ten çıkan dönüşümler incelenir. Kalanlı bölme, monik bir bölen için her değişmeli halkada işler ve bir tamlık bölgesi üzerinde bir polinomun kökleri derecesinden fazla olmaz. Sonra çok değişkenli polinomlar gelir. İkinci yarı, bir tek türlü çarpanlama bölgesi üzerinde bir polinomun içeriğini tanımlar, Gauss lemmasını ve $R[x]$'in bir tek türlü çarpanlama bölgesi olduğu teoremini ispatlar. Bölüm, okul ciltlerindeki rasyonel kök teoreminin genel biçimiyle biter.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir $R$ değişmeli halkası üzerinde $R[x]$ içinde hesap yapmak, derece kuralını ve sıfır bölenli halkalarda bu kuralın bozulmasını kullanmak;
- bir $R$ tamlık bölgesi için $R[x]$'in tersinir elemanlarını bulmak ve $R[x]$'ten çıkan bir homomorfizmayı $x$'teki değerle tanımlamak;
- herhangi bir değişmeli halka üzerinde monik bir polinomla bölmek ve orada kalan teoremini ve çarpan teoremini kullanmak;
- bir tamlık bölgesi üzerinde bir polinomun köklerini saymak ve $\mathbb{Z}/8$ üzerinde dereceden fazla kök bulmak;
- çok değişkenli polinomlarla çalışmak ve $F[x, y]$ içindeki $(x, y)$ idealinin esas olmadığını göstermek;
- bir tek türlü çarpanlama bölgesi üzerinde bir polinomun içeriğini ve ilkel kısmını hesaplamak;
- Gauss lemmasını ispatlamak ve bir çarpanlara ayırmayı $(\operatorname{Frac} R)[x]$ içinden $R[x]$ içine taşımak;
- $R$ bir tek türlü çarpanlama bölgesi ise $R[x]$'in de öyle olduğunu ispatlamak ve tam sayı katsayılı bir polinomun rasyonel köklerini bulmak.

## Ön koşullar

Bölüm 1 ile 3'ten [[commutative-ring|değişmeli halkaları]], [[ring-unit|tersinir elemanları]], [[nilpotent-element|nilpotent elemanları]], [[ring-homomorphism|halka homomorfizmalarını]], [[ideal|idealleri]], [[principal-ideal|esas idealleri]], [[quotient-ring|bölüm halkalarını]], [[integral-domain|tamlık bölgelerini]] ve [[field-of-fractions|kesirler cismini]] bilmeniz gerekir. Bölüm 4'ten [[irreducible-element|indirgenemez]] ve [[prime-element|asal elemanları]], [[associate-elements|ilişkili elemanları]], [[ring-gcd|en büyük ortak böleni]] ve [[unique-factorization-domain|tek türlü çarpanlama bölgelerini]] bilmeniz gerekir. Okul ciltlerinden bir polinomun derecesini ve baş katsayısını, uzun bölmeyi, çarpan teoremini ve rasyonel kök teoremini (S17) bilmeniz gerekir. A2, Bölüm 5'ten bir cisim üzerindeki [[irreducible-polynomial|indirgenemez polinomları]] bilmeniz gerekir.
