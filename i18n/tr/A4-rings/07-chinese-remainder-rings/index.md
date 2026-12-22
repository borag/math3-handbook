---
title: Halkalar için Çin kalan teoremi
source: content/A4-rings/07-chinese-remainder-rings/index.md
source_hash: "f55609e7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$0, 1, \dots, 14$ sayılarının on beşini de üç satırlı ve beş sütunlu bir ızgaranın hücrelerine yazın. $k$ sayısının satırı onun $3$ modülündeki kalanı, sütunu da $5$ modülündeki kalanıdır. O zaman her hücrede tek bir sayı bulunur. Bu, F1'deki Çin kalan teoremidir (@thm:chinese-remainder): $15$ modülünde bir sınıf, $3$ modülünde ve $5$ modülünde birer sınıftan oluşan bir çiftle aynı şeydir. @fig:rcrt-opening içindeki resim ızgarayı gösteriyor.

::: figure fig:rcrt-opening {fig=a4-rcrt-opening width=0.8}
$\mathbb{Z}/15$ içindeki on beş sınıf, her biri kalan çiftinin hücresinde. Satırlar $3$ modülündeki kalanlar, sütunlar $5$ modülündeki kalanlardır. Gölgeli iki hücre, kalanları $(1, 0)$ olan $10$ sayısını ve kalanları $(0, 1)$ olan $6$ sayısını içerir.
:::

Izgara çarpımları da korur. $k\ell$ çarpımının kalanları, $k$ ile $\ell$ sayılarının kalanlarının çarpımlarıdır. Yani $\mathbb{Z}/15$ ile $\mathbb{Z}/3 \times \mathbb{Z}/5$ yalnızca aynı küme değil, aynı halka olur. Izgaradaki iki sayı bütün yapıyı taşır. $10$ sayısı $(1, 0)$ noktasında, $6$ sayısı $(0, 1)$ noktasındadır. $\mathbb{Z}/15$ içinde şunları sağlarlar:
$$ 10^2 = 10, \qquad 6^2 = 6, \qquad 10 \cdot 6 = 0, \qquad 10 + 6 = 1 $$
$(a, b)$ noktasındaki sınıf $10a + 6b$ sınıfıdır.

Bu bölüm teoremi her değişmeli halka için ispatlar. Modüller $I_1, \dots, I_k$ ideallerine dönüşür. $\gcd(m, n) = 1$ koşulu $I + J = R$ olur, $10$ ve $6$ sayıları da idempotent elemanlara dönüşür. Aynı teorem, $R = \mathbb{Z}$ için F1'deki Çin kalan teoremini, $R = F[x]$ için Lagrange interpolasyonunu verir. Bir bilgisayarın büyük tam sayıları, küçük asallar modülündeki kalanları üzerinden çarpmasını sağlar. Ayrıca $\mathbb{Z}/n$ içindeki tersinir elemanları, idempotentleri ve $1$'in kareköklerini bulur.

Bu bölümde her halka değişmelidir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki idealin ne zaman aralarında asal olduğunu söylemek ve aralarında asal idealler için $IJ = I \cap J$ olduğunu göstermek;
- ikişer ikişer aralarında asal idealler için Çin kalan teoremini ifade edip ispatlamak ve ispattaki $e_i$ elemanlarını bulmak;
- bu elemanlarla bir denklik sistemini çözmek ve modüllerin neden aralarında asal olması gerektiğini bilmek;
- bir halkaların çarpımıyla, onun tersinir elemanları, idealleri ve idempotentleriyle hesap yapmak ve bir halkayı $e \neq 0, 1$ idempotentiyle ayırmak;
- Lagrange ve Hermite interpolasyonunu $F[x]$ içindeki teorem olarak okumak;
- tam sayıları ve polinomları birkaç asal modülündeki kalanları üzerinden çarpmak ve sonucu geri kurmak;
- $\mathbb{Z}/n$ içindeki tersinir elemanları, idempotentleri ve $1$'in kareköklerini saymak.

## Ön koşullar

Bölüm 1 ile 2'den [[commutative-ring|değişmeli halkaları]], [[ring-unit|tersinir elemanları]], [[idempotent-element|idempotent elemanları]], [[ring-homomorphism|halka homomorfizmalarını]], toplamları, kesişimleri ve çarpımlarıyla [[ideal|idealleri]], [[quotient-ring|bölüm halkalarını]], birinci izomorfizma teoremini ve [[maximal-ideal|maksimal idealleri]] bilmeniz gerekir. Bölüm 4 ile 5'ten [[principal-ideal-domain|esas ideal bölgelerini]], $F[x]$ [[polynomial-ring|polinom halkasını]] ve çarpan teoremini bilmeniz gerekir. F1'den [[coprime|aralarında asal tam sayıları]], [[bezout-identity|Bézout özdeşliğini]], tam sayılar için [[chinese-remainder-theorem|Çin kalan teoremini]] ve [[euler-phi|Euler fonksiyonunu]] bilmeniz gerekir. A2, Bölüm 3'ten [[lagrange-basis|Lagrange tabanını]], A3, Bölüm 7 ile 8'den [[direct-product|direkt çarpımları]] ve $n$ modülündeki [[group-of-units|tersinir elemanlar gruplarını]] bilmeniz gerekir. Okul ciltleri verilen noktalardan geçen interpolasyonu içerir (S17).
