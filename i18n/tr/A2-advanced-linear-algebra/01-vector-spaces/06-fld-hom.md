---
title: Doğrusal dönüşümler uzayı
source: content/A2-advanced-linear-algebra/01-vector-spaces/06-fld-hom.md
source_hash: "3f3e4f92"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A1 bir seferde tek bir doğrusal dönüşümü inceledi. $V$'den $W$'ye giden doğrusal dönüşümler de toplanabilir ve skalerlerle çarpılabilir. O zaman kendi başlarına bir uzay oluştururlar. Bölüm 3'teki dualite, Kesim II'deki operatörler ve Kesim IV'teki tensörler bu tür uzaylarda yaşar. Doğrusal dönüşümler, @def:linear-map içindeki gibi her cisim üzerinde tanımlanır: bütün $u$, $v$ vektörleri ve $F$ içindeki bütün $c$ skalerleri için $T(u + v) = Tu + Tv$ ve $T(cv) = cTv$.

## Hom(V, W)

::: definition def:fld-hom-space (Doğrusal dönüşümler uzayı)
$V$ ve $W$, $F$ üzerinde uzaylar olsun. $V$'den $W$'ye giden doğrusal dönüşümlerin $\operatorname{Hom}(V, W)$ kümesi şu işlemlerle donatılsın:
$$ (S + T)v = Sv + Tv , \qquad (cT)v = c(Tv) , $$
Bu uzaya $V$'den $W$'ye **doğrusal dönüşümler uzayı** (space of linear maps) denir. $\operatorname{Hom}(V, V)$ için $\operatorname{End}(V)$ yazarız. Bu, $V$ üzerindeki operatörlerin uzayıdır.
:::

::: lean def:fld-hom-space
:::

Doğrusal dönüşümlerin toplamları ve katları doğrusaldır ve $v \mapsto 0$ sıfır dönüşümü doğrusaldır. Bu yüzden $\operatorname{Hom}(V, W)$, $V$'den $W$'ye giden bütün fonksiyonların $W^V$ uzayının bir alt uzayıdır. Bu ad, işlemleri koruyan bir dönüşüm olan “homomorfizma”dan gelir. $\operatorname{End}(V)$ içinde bir çarpım da vardır: $ST$ bileşkesi. Bu cildin Kesim II'si onunla ilgilidir.

## Bir dönüşüm taban üzerinde serbesttir

A1, $F^n$ üzerindeki bir doğrusal dönüşümün taban vektörlerinin görüntüleriyle belirlendiğini ve bu görüntülerin istenildiği gibi seçilebileceğini gösterdi (@prop:map-from-basis). Aynısı her taban için geçerlidir.

::: theorem thm:fld-free-on-basis (Doğrusal dönüşüm taban üzerinde serbesttir)
$(v_i)_{i \in I}$, $V$'nin bir tabanı olsun ve $(w_i)_{i \in I}$, $W$ içinde indis kümesi aynı olan herhangi bir aile olsun. Her $i$ için $Tv_i = w_i$ olacak şekilde tek bir $T \colon V \to W$ doğrusal dönüşümü vardır.
:::

::: proof
$V$ içindeki her $v$, sonlu destekli tek bir $(c_i)$ ailesi için $\sum c_i v_i$ biçimindedir. $Tv = \sum c_i w_i$ tanımlayalım. Bu sonlu bir toplamdır. $u + v$ vektörünün koordinatları $u$ ve $v$ koordinatlarının toplamlarıdır, $cv$ vektörünün koordinatları ise $v$ koordinatlarının $c$ katıdır. Bu yüzden $T$ doğrusaldır. Koordinatları $i$ yerinde 1, başka yerlerde 0 olan $v_i$ vektörünü $w_i$'ye gönderir. $S$, her $i$ için $Sv_i = w_i$ olan doğrusal bir dönüşüm ise doğrusallıktan $Sv = \sum c_i Sv_i = \sum c_i w_i = Tv$ olur, yani $S = T$.
:::

::: lean thm:fld-free-on-basis
:::

Başka bir deyişle, $T \mapsto (Tv_i)_{i \in I}$ dönüşümü, $\operatorname{Hom}(V, W)$ uzayından $W$ içinde $I$ ile indislenmiş bütün ailelerin $W^I$ uzayına bir izomorfizmadır. Ailelerin sonlu destekli olması gerekmez. Bölüm 3'te karşılaşılan bir asimetrinin kaynağı budur: $V$'nin bir tabanı, $\operatorname{Hom}(V, F)$ için yalnızca $V$ sonlu boyutlu olduğunda bir taban verir.

::: example ex:fld-hom-polynomials (Polinomlar üzerinde doğrusal dönüşümler)
$T \colon F[x] \to F$ doğrusal dönüşümü, $a_k = T(x^k)$ sayılarıyla belirlenir ve bu sayılar herhangi bir dizi olabilir. Her $k$ için $a_k = 1$ dizisi $p \mapsto p(1)$ dönüşümünü, yani 1'deki değeri verir. $a_k = k$ dizisi $p \mapsto p'(1)$ dönüşümünü verir. Böylece $\operatorname{Hom}(F[x], F)$, $F^{\mathbb{N}}$'nin bir kopyasıdır, $F[x]$ ise $F^{(\mathbb{N})}$'nin bir kopyasıdır ve bu uzaylar aynı değildir.
:::

## Hom(V, W) uzayının boyutu

Sonlu boyutta A1'in matrisleri $\operatorname{Hom}(V, W)$ uzayına koordinatlar verir. $V$'nin bir $v_1, \dots, v_n$ tabanını ve $W$'nin bir $w_1, \dots, w_m$ tabanını sabitleyin. $T$'nin matrisinin $j$ sütununda $Tv_j$ vektörünün koordinatları bulunur. $T$'den matrisine giden dönüşüm doğrusaldır, çünkü $(S + T)v_j$ vektörünün koordinatları koordinatların toplamlarıdır. @thm:fld-free-on-basis gereğince bu dönüşüm birebir ve örtendir, çünkü sütunlar istenildiği gibi seçilebilir. Demek ki bu, $\operatorname{Hom}(V, W)$ uzayından $F^{m \times n}$ uzayına bir izomorfizmadır.

::: proposition prop:fld-dim-hom (Doğrusal dönüşümler uzayının boyutu)
$V$ ve $W$ sonlu boyutluysa $\dim \operatorname{Hom}(V, W) = \dim V \cdot \dim W$ olur. Bir taban, $1 \le i \le m$ ve $1 \le j \le n$ için $E_{ij} v_j = w_i$ ve $k \neq j$ için $E_{ij} v_k = 0$ olan $E_{ij}$ dönüşümleriyle verilir.
:::

::: proof
$F^{m \times n}$ uzayına giden izomorfizma, $E_{ij}$ dönüşümünü $(i, j)$ yerinde 1, başka yerlerde 0 olan matrise gönderir. Bu $mn$ matris $F^{m \times n}$ uzayının bir tabanını oluşturur: $A$ matrisi $\sum_{i, j} a_{ij}E_{ij}$ bileşimidir ve bu bileşim yalnızca bütün $a_{ij}$ sıfır olduğunda sıfırdır. Bir izomorfizma bir tabanı bir tabana götürür.
:::

::: lean prop:fld-dim-hom
:::

@fig:fld-hom-grid içindeki resim, $V = F^3$ ve $W = F^2$ için altı dönüşümü gösteriyor. Sonlu bir $\mathbb{F}_q$ cismi üzerinde önerme doğrusal dönüşümleri sayar: $\mathbb{F}_q^n$'den $\mathbb{F}_q^m$'ye her matris için bir tane olmak üzere $q^{mn}$ doğrusal dönüşüm vardır. Örneğin $\mathbb{F}_2^2$ uzayının $2^4 = 16$ operatörü vardır ve @exr:fld-dim-hom alıştırmasında bunlardan kaç tanesinin tersinir olduğu bulunur.

::: figure fig:fld-hom-grid {fig=a2-fld-hom-grid width=0.95}
$\operatorname{Hom}(F^3, F^2)$ uzayının tabanı. $E_{ij}$ dönüşümü, $F^3$ uzayının $e_j$ taban vektörünü $F^2$ uzayının $e_i$ taban vektörüne, diğer iki taban vektörünü 0'a gönderir. Matrisinde tek bir 1 vardır. Her $2 \times 3$ matris bu altı dönüşümün bir bileşimidir.
:::

::: pitfall pit:fld-hom-infinite (Boyut formülü sonsuz boyutta geçersizdir)
Sonsuz boyutlu bir $V$ için $\dim \operatorname{Hom}(V, W) = \dim V \cdot \dim W$ formülü yanlıştır. @ex:fld-hom-polynomials gereğince $\operatorname{Hom}(\mathbb{Q}[x], \mathbb{Q})$, $\mathbb{Q}^{\mathbb{N}}$'nin bir kopyasıdır ve bu uzayın sayılabilir bir tabanı yoktur (@prop:fld-sequences-no-countable-basis). Oysa $\dim \mathbb{Q}[x] \cdot \dim \mathbb{Q}$ sayılabilirdir.
:::

::: check chk:fld-hom
1. $\dim \operatorname{Hom}(\mathbb{R}^3, \mathbb{R}^4)$ kaçtır? Derecesi en çok 2 olan gerçek polinomların uzayı $\mathcal{P}_2$ olmak üzere $\dim \operatorname{End}(\mathcal{P}_2)$ kaçtır?
2. $\begin{bmatrix} 1 & 2 & 0 \\ 0 & -1 & 3 \end{bmatrix}$ matrisini $E_{ij}$ dönüşümlerinin bir bileşimi olarak yazın.
3. $T(1, 0) = 2$, $T(0, 1) = 5$ ve $T(1, 1) = 6$ olan, $\mathbb{R}^2$'den $\mathbb{R}$'ye bir $T$ doğrusal dönüşümü var mı?
:::
