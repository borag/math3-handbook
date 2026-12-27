---
title: Yeniden serbest modüller
source: content/A6-modules/03-projective-modules/01-proj-free.md
source_hash: "4a7fb475"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Serbest bir modülden çıkan dönüşümler

$R$ bir halka olsun. $(b_j)_{j \in J}$ tabanına sahip bir sol $R$-modül $F$ serbesttir ve bir $F \to M$ homomorfizması, tabanı $M$'nin elemanlarından oluşan herhangi bir $(m_j)$ ailesine gönderebilir. $b_j \mapsto m_j$ olan tek bir homomorfizma vardır, yani $\sum r_j b_j \mapsto \sum r_j m_j$ (@thm:modh-free-universal). Bölüm 1'de A4'ün ispatının iki skaleri hiçbir yerde ters sırayla çarpmadığını belirtmiştik, bu yüzden ispat her halkada geçerlidir. Değişmeli bir halka üzerinde $R^n$'nin elemanlarını sütun olarak yazarız ve A4'te olduğu gibi matrisleri soldan etki ettiririz. Diğer halkalarda Bölüm 1'deki gibi satırları ve sağdan etki eden matrisleri kullanırız.

Evrensel özellik, serbest modüllerin kaldırma özelliğini hemen verir.

::: lemma lem:proj-free-lift (Serbest bir modülden çıkan dönüşümler kaldırılır)
$F$ serbest bir sol $R$-modül olsun, $p: M \to N$ örten bir homomorfizma olsun ve $f: F \to N$ bir homomorfizma olsun. O zaman $pg = f$ olan bir $g: F \to M$ homomorfizması vardır.
:::

::: proof
$(b_j)$, $F$'nin bir tabanı olsun. $p$ örten olduğu için her $j$ için $p(m_j) = f(b_j)$ olacak biçimde bir $m_j \in M$ seçin. $g: F \to M$, $g(b_j) = m_j$ olan homomorfizma olsun. O zaman $pg$ ve $f$ tabanda aynı değeri alır, dolayısıyla @thm:modh-free-universal içindeki teklik gereğince $pg = f$ olur.
:::

::: lean lem:proj-free-lift
:::

$g$ kaldırması tek değildir: $m_j + \ker p$ yan kümesinin herhangi bir elemanı işe yarar. @fig:proj-lifting içindeki resim bir durumu gösteriyor.

::: figure fig:proj-lifting {fig=a6-proj-lifting width=0.95}
Matrisi $\begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$ olan $f$ dönüşümünün, $p(a, b, c) = (a + c, b + c)$ ile verilen $p: \mathbb{Z}^3 \to \mathbb{Z}^2$ örten dönüşümü üzerinden, $F = \mathbb{Z}^2$ serbest modülü için kaldırması. Her $e_i$ taban vektörünü $f(e_i)$'nin bir ön görüntüsüne göndermek yeter. Burada $g(e_1) = (1, 0, 1)$ ve $g(e_2) = (0, 0, 1)$. $\ker p$'yi geren $(1, 1, -1)$'in bir katını eklemek başka bir kaldırma verir.
:::

## Her modül, serbest bir modülün bölüm modülüdür

$M$ bir sol $R$-modül olsun ve $(m_j)_{j \in J}$ onu üreten bir aile olsun, örneğin $M$'nin bütün elemanları. $(b_j)$ tabanlı $R^{(J)}$ serbest modülünden $M$ üzerine $b_j \mapsto m_j$ ile verilen örten bir dönüşüm vardır (@prop:modh-quotient-of-free). $M$, $n$ elemanla üretiliyorsa $M$, $R^n$'nin bir bölüm modülüdür. Burada da A4'ün ispatı her halkada geçerlidir.

Bunu iki kez uygulayın. $R^{(J)} \to M$ dönüşümünün çekirdeği $K$ da bir modüldür, dolayısıyla serbest bir $R^{(I)}$ modülünün bölüm modülüdür. $R^{(I)} \to K \to R^{(J)}$ bileşkesi şu tam diziyi verir:
$$ R^{(I)} \xrightarrow{\ a\ } R^{(J)} \to M \to 0 . $$ {#eq:proj-presentation}
Böyle bir diziye $M$'nin bir sunumu denir: $R^{(J)}$'nin tabanı $M$'nin üreteçlerini, $R^{(I)}$'nin tabanının görüntüleri ise üreteçler arasındaki bağıntıları verir. $M$'nin $I$ ve $J$ sonlu olan bir sunumu varsa $M$'ye sonlu sunumlu denir. Değişmeli bir halka üzerinde sonlu bir sunum, $n \times m$ boyutlu bir $A$ matrisidir ve $M \cong R^n / AR^m$, $A$'nın koçekirdeğidir.

::: example ex:proj-presentations (Üç sunum)
1. $\mathbb{Z}$ üzerinde $A = \begin{pmatrix} 2 & 4 \\ 6 & 8 \end{pmatrix}$ matrisi $\mathbb{Z}^2 / A\mathbb{Z}^2$ modülünü sunar. Elemanların en büyük ortak böleni $2$ ve $|\det A| = 8$ olduğundan Smith normal biçimi $\operatorname{diag}(2, 4)$'tür. Yani modül $\mathbb{Z}/2 \oplus \mathbb{Z}/4$'tür (@thm:snf-smith).
2. $N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ olsun ve $x$, $N$ ile etki ederek $k^2$'yi bir $k[x]$-modülü yapsın. A4 bu modülü, $k[x]^2 \to k[x]^2$ dönüşümünün koçekirdeği olarak $k[x]$ üzerinde $xI - N$ matrisiyle sunmuştu. Smith biçimi $\operatorname{diag}(1, x^2)$'dir, dolayısıyla modül $k[x]/(x^2)$'dir.
3. $S = M_2(k)$ olsun ve $V = k^2$, sütunlardan oluşan sol $S$-modülü olsun. $S \to V$, $a \mapsto ae_1$ dönüşümü bir matrisi ilk sütununa gönderir ve örtendir. Çekirdeği ilk sütunu $0$ olan matrislerin kümesidir, yani $Se_{22}$'dir. Burada $e_{22}$ matris birimidir. Böylece $S \xrightarrow{\ \cdot e_{22}\ } S \to V \to 0$ bir sunumdur ve ilk dönüşümü $e_{22}$ ile sağdan çarpmadır.
:::

Üçüncü sunum, ilk ikisinde bulunmayan bir özelliğe sahiptir. $S \to V$ dönüşümünün çekirdeği $Se_{22}$, $S$'nin tümleyeni $Se_{11}$ olan bir direkt toplam terimidir. Dolayısıyla $0 \to Se_{22} \to S \to V \to 0$ dizisi parçalanır. $\mathbb{Z}$ üzerinde $0 \to 2\mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/2 \to 0$ dizisi parçalanmaz, çünkü $\mathbb{Z}$'de mertebesi $2$ olan bir eleman yoktur. Bir sonraki kısım bu farkı bir tanıma dönüştürür.

::: check chk:proj-free
1. $\mathbb{Z}$ üzerinde, $f(1) = 5$ olan $f: \mathbb{Z} \to \mathbb{Z}/6$ dönüşümünü $\mathbb{Z} \to \mathbb{Z}/6$ indirgemesi üzerinden kaldırın. Bütün kaldırmaları bulun.
2. $\mathbb{Z}/4 \oplus \mathbb{Z}$ modülünün $\mathbb{Z}$ üzerinde iki üreteçli ve tek bağıntılı bir sunumunu yazın.
3. $S = M_2(k)$ üzerinde $a \mapsto ae_2$ dönüşümünün de $k^2$ üzerine örten olduğunu gösterin ve çekirdeğini bulun.
:::
