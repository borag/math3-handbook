---
title: "Karşılaştırma"
source: content/N11-elliptic-equations/11-quasilinear-equations/02-eql-comparison.md
source_hash: "c15aceec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kuazi doğrusal denklemler

::: definition def:eql-quasilinear (Kuazi doğrusal eliptik denklemler)
Bir **kuazi doğrusal eliptik denklem** (quasilinear elliptic equation) ikinci türevlerde doğrusaldır; katsayıları çözüme ve onun gradyanına bağlı olabilir. Şunu inceliyoruz:
$$ Qu = - \sum_{i,j=1}^n a_{ij}(\nabla u) \, \partial_{ij} u = 0 , $$ {#eq:eql-quasilinear}
burada $a_{ij} = a_{ji} \in C^\infty(\mathbb{R}^n)$'dir ve $(a_{ij}(p))$ matrisi her $p \in \mathbb{R}^n$ için pozitif tanımlıdır.
:::

Genel biçim $-\sum a_{ij}(x, u, \nabla u) \, \partial_{ij} u + b(x, u, \nabla u) = 0$'dır. @eq:eql-quasilinear biçiminin ihtiyacımız olan iki örneği vardır.

- $a_{ij}(p) = \delta_{ij} - \frac{p_i p_j}{1 + |p|^2}$ ile minimal yüzey denklemi.
- $D^2 G(p)$ matrisi her $p$ için pozitif tanımlı olan bir $G \in C^\infty(\mathbb{R}^n)$ yoğunluğu için $\operatorname{div} \nabla G(\nabla u) = 0$ denklemi. Burada $a_{ij} = \partial_{ij} G$'dir (@eq:edg-nondivergence).

Bütün $p$'lere hizmet eden tek bir $a_0 > 0$ sabiti istemiyoruz. Tanım bunu yalnızca sınırlı $p$ için verir: $|p| \le K$ ise $(a_{ij}(p))$'nin özdeğerleri $K$'ye bağlı iki pozitif sayı arasındadır, çünkü bunlar kompakt bir küme üzerinde $p$'nin sürekli fonksiyonlarıdır. Eğim için bir sınırın bu kadar değerli olmasının nedeni budur.

Her $l(x) = \alpha + \beta \cdot x$ afin fonksiyonu $Ql = 0$'ı çözer ve $u$ bir çözümse $u + \alpha$ ve $u(\cdot + \tau)$ ötelemeleri de çözümdür. Bu üç olgu @sec:eql-boundary-gradient ve @sec:eql-interior-gradient kısımlarını taşır.

## İki çözüm

Denklem doğrusal değildir, dolayısıyla iki çözümün farkı aynı denklemi çözmez. Ama doğrusal *bir* denklemi çözer.

::: theorem thm:eql-comparison (Kuazi doğrusal denklemler için karşılaştırma)
$Q$, @def:eql-quasilinear tanımındaki gibi olsun ve $u, v \in C^2(U)$, $U$'da $Qu \le Qv$'yi sağlasın.

1. $u$ ve $v$, $\bar U$ üzerinde sürekli ve $\partial U$ üzerinde $u \le v$ ise $U$'da $u \le v$'dir.
2. $U$ bağlantılıysa, $U$'da $u \le v$ ise ve bir $x_1 \in U$ için $u(x_1) = v(x_1)$ ise $U$'da $u = v$'dir.
:::

::: proof
*Doğrusal denklem.* $w = u - v$ olsun. Analizin temel teoremi gereğince
$$ a_{ij}(\nabla u) - a_{ij}(\nabla v) = \sum_{k=1}^n \partial_k w \int_0^1 \partial_{p_k} a_{ij} \big( \nabla v + s \nabla w \big) \, ds . $$
Demek ki $Qu - Qv = - \sum a_{ij}(\nabla u) \, \partial_{ij} w - \sum \big( a_{ij}(\nabla u) - a_{ij}(\nabla v) \big) \, \partial_{ij} v$ şuna eşittir:
$$ Lw = - \sum_{i,j} a_{ij}(\nabla u) \, \partial_{ij} w + \sum_k b_k \, \partial_k w , \qquad b_k = - \sum_{i,j} \partial_{ij} v \int_0^1 \partial_{p_k} a_{ij} \big( \nabla v + s \nabla w \big) \, ds . $$ {#eq:eql-linearized}
Varsayım gereğince $U$'da $Lw \le 0$'dır. $V \Subset U$ olsun. Kompakt $\bar V$ kümesi üzerinde $u$ ve $v$'nin gradyanları ve ikinci türevleri sınırlıdır. Demek ki $L$, $V$'de sınırlı katsayılarla düzgün eliptiktir ve sıfırıncı mertebeden terimi yoktur.

*Madde 1.* $m = \max_{\bar U} w > 0$ olduğunu varsayın. $E = \{ x \in \bar U : w(x) = m \}$ kümesi kompakttır ve $\partial U$ üzerinde $w \le 0$ olduğundan $U$'nun içindedir. $E \subset V \Subset U$ olan açık bir $V$ kümesi seçin. $\partial V$ üzerinde $w < m$'dir. Ama @thm:emx-weak $\max_{\bar V} w = \max_{\partial V} w < m$ der. Bu bir çelişkidir.

*Madde 2.* Burada $w \le 0$'dır ve $E = \{ x \in U : w(x) = 0 \}$, $U$'da kapalıdır ve boş değildir. $x \in E$ olsun ve $V \Subset U$, merkezi $x$ olan bir yuvar olsun. @thm:emx-strong gereğince $V$'de $w = 0$'dır. Demek ki $E$ açıktır ve $E = U$'dur.
:::

@fig:eql-comparison iki maddeyi de gösteriyor. $L$ operatörü $u$'ya ve $v$'ye bağlıdır ve $\partial U$'nun yakınında katsayıları sınırsız olabilir. İspat, maksimum noktalarının çevresindeki $V$ kümesiyle bundan kaçınır.

::: figure fig:eql-comparison {fig=n11-eql-comparison width=0.95}
Dış halkaları aynı olan iki zar, profilden. (a) Sınırda sıralı olan iki çözüm sıralı kalır. (b) Olanaksız durum: $u$, bir iç noktada $v$'ye aşağıdan değer. Bu noktada $\nabla u = \nabla v$'dir ve $w = u - v$ doğrusal bir denklemi çözer ve orada bir maksimumu vardır.
:::

::: corollary cor:eql-unique (Teklik ve bir çözümün büyüklüğü)
Her $g \in C(\partial U)$ için $U$'da $Qu = 0$ ve $\partial U$ üzerinde $u = g$ olan en çok bir $u \in C^2(U) \cap C(\bar U)$ vardır. Bu $u$, $\min g \le u \le \max g$'yi sağlar. $u$ ve $v$, $Q u = Q v = 0$'ı çözüyor ve $\bar U$ üzerinde sürekliyse $\max_{\bar U} |u - v| = \max_{\partial U} |u - v|$'dir.
:::

::: proof
$m = \max_{\partial U} |u - v|$ olsun. $v + m$ fonksiyonu bir çözümdür ve $\partial U$ üzerinde $u \le v + m$'dir. @thm:eql-comparison gereğince $U$'da $u \le v + m$ ve aynı biçimde $v \le u + m$'dir. Eşit sınır değerleri için $m = 0$'dır. $u$ için sınırlar, $\min g$ ve $\max g$ sabitleriyle karşılaştırmadan gelir.
:::

Demek ki planın 1. adımı, $U$ üzerinde hiçbir koşul olmadan, tamamdır.

::: example ex:eql-two-films (Bir milimetre oynatılan bir tel)
Aynı $\partial U$ eğrisi üzerindeki iki telin yükseklikleri en çok $1$ mm farklıdır. O zaman iki zarın yükseklikleri de her noktada ve tellerin her biçimi için en çok $1$ mm farklıdır. Gradyanlar daha çok farklı olabilir. Bir sınır noktasının yakınında @cor:eql-unique içindeki hiçbir şey onları sınırlamaz.
:::

Denklemin biçimi ispat için önemlidir. Denklem $u$'nun kendisini yanlış işaretle içeriyorsa, $c < 0$ olan doğrusal denklemlerdeki gibi, sınır değerleri aynı olan iki çözüm olanaklıdır. @exr:eql-no-comparison, açıkça yazılabilen bir örnek verir.

::: check chk:eql-comparison
1. $u$, $U$'da minimal yüzey denklemini çözsün. Hangi $tu$ katları da onu çözer?
2. $Q = -\Delta$ ise @eq:eql-linearized içindeki $L$ nedir?
3. 1\. maddenin ispatında $V$'ye neden ihtiyacımız vardır? Katsayıların hangileri $U$'da sınırsız olabilir?
4. $u$ ve $v$, bağlantılı bir $U$'da $u \le v$ ve $u \ne v$ olan iki çözüm olsun. $U$'nun bir noktasında eşit olabilirler mi?
:::
