---
title: Alıştırmalar
source: content/A4-rings/08-modules/exercises.md
source_hash: "d0b0e9b0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:modh-modules-or-not {level=1}
Bunlardan hangileri modüldür? Her cevap için bir gerekçe verin.

1. $\mathbb{R}$, $\mathbb{Q}$ üzerinde, $\mathbb{R}$'nin çarpımıyla.
2. $\mathbb{Z}$, $\mathbb{Q}$ üzerinde, $\mathbb{Q}$'nun çarpımıyla.
3. $\mathbb{Z}/2$, $\mathbb{Z}/4$ üzerinde, $(a + 4\mathbb{Z})(b + 2\mathbb{Z}) = ab + 2\mathbb{Z}$ ile.
4. $\mathbb{Z}/4$, $\mathbb{Z}/2$ üzerinde, $(a + 2\mathbb{Z})(b + 4\mathbb{Z}) = ab + 4\mathbb{Z}$ ile.
:::

::: exercise exr:modh-submodules-z12 {level=1}
1. $\mathbb{Z}/12$'nin $\mathbb{Z}$-modül olarak alt modüllerini listeleyin ve içerme sırasına göre çizin.
2. $\mathbb{Z}/12$'nin $\mathbb{Z}/12$-modül olarak alt modüllerini listeleyin. 1. maddeyle karşılaştırın.
3. Bunlardan hangileri devirlidir?
:::

::: exercise exr:modh-is-hom {level=1}
Bu dönüşümlerden hangileri modül homomorfizmasıdır?

1. $\mathbb{Z}^2 \to \mathbb{Z}$, $(a, b) \mapsto 2a - b$, $\mathbb{Z}$ üzerinde.
2. $\mathbb{Z} \to \mathbb{Z}$, $n \mapsto n^2$, $\mathbb{Z}$ üzerinde.
3. $\mathbb{Z}/6 \to \mathbb{Z}/3$, $x \mapsto x$ ($3$ modülünde), $\mathbb{Z}$ üzerinde.
4. $V_T \to V_T$, $v \mapsto -v$ ve $V_T \to V_T$, $(a, b) \mapsto (a, 0)$, $\mathbb{R}[x]$ üzerinde; burada $T$, @ex:modh-rotation örneğindeki dönmedir.
:::

::: exercise exr:modh-presentation-z2-z {level=1}
1. $\mathbb{Z}/2 \oplus \mathbb{Z}$, $\mathbb{Z}/4 \oplus \mathbb{Z}/6$ ve $\mathbb{Z}^3$ için sunum matrisleri yazın.
2. $\begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}$ matrisi $\mathbb{Z}$ üzerinde hangi modülü sunar?
:::

::: exercise exr:modh-hom-zm-zn {level=2}
1. $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/12, \mathbb{Z}/18)$ ve $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/5, \mathbb{Z}/7)$ kümelerini bulun ve $1$'deki değerleri listeleyin.
2. Her değişmeli $M$ grubu için $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}, M) \cong M$ olduğunu ve $n \geq 1$ için $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/n, \mathbb{Z}) = 0$ olduğunu gösterin.
3. $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Q}, \mathbb{Z}) = 0$ olduğunu gösterin.
:::

::: exercise exr:modh-ideal-free {level=2}
$R$ bir tamlık bölgesi ve $I$, $R$'nin sıfırdan farklı bir ideali olsun. $I$'yı bir $R$-modül olarak alın.

1. $I$'nın herhangi iki elemanının doğrusal bağımlı olduğunu gösterin.
2. $I$'nın ancak ve ancak esas ise serbest olduğunu gösterin.
3. $\mathbb{Z}[x]$'in $(2, x)$ idealinin serbest bir $\mathbb{Z}[x]$-modülü olmadığını gösterin.
:::

::: exercise exr:modh-q-not-free {level=2}
1. $\mathbb{Q}$'nun bir $\mathbb{Z}$-modül olarak sonlu üreteçli olmadığını gösterin. İpucu: sonlu bir kesir kümesinin ortak bir paydası vardır.
2. $\mathbb{Z}[\tfrac12] = \{a / 2^k : a \in \mathbb{Z}, k \geq 0\}$ modülünün $\mathbb{Z}$ üzerinde burulmasız olduğunu ama serbest olmadığını gösterin.
:::

::: exercise exr:modh-torsion-quotient {level=2}
$M = \mathbb{Z}^2 / \mathbb{Z}(2, 4)$ olsun.

1. $(1, 2)$'nin sınıfının $M$'nin sıfırdan farklı bir burulma elemanı olduğunu gösterin.
2. $M_{\mathrm{tors}}$ ve $M / M_{\mathrm{tors}}$ modüllerini bulun.
3. $M \cong \mathbb{Z}/2 \oplus \mathbb{Z}$ olduğunu gösterin. İpucu: $\mathbb{Z}^2$'nin tabanını $(1, 2), (0, 1)$ olarak değiştirin.
:::

::: exercise exr:modh-invariant-subspaces {level=2}
1. $V_T$'nin alt modüllerinin, $T(W) \subseteq W$ olan $W$ alt uzayları olduğunu gösterin.
2. $\mathbb{R}^2$ üzerinde $T = \operatorname{diag}(1, 2)$ için ve $T(a, b) = (b, 0)$ için $V_T$'nin bütün alt modüllerini bulun.
3. @ex:modh-rotation örneğindeki dönme için $V_T$'nin devirli olduğunu, sıfırdan farklı her vektörle üretildiğini ve $\mathbb{R}[x]/(x^2 + 1)$ ile izomorf olduğunu gösterin.
:::

::: exercise exr:modh-cokernel {level=2}
Şu matrislerle verilen $\mathbb{Z}^2 \to \mathbb{Z}^2$ dönüşümlerinin çekirdeklerini, görüntülerini ve koçekirdeklerini bulun:
$$ A = \begin{pmatrix} 2 & 4 \\ 1 & 2 \end{pmatrix} \quad\text{ve}\quad B = \begin{pmatrix} 2 & 0 \\ 0 & 4 \end{pmatrix} . $$
:::

::: exercise exr:modh-isomorphism-proof {level=3}
1. Modüller için birinci izomorfizma teoremini tanımlardan ispatlayın, A3'e başvurmayın: $\bar\varphi$'nin iyi tanımlı, bir homomorfizma, birebir ve görüntüsü üzerine örten olduğunu gösterin.
2. İkinci izomorfizma teoremini kullanarak $(4\mathbb{Z} + 6\mathbb{Z})/6\mathbb{Z} \cong \mathbb{Z}/3$ olduğunu gösterin.
3. $N \subseteq L \subseteq M$ alt modüller olsun. $N$, $M$'nin bir direkt toplam terimi ise $N$'nin $L$'nin de bir direkt toplam terimi olduğunu gösterin. Karşıtı doğru mudur?
:::

::: exercise exr:modh-rank-proof {level=3}
$R$ sıfırdan farklı bir değişmeli halka olsun.

1. $R^m \to R^n$ örten bir homomorfizma varsa $m \geq n$ olduğunu gösterin.
2. Rankı $n$ olan serbest bir modülün $n$'den az elemanla gerilemeyeceğini çıkarın.
3. @thm:modh-rank ispatı $R \neq 0$ koşulunu nerede kullanır? Sıfır halka için ne bozulur?
:::

::: exercise exr:modh-splitting-lemma {level=3}
@thm:modh-split teoreminde 2. maddenin 3. maddeyi gerektirdiğini ispatlayın. $r: M \to N$ için $rf = \mathrm{id}_N$ olsun. $m \mapsto (r(m), g(m))$ dönüşümünün bir $M \to N \oplus P$ izomorfizması olduğunu ve tersi $h$'nin 3. maddedeki özellikleri taşıdığını gösterin.
:::

::: exercise exr:modh-not-finitely-generated {level=3}
$F$ bir cisim ve $R = F[x_1, x_2, x_3, \dots]$ sayılabilir sonsuz değişkenli polinomların halkası olsun. Her polinom bu değişkenlerin yalnızca sonlu sayıda tanesini kullanır.

1. $I = (x_1, x_2, x_3, \dots)$ idealinin sonlu üreteçli olmadığını gösterin.
2. Sonlu üreteçli bir modülün alt modülünün sonlu üreteçli olması gerekmediğini çıkarın.
3. $R/I$ modülü devirlidir. $1 + I$ üreteci için bağıntılar modülünün $I$ olduğunu gösterin; böylece bu üretecin sonlu sütunlu bir sunum matrisi vermediğini görün.
:::

::: exercise exr:modh-noether {level=4 source=noether1927}
Noether'in makalesi [@noether1927] ideal teorisini modüller üzerine kurulu aksiyomlardan geliştirir. Makalenin modüller için izomorfizma teoremlerini nerede ifade ettiğini bulun ve varsayımlarını @thm:modh-isomorphism-theorems varsayımlarıyla karşılaştırın. Sonra birinci izomorfizma teoremini makalenin sözleri ve simgeleriyle yazın.
:::

::: exercise exr:modh-projective {level=4 source=dummitfoote2004}
Her $0 \to N \to M \to P \to 0$ kısa tam dizisi parçalanıyorsa $R$-modül $P$'ye *projektif* denir. [@dummitfoote2004, Kısım 10.5] okuyun ve şunları ispatlayın.

1. Her serbest modül projektiftir.
2. Bir modül ancak ve ancak serbest bir modülün direkt toplam terimi ise projektiftir.
3. $n \geq 2$ için $\mathbb{Z}/n$, $\mathbb{Z}$-modül olarak projektif değildir, ama $\mathbb{Z}/n$-modül olarak projektiftir. $\mathbb{Z}/6$'nın $\{0, 2, 4\}$ alt modülü, serbest olmayan bir projektif $\mathbb{Z}/6$-modülüdür.
:::

::: exercise exr:modh-zmodule-compute {level=2 compute=true}
`examples/A4/zmodule` paketini kullanın.

1. $\begin{pmatrix} 4 & 6 \\ 6 & 4 \end{pmatrix}$, $\begin{pmatrix} 2 & 4 & 6 \\ 3 & 6 & 9 \end{pmatrix}$ ve $\begin{pmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 10 \end{pmatrix}$ matrisleriyle sunulan modüllerin mertebelerini bulun.
2. $A = \begin{pmatrix} 4 & 6 \\ 6 & 4 \end{pmatrix}$ için $\mathbb{Z}^2 / A\mathbb{Z}^2$ modülünün elemanlarını listeleyin ve $e_1$'in sınıfının mertebesini bulun.
3. $N = 5$, $20$ ve $100$ için, elemanları $-N$ ile $N$ arasında olan $10^5$ rastgele $2 \times 2$ matris alın. Modülün kaç kez $0$ olduğunu, yani kaç kez $\det A = \pm 1$ olduğunu ve kaç kez sonsuz olduğunu sayın.
:::

## Konuşalım

- Bir vektör uzayının tabanı vardır ve alt uzaylarının tümleyenleri vardır. $\mathbb{Z}$ üzerinde bir modülün ikisi de olmayabilir. Bir arkadaşınızla, A1'deki hangi ispatların sıfırdan farklı bir skalere bölmeyi kullandığını ve hangilerinin $\mathbb{Z}$ üzerinde de işlediğini tartışın.
- Rank teoremi $R$'den bir $R/\mathfrak{m}$ cismine geçer. Aynı fikrin $\mathbb{Z}/4$ ile $\mathbb{Z}/2 \oplus \mathbb{Z}/2$'yi $2\mathbb{Z}$ modülünde neden ayırt edemediğini ve bunu başka hangi aracın yapabildiğini bir arkadaşınıza açıklayın.
- Benzer matrisler izomorf modüller verir: $V_A \cong V_B$. Bunun “$A$ ve $B$ benzer mi?” sorusunu modüllerle ilgili bir soruya nasıl dönüştürdüğünü konuşun.
- Küçük bir proje: $30$'a kadar her $n$ için $\mathbb{Z}/n \oplus \mathbb{Z}/n$'nin alt modüllerini bir taramayla sayın ve sayıları $n$'nin bölenlerinin sayısıyla karşılaştırın.
