---
title: "Bir Dedekind bölgesi üzerindeki modüller"
source: content/A7-commutative-algebra/10-valuations-dedekind/07-dede-modules.md
source_hash: "3457fa2e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir esas ideal bölgesi üzerinde sonlu üreteçli burulmasız bir modül serbesttir (A4, @cor:snf-torsion-free). $\mathbb{Z}[\sqrt{-5}]$ üzerinde $P$ ideali burulmasızdır ve serbest değildir. Bu kısım, bir Dedekind bölgesi üzerindeki sonlu üreteçli burulmasız modüllerin hepsini bulur. Sınıf grubu biricik yeni değişmezdir. A6 bu sonucu tam sayılar halkaları için ispatsız ifade etmişti (A6, @thm:proj-steinitz).

A6'daki gibi halka için $R$ yazıyoruz. $R$, kesirler cismi $K$ olan bir Dedekind bölgesidir. $a \in R$ ve $m \in M$ ile $am = 0$ eşitliği $a = 0$ ya da $m = 0$ gerektirdiğinde bir $M$ modülü *burulmasız*dır. *Rankı* $\dim_K(K \otimes_R M)$'dir.

::: proposition prop:dede-torsion-free (Burulmasız modüller ideallerin toplamıdır)
$M$, rankı $n$ olan sonlu üreteçli burulmasız bir $R$-modülü olsun. O zaman $R$'nin sıfırdan farklı $I_i$ idealleri için $M \cong I_1 \oplus \dots \oplus I_n$ olur ve $M$ projektiftir. Tersine, her projektif $R$-modülü burulmasızdır.
:::

::: proof
$M$ burulmasız olduğundan yerelleştirmeye giden $M \to K \otimes_R M \cong K^n$ dönüşümü birebirdir ve görüntüsü $K^n$'yi gerer. $n$ üzerinde tümevarım yapıyoruz. $n = 0$ için $M = 0$'dır. $n \ge 1$ için $I \subseteq K$, $M$'nin $K^n \to K$ son koordinatı altındaki görüntüsü olsun. Sonlu üreteçlidir ve sıfırdan farklıdır, dolayısıyla bir kesirli idealdir. @thm:dede-invertible ve @lem:dede-invertible gereğince projektiftir, dolayısıyla $0 \to M' \to M \to I \to 0$ parçalanır ve $M \cong M' \oplus I$ olur. $M'$ çekirdeği burulmasızdır ve $R$ Noether halkası olduğundan sonlu üreteçlidir; yerelleştirmenin tamlığı gereğince rankı $n - 1$'dir. Tümevarım gereğince $M$, sıfırdan farklı $n$ kesirli idealin bir toplamıdır. Her biri projektiftir ve $R$'nin bir idealine izomorftur. Demek ki $M$ projektiftir (A6, @prop:proj-direct-sum).

Projektif bir modül, serbest bir modülün bir alt modülüdür ve $R$ bir tamlık bölgesidir, dolayısıyla modül burulmasızdır.
:::

::: lean prop:dede-torsion-free
:::

::: proposition prop:dede-sum (İki idealin toplamı)
$R$'nin sıfırdan farklı $I$ ve $J$ kesirli idealleri için $I \oplus J \cong R \oplus IJ$ olur.
:::

::: proof
$J$'yi $R$'nin sıfırdan farklı bir elemanıyla çarpmak iki tarafı da yalnızca izomorfizmalarla değiştirir, bu yüzden $J \subseteq R$ olsun. @prop:dede-crt gereğince sıfırdan farklı öyle bir $\lambda \in I^{-1}$ vardır ki $J$'yi bölen her $\mathfrak{p}$ asalı için $v_{\mathfrak{p}}(\lambda) = v_{\mathfrak{p}}(I^{-1})$ olur. O zaman $I' = \lambda I$, $R$'nin bir idealidir ve hiçbir asal $I'$ ile $J$'nin ikisini birden bölmez. Demek ki $I' + J = R$ olur.
$$ I' \oplus J \to R, \qquad (a, b) \mapsto a + b $$
dönüşümü örtendir ve çekirdeği $\{(c, -c) : c \in I' \cap J\} \cong I' \cap J$'dir. İdealler aralarında asal olduğundan bu, $I'J$'dir. $R$ serbest olduğundan dizi parçalanır ve $I \oplus J \cong I' \oplus J \cong R \oplus I'J \cong R \oplus IJ$ olur.
:::

::: lean prop:dede-sum
:::

@fig:dede-steinitz, $P \oplus Q$ durumunu gösterir. $I = J = P$ için $P \oplus P \cong R \oplus P^2 = R \oplus 2R \cong R^2$ buluruz; A6 bunu elle bulmuştu (A6, @thm:proj-ideal-not-free).

::: figure fig:dede-steinitz {fig=a7-dede-steinitz width=0.95}
$R = \mathbb{Z}[\sqrt{-5}]$ için toplamları izomorf olan iki kafes çifti: $PQ = (1 + \sqrt{-5})$ ile $P \oplus Q \cong R \oplus PQ$. İçi dolu noktalar ideale aittir, içi boş noktalar $R$'nin geri kalanıdır. İndeksler birinci çiftte $2$ ve $3$, ikincide $1$ ve $6$'dır; çarpımları aynıdır.
:::

::: theorem thm:dede-steinitz (Steinitz)
$R$, kesirler cismi $K$ olan bir Dedekind bölgesi olsun.

1. Sıfırdan farklı $J$ ve $J'$ idealleri için $J \oplus J' \cong R \oplus JJ'$ olur.
2. Sonlu üreteçli bir $R$-modülü $M \ne 0$, ancak ve ancak burulmasız ise projektiftir. O zaman bir $n \ge 1$ ve sıfırdan farklı bir $J$ ideali için $M \cong R^{n-1} \oplus J$ olur.
3. Ancak ve ancak $n = m$ ve sıfırdan farklı bir $\lambda \in K$ için $J' = \lambda J$ ise $R^{n-1} \oplus J \cong R^{m-1} \oplus J'$ olur.
:::

::: proof
1\. madde @prop:dede-sum önermesinin bir durumudur ve @prop:dede-torsion-free önermesinden, rank üzerinde tümevarımla, 2. maddeyi verir.

3\. madde için, $\lambda$ ile çarpma bir $J \cong \lambda J$ izomorfizmasıdır; bu, yönlerden birini verir. Tersine, $M = R^{n-1} \oplus J \subset K^n$ ve $M' = R^{m-1} \oplus J' \subset K^m$ ile $f \colon M \to M'$ bir izomorfizma olsun. Ranklar $n$ ve $m$'dir, dolayısıyla $n = m$ olur. $f$ dönüşümü, matrisi $U$ ve $\det U \ne 0$ olan bir $K$-doğrusal $K^n \to K^n$ izomorfizmasına genişler. $K^n$'nin bir $M$ alt modülü için $D(M)$, $m_i \in M$ sütunlarıyla bütün $\det(m_1, \dots, m_n)$'lerin ürettiği, $K$'nin $R$-alt modülü olsun. $M = R^{n-1} \oplus J$ için $D(M) = J$ olur. Gerçekten, determinantın her teriminin son satırdan tek bir çarpanı vardır ve bu $J$ içindedir, öteki çarpanlar ise $R$ içindedir. Ayrıca $c \in J$ için $\det(e_1, \dots, e_{n-1}, ce_n) = c$ olur. Aynı biçimde $D(M') = J'$ olur. $\det(Um_1, \dots, Um_n) = \det U \cdot \det(m_1, \dots, m_n)$ ve $f(M) = M'$ olduğundan $J' = \det U \cdot J$ buluruz.
:::

::: lean thm:dede-steinitz
:::

Demek ki sonlu üreteçli burulmasız bir $M \ne 0$ modülünü, rankı ve $\operatorname{Cl}(R)$ içindeki tek bir sınıf, yani *Steinitz sınıfı* belirler. Modül ancak ve ancak bu sınıf aşikâr ise serbesttir. Bir $n \ge 1$ rankı ile bir sınıftan oluşan her çift ortaya çıkar. Teorem A6'nın sözünü tutar: bir sayı cisminin tam sayılar halkası @prop:dede-closure gereğince bir Dedekind bölgesidir, dolayısıyla @thm:proj-steinitz, $R = \mathcal{O}_L$ durumudur.

Burulması olan sonlu üreteçli bir $M$ modülü de parçalanır. Burulma elemanları bir $T(M)$ alt modülü oluşturur ve $M/T(M)$ burulmasızdır, dolayısıyla projektiftir ve $M \cong T(M) \oplus M/T(M)$ olur. $T(M)$ modülü, $R/\mathfrak{p}^n$ modüllerinin bir direkt toplamıdır. Gerçekten, sonlu üreteçlidir, dolayısıyla onu sıfırdan farklı bir $a \in R$ sıfırlar. Demek ki $R$'nin, $a$'yı içeren sonlu sayıdaki asalda yerelleştirmesi üzerinde bir modüldür; bu yerelleştirme @exr:dede-semilocal gereğince bir esas ideal bölgesidir. Orada A4, @thm:snf-elementary uygulanır. @fig:dede-map, bölümün sonuçlarının birbirine nasıl bağlı olduğunu gösterir.

::: figure fig:dede-map {fig=a7-dede-map width=0.95}
Ana sonuçlar. Üst satırda, soldan sağa: değerleme halkaları, ayrık değerleme halkaları ve Dedekind bölgeleri; her adımın koşuluyla birlikte. Aşağıda, bir Dedekind bölgesi için bundan çıkanlar: idealleri tersinirdir, asallara ayrılır, sınıf grubu onları ölçer ve burulmasız modülleri sınıflandırır.
:::

::: check chk:dede-modules
1. $R = \mathbb{Z}[\sqrt{-5}]$ üzerinde $P \oplus Q \oplus Q'$ serbest midir?
2. Rankı $5$ olan projektif $\mathbb{Z}[\sqrt{-5}]$-modüllerinin kaç izomorfizma sınıfı vardır?
3. @thm:dede-steinitz teoreminden, $R \oplus J \cong R \oplus J'$ olmasının $J \cong J'$ olmasını gerektirdiğini gösterin.
:::
