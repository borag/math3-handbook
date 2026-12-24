---
title: İdealler ve cisimler
source: content/A4-rings/01-rings-ideals/07-rng-simple.md
source_hash: "be8caba0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir cismin, bir halkanın sahip olabileceği en az sayıda ideali vardır. Bu kısa gözlem, bir halkanın idealleri ile aritmetiği arasındaki ilk bağlantıdır ve sonraki bölümler bunun üzerine kurulur.

## Cisimlerin iki ideali vardır

::: theorem thm:rng-field-ideals (İdeallerine göre cisimler)
$R$, $1 \neq 0$ olan değişmeli bir halka olsun. O zaman $R$ ancak ve ancak tek idealleri $0$ ve $R$ ise bir cisimdir.
:::

::: proof
$R$ bir cisim olsun ve $I$ sıfırdan farklı bir ideal olsun. O zaman $I$, tersinir olan bir $a \neq 0$ elemanı içerir. Dolayısıyla @prop:rng-ideal-test gereğince $I = R$ olur.

Tersine, tek ideallerin $0$ ve $R$ olduğunu varsayalım ve $a \neq 0$ alalım. Esas ideal $(a)$, $a$'yı içerir. Bu yüzden $0$ değildir ve dolayısıyla $(a) = R$ olur. Böylece $1 \in (a)$ olur, yani bir $b$ için $1 = ba$ olur. $R$ değişmeli olduğundan $a$ tersinirdir. Yani sıfırdan farklı her eleman tersinirdir ve $R$ bir cisimdir.
:::

::: lean thm:rng-field-ideals
:::

$n \geq 2$ olan $\mathbb{Z}/n$ için teorem @sec:rng-ideals ile uyumludur. $\mathbb{Z}/n$ halkasının idealleri $n$'nin bölenlerine karşılık gelir. Bu yüzden $n$ asal olduğunda tam iki ideali vardır. Böylece $\mathbb{Z}/n$ ancak ve ancak $n$ asal ise bir cisimdir. Bunu @prop:rng-zn-unit-or-zero-divisor da verir.

Aynı ispat, değişmeli olmayan bir $D$ bölme halkası için de işler: sıfırdan farklı bir sol ideal, sağ ideal ya da iki yanlı ideal bir tersinir eleman içerir, dolayısıyla $D$'ye eşittir. İspatın karşıt yönü ise, aşağıdaki, matris halkaları üzerine olan alt kısmın gösterdiği gibi, değişmeliliğe ihtiyaç duyar.

## Bir cisimden çıkan homomorfizmalar

::: proposition prop:rng-hom-from-field (Bir cisimden çıkan homomorfizmalar)
$F$ bir cisim olsun ve $S$, $1 \neq 0$ olan bir halka olsun. Her $\varphi : F \to S$ halka homomorfizması birebirdir.
:::

::: proof
@thm:rng-kernel-ideal gereğince $\varphi$'nin çekirdeği $F$'nin bir idealidir, dolayısıyla @thm:rng-field-ideals gereğince $0$ ya da $F$'dir. $S$ içinde $\varphi(1) = 1 \neq 0$ olduğundan çekirdek $F$ değildir. Yani çekirdek $0$'dır ve @prop:hom-injective-kernel gereğince $\varphi$ birebirdir.
:::

::: lean prop:rng-hom-from-field
:::

Yani bir cisimden çıkan homomorfizma, hedefin içine cismin bir kopyasını yerleştirir. Örneğin $\mathbb{Q} \to S$ halka homomorfizmasının görüntüsü $\mathbb{Q}$'nun bir kopyasıdır. Bundan, $n \geq 2$ için $\mathbb{Q}$'dan $\mathbb{Z}/n$'ye halka homomorfizması olmadığı çıkar: görüntünün sonsuz sayıda elemanı olurdu. Doğrudan bir ispat da kısadır: $\mathbb{Z}/n$ içinde $n \cdot 1 = 0$'dır, ama $n \cdot 1$, $\mathbb{Q}$'nun tersinir bir elemanıdır ve bir homomorfizma tersinir elemanları tersinir elemanlara götürür, oysa $0$ tersinir değildir. Bu önerme, A5'teki cisim teorisinin $F \to K$ dönüşümlerinden değil de $F \subseteq K$ genişlemelerinden söz etmesinin nedenidir.

## Matris halkalarının iki iki yanlı ideali vardır

$M_n(F)$ halkası, $n \geq 2$ için bir cisim değildir, çünkü sıfır bölenleri vardır. Ama açık olan iki idealden başka iki yanlı ideali yoktur.

::: proposition prop:rng-matrix-ideals (Bir matris halkasının idealleri)
$F$ bir cisim olsun ve $n \geq 1$ olsun. $M_n(F)$ halkasının tek iki yanlı idealleri $0$ ve $M_n(F)$'dir.
:::

İspatın fikri, sıfırdan farklı bir elemanı @eq:rng-matrix-units içindeki $E_{ij}$ matrisleriyle başka yerlere taşımaktır. İspatı $n = 2$ için veriyoruz; genel durum @exr:rng-matrix-ideals alıştırmasında istenir.

::: proof
$n = 2$ alıyoruz. $I$, $M_2(F)$'nin sıfırdan farklı bir ideali olsun ve $A \in I$ matrisinin sıfırdan farklı bir elemanı $A_{kl} = c$ olsun. @eq:rng-matrix-units gereğince tüm $i$ ve $j$ için $E_{ik} A E_{lj} = A_{kl} E_{ij} = cE_{ij}$ olur. $I$ iki yandan çarpmaya göre kapalı olduğundan bu çarpım $I$ içindedir. $M_2(F)$ içinde yer alan $c^{-1}I_2$ skaler matrisiyle çarparak $E_{ij} \in I$ buluruz. O zaman $I_2 = E_{11} + E_{22} \in I$ olur ve @prop:rng-ideal-test gereğince $I = M_2(F)$ çıkar.
:::

::: lean prop:rng-matrix-ideals
:::

İspat iki yanı da kullanır: soldaki çarpan $E_{ik}$, $k$. satırı $i$. satıra taşır, sağdaki çarpan $E_{lj}$ ise $l$. sütunu $j$. sütuna taşır. Bir sol ideal yalnızca soldaki çarpanı kullanabilir. Nitekim $M_2(F)$'nin, @sec:rng-ideals kısmındaki, ikinci sütunu $0$ olan matrislerden oluşan $L$ sol ideali vardır. Yani @thm:rng-field-ideals değişmeli olmayan halkalar için geçerli değildir: $M_2(F)$'nin yalnızca iki iki yanlı ideali vardır ama bir bölme halkası değildir. Tam iki iki yanlı ideali olan bir halkaya basit halka denir.

::: example ex:rng-ideals-compared (Üç halka ve idealleri)
$\mathbb{Z}$, $\mathbb{Z}/12$ ve $\mathbb{Q}$ halkaları bölümün kapsamını gösterir. $\mathbb{Z}$ halkasının her $n \geq 0$ için bir tane olmak üzere sonsuz sayıda $n\mathbb{Z}$ ideali ve yalnızca iki tersinir elemanı vardır. $\mathbb{Z}/12$ halkasının, $12$'nin her böleni için bir tane olmak üzere altı ideali, dört tersinir elemanı ve yedi sıfır böleni vardır. $\mathbb{Q}$ cisminin iki ideali vardır ve sıfırdan farklı bütün elemanları tersinirdir. Daha az ideal, daha çok tersinir eleman demektir.
:::

::: check chk:rng-simple
1. $\mathbb{Z}/7$, $\mathbb{Z}/8$, $\mathbb{Z}[i]$ ve $\mathbb{R}$ halkalarından hangilerinin tam iki ideali vardır?
2. $\mathbb{R} \to \mathbb{Z}$ biçiminde bir halka homomorfizması var mıdır? $\mathbb{Z}/5 \to \mathbb{Z}/10$ biçiminde bir tane var mıdır?
3. $M_2(\mathbb{R})$ içinde, $E_{11}$'in ürettiği iki yanlı idealin, yani tüm $\sum A_i E_{11} B_i$ sonlu toplamlarının kümesinin $I_2$'yi içerdiğini gösterin.
:::
