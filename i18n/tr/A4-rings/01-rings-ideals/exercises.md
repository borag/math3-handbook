---
title: Alıştırmalar
source: content/A4-rings/01-rings-ideals/exercises.md
source_hash: "8671bd0a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:rng-z18 {level=1}
$\mathbb{Z}/18$ halkasında:

1. tersinir elemanları tersleriyle birlikte yazın;
2. sıfır bölenleri yazın ve her biri için $ab = 0$ olan sıfırdan farklı bir $b$ verin;
3. nilpotent ve idempotent elemanları yazın.
:::

::: exercise exr:rng-subring-sets {level=1}
Bu kümelerden hangileri alt halkadır? Her cevap için bir gerekçe verin.

1. $\mathbb{R}$ içinde $\{a + b\sqrt{2} : a, b \in \mathbb{Q}\}$.
2. $\mathbb{Q}$ içinde, paydası $b$ tek sayı olan $a/b$ rasyonelleri.
3. $\mathbb{R}[x]$ içinde, $f(0) = 0$ olan $f$ polinomları.
4. $\mathbb{R}[x]$ içinde, $f'(0) = 0$ olan $f$ polinomları.
5. $M_2(\mathbb{Z})$ içinde, $a, b, c, d \in \mathbb{Z}$ olmak üzere $\begin{bmatrix} a & 2b \\ 2c & d \end{bmatrix}$ matrisleri.
:::

::: exercise exr:rng-kernel-product {level=1}
$\varphi : \mathbb{Z} \to \mathbb{Z}/6 \times \mathbb{Z}/4$ dönüşümü $a$'yı $(a \bmod 6, a \bmod 4)$'e göndersin. $\varphi$'nin bir halka homomorfizması olduğunu gösterin ve çekirdeğini bulun. Görüntüsünün kaç elemanı var? $\varphi$ örten midir?
:::

::: exercise exr:rng-square-of-sum {level=1}
$M_2(\mathbb{Z})$ içinde $(A + B)^2 \neq A^2 + 2AB + B^2$ olan iki matris $A$ ve $B$ bulun. Her halkada $(a + b)^2 = a^2 + 2ab + b^2$ eşitliğinin ancak ve ancak $ab = ba$ olduğunda sağlandığını gösterin.
:::

::: exercise exr:rng-nilpotents-zn {level=2}
$n \geq 2$ olsun ve $n = p_1^{e_1} \cdots p_r^{e_r}$ yazın; burada $p_i$ farklı asallardır.

1. $a$'nın $\mathbb{Z}/n$ içinde ancak ve ancak $p_1 p_2 \cdots p_r$, $a$'yı bölüyorsa nilpotent olduğunu gösterin.
2. $\mathbb{Z}/n$ halkasının $n/(p_1 \cdots p_r)$ tane nilpotent elemanı olduğunu çıkarın. Bunu @fig:rng-nilpotent içindeki resimle kontrol edin.
3. Nilpotent bir $a$ için $a^e = 0$ olduğunu gösterin; burada $e$, $e_1, \dots, e_r$ sayılarının en büyüğüdür. Ayrıca $e \leq n$ olduğunu gösterin.
:::

::: exercise exr:rng-complement-idempotent {level=2}
$e$, bir $R$ halkasının idempotent bir elemanı olsun.

1. $1 - e$ elemanının idempotent olduğunu ve $e(1 - e) = (1 - e)e = 0$ olduğunu gösterin.
2. @fig:rng-nilpotent içindeki resimde görülen $\mathbb{Z}/12$, $\mathbb{Z}/36$ ve $\mathbb{Z}/72$ halkalarının idempotentlerini $e$ ve $1 - e$ çiftleri olarak eşleştirin.
3. $R$ değişmeli olsun. $a \mapsto (ae, a(1 - e))$ kuralının, toplamları ve çarpımları koruyan, birebir bir $R \to Re \times R(1 - e)$ dönüşümü olduğunu gösterin. Burada $Re = \{ae : a \in R\}$, birim elemanı $e$ olan bir halkadır.
:::

::: exercise exr:rng-gaussian-units {level=2}
$\mathbb{Z}[i]$ içindeki $z = a + bi$ için $N(z) = a^2 + b^2 = z\bar z$ alın.

1. $N(zw) = N(z)N(w)$ olduğunu gösterin.
2. $z$'nin ancak ve ancak $N(z) = 1$ ise $\mathbb{Z}[i]$ halkasının bir tersinir elemanı olduğunu gösterin.
3. $\mathbb{Z}[i]^{\times} = \{1, -1, i, -i\}$ olduğunu ve bu grubun mertebesi $4$ olan devirli bir grup olduğunu çıkarın.
:::

::: exercise exr:rng-finite-domain {level=2}
$R$, $1 \neq 0$ olan ve sıfır böleni bulunmayan sonlu bir değişmeli halka olsun. $R$'nin bir cisim olduğunu gösterin. (İpucu: $a \neq 0$ için $R$'den $R$'ye giden $x \mapsto ax$ dönüşümü birebirdir.) “Sonlu” sözcüğünün gerekli olduğunu göstermek için bir örnek verin.
:::

::: exercise exr:rng-ideals-zn {level=2}
$n \geq 1$ olsun ve $\pi : \mathbb{Z} \to \mathbb{Z}/n$ indirgeme dönüşümü olsun.

1. $I$, $\mathbb{Z}/n$ halkasının bir ideali olsun. $J = \{a \in \mathbb{Z} : \pi(a) \in I\}$ kümesinin, $n\mathbb{Z}$'yi içeren, $\mathbb{Z}$'nin bir ideali olduğunu gösterin.
2. $n$'nin pozitif bir böleni $d$ için $I = (d)$ olduğunu ve $d$'nin tek olduğunu çıkarın.
3. $\mathbb{Z}/30$ halkasının ideallerini yazın ve @fig:rng-ideal-lattice içindeki gibi çizin.
:::

::: exercise exr:rng-nilpotent-unit {level=3}
$a$, bir $R$ halkasının nilpotent bir elemanı olsun.

1. $1 + a$ ve $1 - a$ elemanlarının tersinir olduğunu gösterin. (İpucu: geometrik seriyi düşünün.)
2. $R$ değişmeli olsun ve $u$ tersinir bir eleman olsun. $u + a$ elemanının tersinir olduğunu gösterin.
3. Madde 1'i kullanarak $\mathbb{Z}/72$ içinde $1 + 6$ elemanının tersini bulun. Ayrıca $M_3(\mathbb{R})$ içinde $I_3 + N$ matrisinin tersini bulun; burada $N$'nin $(1, 2)$ ve $(2, 3)$ yerlerinde $1$, başka yerlerde $0$ vardır.
4. Madde 2'nin değişmelilik olmadan geçersiz olduğunu $M_2(\mathbb{R})$ içinde bir örnekle gösterin.
:::

::: exercise exr:rng-matrix-ideals {level=3}
@prop:rng-matrix-ideals önermesini her $n \geq 1$ için ispatlayın. Sonra, değişmeli bir $R$ halkası için $M_n(R)$ halkasının iki yanlı ideallerinin, elemanları $R$'nin bir $I$ idealinde olan matrislerin $M_n(I)$ kümeleri olduğunu gösterin. $M_2(\mathbb{Z})$ halkasının iki yanlı idealleri nelerdir?
:::

::: exercise exr:rng-boolean {level=3}
Bir $R$ halkasında her $a$ için $a^2 = a$ ise bu halkaya Boole halkası denir. Bir kümenin alt kümelerinin halkası buna örnektir.

1. Bir Boole halkasında her $a$ için $a + a = 0$ olduğunu gösterin. (İpucu: $(a + a)^2$ ifadesini açın.)
2. Bir Boole halkasının değişmeli olduğunu gösterin. (İpucu: $(a + b)^2$ ifadesini açın.)
3. Sıfır böleni olmayan bir Boole halkasının $\mathbb{Z}/2$ olduğunu gösterin.
:::

::: exercise exr:rng-gaussian-to-z5 {level=3}
$m \geq 2$ olsun.

1. $\varphi : \mathbb{Z}[i] \to \mathbb{Z}/m$ halka homomorfizmasının $x = \varphi(i)$ ile belirlendiğini ve $\mathbb{Z}/m$ içinde $x^2 = -1$ olduğunu gösterin.
2. Tersine, $\mathbb{Z}/m$ içinde $x^2 = -1$ olsun. $a + bi \mapsto a + bx \bmod m$ dönüşümünün bir halka homomorfizması olduğunu gösterin.
3. $\mathbb{Z}[i] \to \mathbb{Z}/5$, $\mathbb{Z}[i] \to \mathbb{Z}/3$ ve $\mathbb{Z}[i] \to \mathbb{Z}/13$ halka homomorfizmalarının hepsini bulun.
:::

::: exercise exr:rng-quaternions-division {level=3}
$p$ ve $q$ kuaterniyonları için $\overline{pq} = \bar q \bar p$ ve $q\bar q = \bar q q = N(q)$ olduğunu gösterin; burada $q = a + bi + cj + dk$ için $N(q) = a^2 + b^2 + c^2 + d^2$ olur. $N(pq) = N(p)N(q)$ olduğunu ve $\mathbb{H}$'nin bir bölme halkası olduğunu çıkarın. $1 + i + j + k$ elemanının tersini bulun.
:::

::: exercise exr:rng-hamilton {level=4 source=hamilton1844}
Hamilton, $i$, $j$ ve $k$ birimleri için kurallarını $i^2 = j^2 = k^2 = ijk = -1$ olarak yazdı.

1. Kuaterniyonların çarpımının birleşmeli olduğunu ve $\pm 1$'in $i$, $j$ ve $k$ ile değişmeli olduğunu varsayın. Bu dört denklemden $ij = k$, $jk = i$, $ki = j$ ve $ji = -k$, $kj = -i$, $ik = -j$ eşitliklerini çıkarın.
2. $(bi + cj + dk)^2 = -(b^2 + c^2 + d^2)$ olduğunu gösterin. $x^2 + 1$ polinomunun $\mathbb{H}$ içinde sonsuz sayıda kökü olduğunu çıkarın. Bu durum bir cisimde neden olamaz?
3. $N(pq) = N(p)N(q)$ eşitliğini kullanarak, dört tam sayı karesinin toplamı olan iki sayının çarpımının da dört tam sayı karesinin toplamı olduğunu gösterin.
4. Hamilton önce $a + bi + cj$ üçlülerini çarpmayı denedi. $\mathbb{R}^3$ üzerinde, onu $\mathbb{R}$'yi merkezin bir alt halkası olarak içeren ve $i^2 = -1$ olan bir bölme halkası yapan bir çarpımın bulunmadığını gösterin. (İpucu: $ij = x + yi + zj$ için soldan $i$ ile çarpın ve katsayıları karşılaştırın.)
:::

::: exercise exr:rng-wedderburn {level=4 source=witt1931}
Wedderburn teoremi, sonlu bir $D$ bölme halkasının değişmeli olduğunu söyler. Witt'in ispatı A3'teki sınıf denklemini (@thm:act-class-equation) kullanır. $Z$, $D$'nin merkezi olsun.

1. $Z$'nin, bir $q \geq 2$ için $q$ elemanlı bir cisim olduğunu gösterin. $D$'nin $Z$ üzerinde bir vektör uzayı olduğunu ve bu yüzden bir $n \geq 1$ için $|D| = q^n$ olduğunu gösterin.
2. $D$ içindeki $a$ için $C(a) = \{x \in D : xa = ax\}$ kümesinin $Z$'yi içeren bir bölme halkası olduğunu ve $n$'yi bölen bir $d$ için $q^d$ elemanı bulunduğunu gösterin.
3. $D^{\times}$ grubunun sınıf denklemini $q^n - 1 = (q - 1) + \sum_a (q^n - 1)/(q^{d_a} - 1)$ olarak yazın; burada toplam, birden fazla elemanlı sınıfların temsilcileri üzerindendir ve $d_a < n$ olur.
4. $\Phi_n(x) = \prod (x - \zeta)$ olsun; çarpım, $\mathbb{C}^{\times}$ içinde mertebesi tam $n$ olan karmaşık $\zeta$ sayıları üzerindendir. $\Phi_n$'nin tam sayı katsayılı olduğunu ve $x^n - 1 = \prod_{e \mid n} \Phi_e(x)$ olduğunu kabul edin. $\Phi_n(q)$ tam sayısının $q - 1$'i böldüğünü gösterin.
5. $n \geq 2$ iken $|\Phi_n(q)| > q - 1$ olduğunu gösterin ve $n = 1$ ve $D = Z$ sonucuna varın.
:::

::: exercise exr:rng-classify-compute {level=2 compute=true}
@alg:rng-classify içindeki `zn` paketini kullanın.

1. Her $n \leq 100$ için $\mathbb{Z}/n$ halkasının tersinir elemanlarını, sıfır bölenlerini, nilpotentlerini ve idempotentlerini sayın. Sayıları @prop:rng-zn-unit-or-zero-divisor, @exr:rng-nilpotents-zn ve $n$'nin $r$ farklı asal çarpanı olduğunda $\mathbb{Z}/n$ halkasının $2^r$ idempotenti olduğu kuralıyla kontrol edin.
2. Hangi $n \leq 100$ en çok nilpotenti, hangileri en çok idempotenti verir?
3. Hangi $n \leq 100$ için sıfır bölenler tersinir elemanlardan fazladır? Bu $n$ sayılarını betimleyin ve betimlemenizin doğru olduğunu ispatlayın.
:::

## Konuşalım

- Tam sayılar, az sayıda tersinir elemanı olan ve sıfır böleni bulunmayan bir halkadır. $\mathbb{Z}/12$ ise ikisinden de çok sayıda içerir. $n$ modülünde indirgemenin neden sıfır bölenler ortaya çıkardığını ve $n$ asal olduğunda neden hiç çıkarmadığını bir arkadaşınızla tartışın.
- Grupları bilen bir arkadaşınıza, bir halka homomorfizmasının neden $1$'i $1$'e göndermesi gerektiğini, $a \mapsto (a, 0)$ dönüşümünü örnek alarak açıklayın. Ona, bir grup homomorfizması için benzer bir kurala gerek olup olmadığını sorun.
- İdealler alt halka değildir ve $1$'i içeren tek ideal halkanın kendisidir. Bir idealin doğru modelinin görüntü değil de çekirdek olmasının nedenini konuşun.
- Küçük bir proje: birkaç $n$ için $\mathbb{Z}/n$ halkasının ideallerini @fig:rng-ideal-lattice içindeki gibi çizin. Hangi $n$ için idealler bir zincir oluşturur, hangi $n$ için bir kümenin alt kümelerinin resmini oluşturur?
