---
title: "Bir asalın üstündeki asallar"
source: content/T2-algebraic-number-theory/04-ramification/02-ramk-efg.md
source_hash: "1ed17ab5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$K \subseteq L$ sayı cisimleri olsun. $K$'nin bir $\mathfrak{p}$ asalı, $\mathcal{O}_L$'nin $\mathfrak{p}\mathcal{O}_L$ idealini üretir ve bu ideal $L$'nin asallarının bir çarpımıdır. Bu kısımda çarpımı betimleyen sayılara ad veriyor ve aralarında her zaman geçerli olan biricik bağıntıyı ispatlıyoruz.

## Dallanma indeksi ve kalan sınıfı derecesi

@lem:idfn-extension gereğince $\mathfrak{p}\mathcal{O}_L \cap K = \mathfrak{p}$, dolayısıyla $\mathfrak{p}\mathcal{O}_L \neq \mathcal{O}_L$ olur. O hâlde en az bir asal çarpan vardır. $L$'nin bir $\mathfrak{P}$ asalı ancak ve ancak $\mathfrak{P} \cap \mathcal{O}_K = \mathfrak{p}$ ise $\mathfrak{p}\mathcal{O}_L$'nin bir çarpanıdır. $\mathfrak{P}$, $\mathfrak{p}\mathcal{O}_L$'yi bölerse $\mathfrak{P} \cap \mathcal{O}_K$, $\mathfrak{p}$ maksimal idealini içeren bir asal idealdir, dolayısıyla $\mathfrak{p}$'dir. Karşıtı, içermek bölmek olduğu için geçerlidir (@prop:idfn-divides). Bu durumda $\mathfrak{P}$'nin $\mathfrak{p}$'nin *üstünde* olduğunu söyleriz. O zaman $\mathcal{O}_K \subseteq \mathcal{O}_L$ içermesi, sonlu cisimlerin, yani kalan sınıfı cisimlerinin bir $\mathcal{O}_K/\mathfrak{p} \to \mathcal{O}_L/\mathfrak{P}$ içermesini verir.

::: definition def:ramk-ef (Dallanma indeksi ve kalan sınıfı derecesi)
$L$'nin $\mathfrak{P}$ asalı $K$'nin $\mathfrak{p}$ asalının üstünde olsun. $\mathfrak{P}$ ile gösterilen **asal idealin dallanma indeksi** (ramification index of a prime ideal), $\mathfrak{p}$ üzerinde, şu üstür:
$$ e(\mathfrak{P}/\mathfrak{p}) = v_{\mathfrak{P}}(\mathfrak{p}\mathcal{O}_L) \geq 1 . $$ {#eq:ramk-e}
$\mathfrak{P}$'nin $\mathfrak{p}$ üzerindeki **kalan sınıfı derecesi** (residue degree), $f(\mathfrak{P}/\mathfrak{p}) = [\mathcal{O}_L/\mathfrak{P} : \mathcal{O}_K/\mathfrak{p}]$ derecesidir.
:::

::: lean def:ramk-ef
:::

Demek ki $\operatorname{N}\mathfrak{P} = (\operatorname{N}\mathfrak{p})^{f(\mathfrak{P}/\mathfrak{p})}$ olur. $K = \mathbb{Q}$ ve $\mathfrak{p} = p\mathbb{Z}$ için $\mathfrak{P}$'nin $p$'nin üstünde olduğunu söyleriz ve $f$, $\operatorname{N}\mathfrak{P} = p^f$ içindeki üstür. Asallar belli olduğunda $e$ ve $f$ yazıyoruz. $f$ kalan sınıfı derecesinin, değişkenini her zaman gösteren bir $f(x)$ polinomuyla hiçbir ilgisi yoktur.

$\mathfrak{P}$, $\mathfrak{p}$'nin ve $\mathfrak{p}$, $F$'nin $\mathfrak{q}$ asalının üstünde olmak üzere, bir $F \subseteq K \subseteq L$ kulesinde her iki sayı da çarpılır:
$$ e(\mathfrak{P}/\mathfrak{q}) = e(\mathfrak{P}/\mathfrak{p})\,e(\mathfrak{p}/\mathfrak{q}) , \qquad f(\mathfrak{P}/\mathfrak{q}) = f(\mathfrak{P}/\mathfrak{p})\,f(\mathfrak{p}/\mathfrak{q}) . $$ {#eq:ramk-tower-ef}
$f$ için bu, cisim dereceleri için kule yasasıdır. $e$ için, $\mathfrak{q}\mathcal{O}_K$'yi asallara ayırın ve her çarpanı $\mathcal{O}_L$'ye genişletin. $\mathfrak{P}$ çarpanı yalnızca $\mathfrak{p}\mathcal{O}_L$'de vardır, çünkü $\mathfrak{P}$, $K$'nin yalnızca bir asalının üstündedir.

## Çarpımların toplamı

::: theorem thm:ramk-fundamental (Bir asalın üstündeki dereceler toplanır)
$K \subseteq L$ sayı cisimleri ve $\mathfrak{p}$, $K$'nin bir asalı olsun. $\mathfrak{P}_1, \dots, \mathfrak{P}_g$, $L$'nin $\mathfrak{p}$'nin üstündeki asalları ve $e_i = e(\mathfrak{P}_i/\mathfrak{p})$, $f_i = f(\mathfrak{P}_i/\mathfrak{p})$ olsun. O zaman şu geçerlidir:
$$ \sum_{i=1}^{g} e_if_i = [L : K] . $$ {#eq:ramk-fundamental}
:::

::: lean thm:ramk-fundamental
:::

$K = \mathbb{Q}$ için norm tek satırlık bir ispat verir: $p^n = \operatorname{N}(p\mathcal{O}_L) = \prod \operatorname{N}\mathfrak{P}_i^{e_i} = p^{\sum e_if_i}$. Genel durumda aynı sayımı, $k = \mathcal{O}_K/\mathfrak{p}$ üzerinde bir vektör uzayı olarak $\mathcal{O}_L/\mathfrak{p}\mathcal{O}_L$ halkası için istiyoruz. Güçlük, $\mathcal{O}_L$'nin $\mathcal{O}_K$ üzerinde bir tabanı olmayabilmesidir (A7, @thm:dede-steinitz ile karşılaştırın). $\mathfrak{p}$'de yerelleştirdikten sonra bir tabanı vardır.

::: proof
$n = [L : K]$ ve $S = \mathcal{O}_K \setminus \mathfrak{p}$ olsun. $A = S^{-1}\mathcal{O}_K$, $\mathfrak{p}$'deki yerelleştirme ve $B = S^{-1}\mathcal{O}_L$ olsun; ikisi de $L$'nin içindedir.

*1. adım: $B$, rankı $n$ olan bir serbest $A$-modülüdür.* $A$ halkası bir ayrık değerleme halkasıdır (A7, @prop:dede-local), dolayısıyla bir esas ideal bölgesidir. $\mathcal{O}_L$ grubu sonlu üreteçlidir (@thm:nfld-integral-basis), dolayısıyla $B$ sonlu üreteçli bir $A$-modülüdür. $L$ cisminin içinde olduğundan burulmasızdır. Demek ki serbesttir (A4, @cor:snf-torsion-free). $B$'nin $A$ üzerindeki bir tabanı $K$ üzerinde bağımsızdır. $L$'yi $K$ üzerinde gerer, çünkü $L$'nin her elemanı, $L$'nin bir tam sayısının pozitif bir tam sayıya bölünmüş hâlidir (@prop:nfld-fractions). Demek ki $n$ elemanı vardır. O hâlde $B/\mathfrak{p}B$, $A/\mathfrak{p}A$ üzerinde boyutu $n$ olan bir vektör uzayıdır.

*2. adım: yerelleştirme bölüm halkalarını değiştirmez.* $\mathcal{O}_L/\mathfrak{p}\mathcal{O}_L \to B/\mathfrak{p}B$ dönüşümünün bir izomorfizma olduğunu gösteriyoruz. $y \in \mathcal{O}_L$ ve $s \in S$ olsun. $\mathfrak{p}$ maksimal olduğundan $1 - st \in \mathfrak{p}$ olan bir $t \in \mathcal{O}_K$ vardır. O zaman $y/s - ty = (1 - st)y/s$, $\mathfrak{p}B$ içindedir, dolayısıyla dönüşüm örtendir. Şimdi $y \in \mathcal{O}_L \cap \mathfrak{p}B$ olsun. O zaman bir $s \in S$ için $sy \in \mathfrak{p}\mathcal{O}_L$ olur ve $t$ önceki gibi alınınca $y = t(sy) + (1 - st)y$, $\mathfrak{p}\mathcal{O}_L$ içindedir. Demek ki dönüşüm birebirdir. Aynı biçimde $k = \mathcal{O}_K/\mathfrak{p}$, $A/\mathfrak{p}A$'ya izomorftur. Demek ki şu geçerlidir:
$$ \dim_k \mathcal{O}_L/\mathfrak{p}\mathcal{O}_L = n . $$ {#eq:ramk-dimension}

*3. adım: öteki sayım.* Çin kalan teoremi (A4, @thm:rcrt-crt) gereğince şu geçerlidir:
$$ \mathcal{O}_L/\mathfrak{p}\mathcal{O}_L \cong \mathcal{O}_L/\mathfrak{P}_1^{e_1} \times \dots \times \mathcal{O}_L/\mathfrak{P}_g^{e_g} . $$ {#eq:ramk-crt}
$\mathfrak{P}$, üssü $e$ ve kalan sınıfı derecesi $f$ olmak üzere, $\mathfrak{P}_i$'lerden biri olsun. $\mathcal{O}_L/\mathfrak{P}^e$ halkasının, $j = 0, \dots, e$ için $\mathfrak{P}^j/\mathfrak{P}^e$ alt uzaylarından oluşan zinciri vardır. Her $j \geq 0$ için şunu iddia ediyoruz:
$$ \mathfrak{P}^j/\mathfrak{P}^{j+1} \cong \mathcal{O}_L/\mathfrak{P} \quad \text{bir } \mathcal{O}_L\text{-modülü olarak}. $$ {#eq:ramk-graded}
$\alpha \in \mathfrak{P}^j$'yi $\alpha \notin \mathfrak{P}^{j+1}$ olacak biçimde seçin ve $x \in \mathcal{O}_L$'yi $\alpha x$'in yan kümesine gönderin. Dönüşümün görüntüsü $\alpha\mathcal{O}_L + \mathfrak{P}^{j+1}$ idealinden gelir. Bu idealin $\mathfrak{P}$'deki üssü $j$, öteki üsleri $0$'dır, dolayısıyla $\mathfrak{P}^j$'dir ve dönüşüm örtendir. Çekirdek, $v_{\mathfrak{P}}(\alpha x) \geq j + 1$ olan $x$'lerden, yani $\mathfrak{P}$'den oluşur. Bu, iddiayı ispatlar. Demek ki zincirin $e$ basamağının her birinin $k$ üzerindeki boyutu $f$'dir ve $\dim_k \mathcal{O}_L/\mathfrak{P}^e = ef$ olur. Şimdi @eq:ramk-dimension ve @eq:ramk-crt teoremi verir.
:::

::: corollary cor:ramk-norm-extension (Genişletilmiş bir idealin normu)
$\mathfrak{a}$, $\mathcal{O}_K$'nin sıfırdan farklı bir ideali olsun. O zaman $\operatorname{N}(\mathfrak{a}\mathcal{O}_L) = (\operatorname{N}\mathfrak{a})^{[L : K]}$ olur.
:::

::: proof
Her iki taraf da $\mathfrak{a}$'ya göre çarpımsaldır (@thm:idfn-norm-multiplicative), dolayısıyla $\mathfrak{a} = \mathfrak{p}$ bir asal olsun. O zaman sol taraf $\prod \operatorname{N}\mathfrak{P}_i^{e_i} = \prod (\operatorname{N}\mathfrak{p})^{e_if_i}$'dir. @eq:ramk-fundamental eşitliğini kullanın.
:::

::: lean cor:ramk-norm-extension
:::

## Biçimlerin adları

::: definition def:ramk-splitting (Parçalanan, atıl, dallanan)
$\mathfrak{p}$, $K$'nin bir asalı olsun ve $e_i$, $f_i$ ve $g$, @thm:ramk-fundamental teoremindeki gibi olsun.

1. $g = [L : K]$ ise $\mathfrak{p}$, $L$'de bir **tam parçalanan asal**dır (prime that splits completely). O zaman bütün $e_i$ ve $f_i$'ler $1$'dir.
2. $\mathfrak{p}\mathcal{O}_L$, $L$'nin bir asalı ise $\mathfrak{p}$, $L$'de bir **atıl asal**dır (inert prime). O zaman $g = 1$, $e_1 = 1$ ve $f_1 = [L : K]$'dir.
3. $e_i$'lerden en az biri $1$'den büyükse $\mathfrak{p}$, $L$'de bir **dallanan asal**dır (ramified prime); bütün $e_i$'ler $1$ ise $\mathfrak{p}$, $L$'de *dallanmamış*tır.
4. $g = 1$ ve $e_1 = [L : K]$ ise $\mathfrak{p}$, $L$'de *tam dallanır*. O zaman $f_1 = 1$'dir.
:::

::: lean def:ramk-splitting
:::

Kuadratik bir cisimde bu durumlar her $p$'yi kapsar. $e_if_i$'lerin toplamı $2$'dir, dolayısıyla $p$ tam parçalanır, atıldır ya da tam dallanır. A7, @prop:dede-quadratic-primes önermesindeki $\mathbb{Z}[\sqrt{-5}]$ kuralı artık şöyle okunur: $2$ ve $5$ dallanır, $3$ ve $7$ tam parçalanır, $11$ ise atıldır (@fig:ramk-spec).

::: figure fig:ramk-spec {fig=t2-ramk-spec width=0.95}
$\mathbb{Z}[\sqrt{-5}]$'in $2$, $3$, $5$, $7$ ve $11$'in üstündeki asalları. $2$ ve $5$'in üstünde iki yaprak birbirine değer ve $e = 2$ olan tek bir asal vardır. $3$ ve $7$'nin üstünde $e = f = 1$ olan iki asal vardır. $11$'in üstünde de yapraklar tek bir büyük noktada birleşir, ama orada $e = 1$'dir: bu, $f = 2$ olan $(11)$ asalıdır.
:::

Derecesi $3$ olan bir cismin daha çok biçimi vardır ve bunlardan üçü @fig:ramk-efg içindedir. Sıradaki kısım bunların nasıl bulunacağını gösterir. $5$'in üstünde, kalan sınıfı dereceleri farklı olan iki asal vardır. Demek ki $5$ ne atıldır ne de tam parçalanır.

::: figure fig:ramk-efg {fig=t2-ramk-efg width=0.95}
$K = \mathbb{Q}(\sqrt[3]{2})$ içinde $5$, $7$ ve $31$'in üstündeki asallar. Bunların hepsi dallanmamıştır ve her dal, $f$ kalan sınıfı derecesini taşır. Her ağaçta $f$ sayılarının toplamı $[K : \mathbb{Q}] = 3$'tür.
:::

::: pitfall pit:ramk-relative
Bu sözcükler bir asala değil, bir genişlemeye aittir. $2$ asalı $\mathbb{Q}(\sqrt5)$'te atıldır, $\mathbb{Q}(\sqrt{-7})$'de tam parçalanır ve $\mathbb{Q}(i)$'de dallanır. Ayrıca dallanan bir asal tam dallanmayabilir. Dallanan bir $p$'nin üstünde, $e = 2$ olan bir asalın yanında $e = 1$ olan bir asal bulunabilir; bunu @sec:ramk-discriminant kısmında $p = 503$ için göreceğiz.
:::

::: check chk:ramk-efg
1. Bir $\mathfrak{p}$ asalı, derecesi $4$ olan bir genişlemede dallanmamıştır. Olanaklı $f_1 \leq \dots \leq f_g$ kalan sınıfı derecelerini listeleyin.
2. $[L : K] = 5$ olsun ve $\mathfrak{p}$'nin üstünde, $f_1 = f_2 = 1$ olan tam iki asal bulunsun. Olanaklı $(e_1, e_2)$ çiftleri hangileridir? $\mathfrak{p}$ dallanır mı?
3. $p$, $L$'de tam parçalansın ve $K \subseteq L$ olsun. $p$'nin $K$'de tam parçalandığını göstermek için @eq:ramk-tower-ef eşitliğini kullanın.
:::
