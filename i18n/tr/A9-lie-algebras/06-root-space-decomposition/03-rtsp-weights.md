---
title: "Ağırlıklar ve ağırlık uzayları"
source: content/A9-lie-algebras/06-root-space-decomposition/03-rtsp-weights.md
source_hash: "8c2bb08d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir köşegen matrisin özdeğerleri vardır. Köşegen matrislerden oluşan bir uzayda ise bunların yerini doğrusal fonksiyonlar alır.

## Ortak özuzaylar

::: definition def:rtsp-weight (Ağırlıklar)
$H$, $\mathbb{C}$ üzerinde yarı basit bir $L$ Lie cebirinin bir toral alt cebiri, $V$ sonlu boyutlu bir $L$-modülü ve $\mu \in H^*$ olsun. Şöyle koyarız:
$$ V_\mu = \{v \in V : h v = \mu(h)v \ \text{ şunların her biri için: } h \in H\} . $$
$V_\mu \neq 0$ olduğunda $\mu$ fonksiyonuna $V$'nin, yani bu **modülün ağırlığı** (weight of a module) denir; ağırlık $H$'ye göredir.
:::

::: lean def:rtsp-weight
:::

::: definition def:rtsp-weight-space (Ağırlık uzayları)
$\mu$, $V$'nin $H$'ye göre bir ağırlığı ise $V_\mu$'ye $\mu$'nün **ağırlık uzayı** (weight space) denir. $\dim V_\mu$ sayısı $\mu$ ağırlığının katlılığıdır.
:::

::: lean def:rtsp-weight-space
:::

Demek ki bir ağırlık, bütün $h \in H$'lerin ortak bir özvektör üzerindeki özdeğerlerini kaydeder. $L = \mathfrak{sl}_2$ ve $H = \mathbb{C}h$ için bir $\mu$ fonksiyonu $\mu(h)$ sayısından bilinir ve $V_\mu$, $h$'nin bu sayı için özuzayıdır. Bu, @def:sltw-weight tanımındaki ağırlık uzayıdır.

::: proposition prop:rtsp-weight-decomposition (Ağırlık uzaylarına ayrışım) {lean="none: needs toral subalgebras, which Mathlib does not have"}
$H$, $L$'nin bir toral alt cebiri ve $V$ sonlu boyutlu bir $L$-modülü olsun.

1. $V$'nin yalnızca sonlu sayıda ağırlığı vardır ve $V$, ağırlık uzaylarının direkt toplamıdır.
2. $W \subseteq V$, her $h \in H$ için $hW \subseteq W$ olan bir alt uzay ise $W$, $W \cap V_\mu$ uzaylarının direkt toplamıdır.
:::

::: proof
1. $h_1, \dots, h_r$, $H$'nin bir tabanı olsun. Her $h_i$, $L$'nin yarı basit bir elemanıdır, dolayısıyla $V$ üzerinde köşegenleştirilebilir bir operatörle etki eder (@thm:ssla-preserve-jordan). $H$ değişmeli olduğundan (@prop:rtsp-toral-abelian) bu operatörler birbiriyle değişmelidir. @lem:rtsp-common-basis gereğince $V$'nin, bazı sayılar için $h_iv_j = \mu_j(h_i)v_j$ olan bir $v_1, \dots, v_d$ tabanı vardır; bu sayılar $\mu_j \in H^*$ fonksiyonlarını tanımlar. Doğrusallıktan her $h \in H$ için $hv_j = \mu_j(h)v_j$'dir. Demek ki $v_j \in V_{\mu_j}$'dir ve $V$, $V_{\mu_1}, \dots, V_{\mu_d}$ uzaylarının toplamıdır.

Şimdi $v = \sum_j c_jv_j$, bir $\mu \in H^*$ için $V_\mu$'nün içinde olsun. $hv = \mu(h)v$ eşitliğinde katsayıları karşılaştırmak, her $h$ için $c_j(\mu_j(h) - \mu(h)) = 0$ verir. Demek ki $\mu_j \neq \mu$ olduğunda $c_j = 0$'dır. Bu, $V_\mu$'nün $\mu_j = \mu$ olan $v_j$'lerin germesi olduğunu gösterir. Demek ki ağırlıklar, $\mu_1, \dots, \mu_d$ arasındaki farklı fonksiyonlardır ve ağırlık uzaylarının toplamı direkttir.

2. $h_1, \dots, h_r$'nin operatörlerinin $W$'ye kısıtlamaları birbiriyle değişmelidir ve köşegenleştirilebilirdir (@lem:inv-restriction-diagonalizable). Demek ki $W$'nin ortak özvektörlerden oluşan bir tabanı vardır ve bunların her biri bir $W \cap V_\mu$'nün içindedir. Bu uzaylar farklı $V_\mu$ uzaylarının içinde olduğundan toplamları direkttir.
:::

::: example ex:rtsp-weights-tensor ($\mathbb{C}^3 \otimes \mathbb{C}^3$'ün ağırlıkları)
$L = \mathfrak{sl}_3$ olsun ve $H$ köşegen matrisler olsun. $\mathbb{C}^3$ üzerinde $e_i$ vektörünün ağırlığı $\varepsilon_i$'dir. Tensör çarpımı üzerinde $h(v \otimes w) = hv \otimes w + v \otimes hw$'dir, dolayısıyla
$$ h(e_i \otimes e_j) = (h_i + h_j)\, e_i \otimes e_j . $$
Dokuz $e_i \otimes e_j$ vektörü ortak özvektörlerdir. Ağırlıklar, katlılığı $1$ olan $2\varepsilon_i$ ve $i < j$ için katlılığı $2$ olan $\varepsilon_i + \varepsilon_j$'dir ve $3 + 3 \cdot 2 = 9$'dur (@fig:rtsp-weight-spaces). Bu altı fonksiyon $H$ üzerinde birbirinden farklıdır: örneğin $h = \operatorname{diag}(4, 1, -5)$ için $8, 2, -10, 5, -1, -4$ bulunur. $\varepsilon_1 + \varepsilon_2$'nin ağırlık uzayı $e_1 \otimes e_2$ ile $e_2 \otimes e_1$'in germesidir. $H$ üzerinde $\varepsilon_1 + \varepsilon_2 + \varepsilon_3 = 0$ olduğundan bu ağırlık aynı zamanda $-\varepsilon_3$'tür.
:::

::: figure fig:rtsp-weight-spaces {fig=a9-rtsp-weight-spaces width=0.85}
$\mathbb{C}^3 \otimes \mathbb{C}^3$'ün altı ağırlık uzayı, sütunlar olarak. Her $2\varepsilon_i$'nin üzerinde yüksekliği $1$ olan bir sütun, her $\varepsilon_i + \varepsilon_j$'nin üzerinde yüksekliği $2$ olan bir sütun durur. Her kutu bir $e_i \otimes e_j$ vektörüdür ve $ij$ diye yazılır.
:::

## Adjoint modül

$L$ cebirinin kendisi, $x$ elemanı $\operatorname{ad} x$ ile etki etmek üzere, bir $L$-modülüdür. $\alpha \in H^*$ için ağırlık uzayları şunlardır:
$$ L_\alpha = \{x \in L : [h, x] = \alpha(h)x \ \text{ şunların her biri için: } h \in H\}, $$ {#eq:rtsp-l-alpha}
ve $L_\alpha$ sembolünü bu uzay $0$ olduğunda da kullanırız. $L_0$ uzayı bütün $H$ ile değişmeli elemanlardan oluşur. $\mathfrak{sl}_3$ için ağırlıklar $0$ ve Kısım 6.1'deki altı fonksiyondur.

$L_\alpha$'nın elemanları her modülün ağırlık uzaylarını $\alpha$ kadar kaydırır. $\mathfrak{sl}_2$ için bu, @prop:sltw-raise-lower önermesidir: $e$ ağırlığı $2$ yükseltir, $f$ ise $2$ alçaltır.

::: proposition prop:rtsp-additive (Ağırlıklar toplanır)
$H$, $L$'nin bir toral alt cebiri, $\alpha, \beta, \mu \in H^*$ ve $V$ sonlu boyutlu bir $L$-modülü olsun. O zaman
$$ L_\alpha V_\mu \subseteq V_{\mu + \alpha}, \qquad [L_\alpha, L_\beta] \subseteq L_{\alpha + \beta} . $$
$\alpha \neq 0$ ve $x \in L_\alpha$ ise $x$, $V$ üzerinde nilpotent bir operatör olarak etki eder ve $\operatorname{ad} x$ nilpotenttir.
:::

::: proof
$x \in L_\alpha$, $v \in V_\mu$ ve $h \in H$ olsun. O zaman $h(xv) = [h, x]v + x(hv) = \alpha(h)xv + \mu(h)xv = (\mu + \alpha)(h)\,xv$'dir. Demek ki $xv \in V_{\mu + \alpha}$'dır. İkinci kapsama, birincinin adjoint modül için olanıdır.

$\alpha \neq 0$ olsun. Tümevarımla $x^kV_\mu \subseteq V_{\mu + k\alpha}$'dır. $\mu, \mu + \alpha, \mu + 2\alpha, \dots$ fonksiyonlarının hepsi birbirinden farklıdır ve $V$'nin sonlu sayıda ağırlığı vardır. Demek ki büyük $k$ için $x^kV_\mu = 0$'dır. Aynı $k$ bütün $\mu$ ağırlıkları için iş görür ve $V$, ağırlık uzaylarının toplamıdır. Demek ki $V$ üzerinde $x^k = 0$'dır.
:::

::: lean prop:rtsp-additive
:::

@fig:rtsp-additivity içindeki resim birinci kapsamayı $\mathbb{C}^3 \otimes \mathbb{C}^3$ üzerinde $\alpha = \varepsilon_1 - \varepsilon_2$ için gösterir. $L_\alpha$ uzayı $E_{12}$'nin gerdiği doğrudur ve $E_{12}$, $e_2 \otimes e_2$'yi ağırlığı $2\varepsilon_2 + \alpha = \varepsilon_1 + \varepsilon_2$ olan $e_1 \otimes e_2 + e_2 \otimes e_1$'e götürür.

::: figure fig:rtsp-additivity {fig=a9-rtsp-additivity width=0.7}
$\mathbb{C}^3 \otimes \mathbb{C}^3$'ün düzlemdeki altı ağırlığı. Üç ok, $\alpha = \varepsilon_1 - \varepsilon_2$ olmak üzere $L_\alpha$'nın kaydırmalarını gösterir. Kendisinden ok çıkmayan bir ağırlığın ağırlık uzayını $L_\alpha$, $0$'a götürür.
:::

## Ağırlık uzaylarını hesaplama

Bir matris Lie cebiri ve köşegen matrislerden oluşan bir $H$ uzayı için adjoint modülün ağırlıkları özdeğer hesabı gerektirmez. Bir $x = \sum x_{ij}E_{ij}$ matrisi, tek tek $\varepsilon_i - \varepsilon_j$ ağırlıklarının $H$'ye kısıtlanmışlarına ait parçalarının toplamıdır. İki yerin $H$ üzerindeki ağırlığı aynı olabilir. O zaman bunlar aynı parçaya aittir.

::: algorithm alg:rtsp-weights (Adjoint modülün ağırlık uzayları)
Girdi: bir $L \subseteq \mathfrak{gl}_n$ Lie cebirinin bir tabanı ve köşegen matrislerden oluşan bir $H \subseteq L$ uzayının bir $a_1, \dots, a_r$ tabanı. Çıktı: $H$'nin $L$ üzerindeki ağırlıkları, her biri ağırlık uzayının bir tabanıyla birlikte.

1. Her $(i, j)$ yeri için $w_{ij}$, $k = 1, \dots, r$ için $(a_k)_{ii} - (a_k)_{jj}$ sayılarının listesi olsun.
2. Her $x$ taban elemanını parçalara ayırın: $w$'nin parçasının, $w_{ij} = w$ olan yerlerdeki elemanları $x$'in elemanlarıdır, öteki yerlerdekiler $0$'dır.
3. Her $w$ için sıfırdan farklı parçaları toplayın. Bir parçayı, kendisinden önce tutulan parçalardan doğrusal bağımsız olduğunda tutun.
4. $w$ listelerini, tutulan parçalarla birlikte döndürün.
:::

$w$ listesi, bir ağırlığın $H$'nin tabanı üzerindeki değerlerini tutar. $H$ uzayı $\mathfrak{gl}_n$ üzerinde, $L$'yi $L$'nin içine götüren, birbiriyle değişmeli köşegenleştirilebilir operatörlerle etki eder. Bunların $L$'ye kısıtlamaları köşegenleştirilebilirdir (@lem:inv-restriction-diagonalizable), dolayısıyla $L$'nin ortak özvektörlerden oluşan bir tabanı vardır (@lem:rtsp-common-basis) ve parçalar $L$'nin içindedir. $w$'nin parçaları $L_w$'yi gerer, çünkü $L_w$'nin her elemanı taban elemanlarının bir bileşimidir ve kendi $w$ parçasına eşittir. Go'da köşegen matrisler `diag` listeleri olarak verilir ve `position` fonksiyonu $w_{ij}$'yi hesaplar.

```go file=examples/A9/roots/roots.go region=weights
spaces := map[string]*Space{}
for _, x := range l.Basis {
    parts := map[string]algebras.Matrix{}
    for i := range x {
        for j := range x[i] {
            if x[i][j].Sign() != 0 {
                w := position(diag, i, j) // the numbers a_k[i] - a_k[j]
                if parts[w.key()] == nil {
                    parts[w.key()] = algebras.Zero(len(x), len(x))
                }
                parts[w.key()][i][j].Set(x[i][j])
                if spaces[w.key()] == nil {
                    spaces[w.key()] = &Space{Weight: w}
                }
            }
        }
    }
    for k, part := range parts {
        spaces[k].add(part) // keeps part when it is independent
    }
}
return spaces
```

::: example ex:rtsp-so3-weights ($\mathfrak{so}_3$'teki parçalar)
$L$, $B(e_1, e_2) = 1$, $B(e_3, e_3) = 1$ ve öteki değerleri $0$ olan $B$ simetrik formunun cebiri olsun. Onunla Kısım 6.9'da $\mathfrak{so}_3$'ün bir kopyası olarak yeniden karşılaşırız. Tabanı $E_{11} - E_{22}$, $E_{13} - E_{32}$, $E_{23} - E_{31}$'dir. $H$, $a = E_{11} - E_{22}$'nin gerdiği doğru olsun; demek ki $a_{11} = 1$, $a_{22} = -1$, $a_{33} = 0$'dır. $(1, 3)$ ve $(3, 2)$ yerlerinin ikisinde de $w = 1$'dir. Demek ki $E_{13} - E_{32}$, ağırlığı $1$ olan tek bir parçadır. Aynı biçimde $E_{23} - E_{31}$'in ağırlığı $-1$'dir. Boyutların toplamı $1 + 1 + 1 = 3$'tür.
:::

## Killing formu karşıt ağırlıkları eşler

Killing formu hangi ağırlık uzaylarını birlikte görür? Yalnızca bir ağırlık ile onun negatifini.

::: proposition prop:rtsp-orthogonality (Ortogonal ağırlık uzayları)
$H$, $L$'nin bir toral alt cebiri, $L_\alpha$'lar adjoint modülün ağırlık uzayları ve $\alpha, \beta \in H^*$ olsun.

1. $\alpha + \beta \neq 0$ ise $\kappa(L_\alpha, L_\beta) = 0$'dır.
2. Killing formu $L_\alpha$ ile $L_{-\alpha}$'yı dejenere olmayan biçimde eşler: $L_\alpha$'daki her $x \neq 0$ için $\kappa(x, y) \neq 0$ olan bir $y \in L_{-\alpha}$ vardır. Demek ki $\dim L_\alpha = \dim L_{-\alpha}$'dır.
3. $\kappa$'nın $L_0$'a kısıtlaması dejenere değildir.
:::

::: proof
1. $(\alpha + \beta)(h) \neq 0$ olan bir $h \in H$ seçin. $x \in L_\alpha$ ve $y \in L_\beta$ olsun. Form değişmezdir (@prop:kill-invariant), dolayısıyla
$$ \alpha(h)\kappa(x, y) = \kappa([h, x], y) = -\kappa([x, h], y) = -\kappa(x, [h, y]) = -\beta(h)\kappa(x, y) . $$
Demek ki $(\alpha + \beta)(h)\,\kappa(x, y) = 0$ ve $\kappa(x, y) = 0$'dır.

2. $x \in L_\alpha$, her $y \in L_{-\alpha}$ için $\kappa(x, y) = 0$ olacak biçimde olsun. 1. maddeye göre her $\beta \neq -\alpha$ için $\kappa(x, L_\beta) = 0$'dır. $L$, ağırlık uzaylarının toplamı olduğundan $\kappa(x, L) = 0$'dır. Yarı basit bir cebirin Killing formu dejenere değildir (@thm:kill-cartan-semisimple), dolayısıyla $x = 0$'dır. Bu, $x \mapsto \kappa(x, \,\cdot\,)$'nin birebir bir $L_\alpha \to (L_{-\alpha})^*$ dönüşümü olduğunu ve $\dim L_\alpha \leq \dim L_{-\alpha}$ olduğunu gösterir. Aynı akıl yürütme $-\alpha$ için öteki eşitsizliği verir.

3. Bu, $\alpha = 0$ için 2. maddedir.
:::

::: lean prop:rtsp-orthogonality
:::

::: check chk:rtsp-weights
1. $\mathfrak{sl}_3$'ün köşegen matrislerinin $\operatorname{Sym}^2(\mathbb{C}^3)$ üzerindeki ağırlıklarını katlılıklarıyla birlikte bulun.
2. $H = 0$ olsun. $V \neq 0$ olan bir $L$-modülünün ağırlıkları nelerdir ve $L_0$ nedir?
3. $H$, $\mathfrak{sl}_3$'te $z = \operatorname{diag}(1, 1, -2)$'nin gerdiği doğru olsun. Adjoint modülün ağırlıklarını, $z$'deki değerleriyle ve katlılıklarıyla birlikte bulun.
:::
