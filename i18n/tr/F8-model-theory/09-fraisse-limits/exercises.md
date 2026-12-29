---
title: "Alıştırmalar"
source: content/F8-model-theory/09-fraisse-limits/exercises.md
source_hash: "2a5d7059"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:frai-integers {level=1}
$(\mathbb{Z}, <)$'nin yaşını bulun. $(\mathbb{Z}, <)$ yaşının Fraïssé limiti midir?
:::

::: exercise exr:frai-neighbors {level=1}
@prop:frai-digits önermesindeki basamak çizgesinde $5$ köşesinin bütün komşularını listeleyin.
:::

::: exercise exr:frai-four-vertices {level=1}
$4$ köşeli ultrahomojen çizgelerin, izomorfizma farkıyla, ayrıtsız çizge, tam çizge, iki ayrık ayrıt ve $C_4$ döngüsü olduğunu ispatlayın. $4$ köşeli yolun ultrahomojen olmadığını gösterin.
:::

::: exercise exr:frai-sets {level=1}
$\mathcal{L}$ boş dil olsun. Sonlu $\mathcal{L}$-yapılarının bir Fraïssé sınıfı oluşturduğunu gösterin ve limitini bulun.
:::

::: exercise exr:frai-equivalence {level=2}
$\mathcal{K}$, üzerinde bir denklik bağıntısı olan sonlu kümelerin sınıfı olsun. $\mathcal{K}$'nin bir Fraïssé sınıfı olduğunu gösterin ve limitini betimleyin.
:::

::: exercise exr:frai-complement {level=1}
$\mathfrak{R}$'nin tümleyeninin, yani köşeleri aynı olan ve ayrıt olmayan çiftleri $\mathfrak{R}$'nin ayrıtları olan çizgenin, $\mathfrak{R}$'ye izomorf olduğunu ispatlayın.
:::

::: exercise exr:frai-change {level=2}
$\mathfrak{R}$'yi alın, sonlu sayıda köşeyi kaldırın, sonra sonlu sayıda çifti ayrıttan ayrıt olmayan çifte ya da tersine değiştirin. Sonucun $\mathfrak{R}$'ye izomorf olduğunu ispatlayın.
:::

::: exercise exr:frai-tournaments {level=2}
*Turnuva*, üzerinde, herhangi iki farklı $a, b$ elemanı için $a \to b$ ve $b \to a$'dan tam olarak biri geçerli ve $a \not\to a$ olacak biçimde ikili bir $\to$ bağıntısı olan bir kümedir. Sonlu turnuvaların bir Fraïssé sınıfı oluşturduğunu gösterin. Burada serbest amalgamlama neden mümkün değildir?
:::

::: exercise exr:frai-posets {level=2}
$\mathfrak{P}$, @ex:frai-partial-orders örneğindeki sonlu kısmi sıralamaların limiti olsun. Her sayılabilir kısmi sıralamanın $\mathfrak{P}$'nin bir alt yapısına izomorf olduğunu gösterin.
:::

::: exercise exr:frai-degree {level=2}
Her köşesinin en çok $2$ komşusu olan sonlu çizgelerin amalgamlama özelliği olmadığını gösterin. Bağlı iki komşusu olan ya da bağlı olmayan iki komşusu olan bir köşe kullanın.
:::

::: exercise exr:frai-not-pseudofinite {level=2}
$(\mathbb{Q}, <)$'nun ve sayılabilir atomsuz Boole cebirinin sözde sonlu olmadığını gösterin.
:::

::: exercise exr:frai-diameter {level=2}
$\{1, \dots, n\}$ üzerindeki çizgelerden, bağlantılı olup çapı en çok $2$ olanların oranının $1$'e yakınsadığını ispatlayın. Mantık kullanmadan @lem:frai-count ile bir ispat ve @thm:frai-zero-one ile ikinci bir ispat verin.
:::

::: exercise exr:frai-names {level=2}
Çizge diline $a$ ve $b$ sabitlerini ekleyin ve $\{1, \dots, n\}$ üzerindeki çizgeleri, $a$ ve $b$ sırasıyla $1$ ve $2$'nin adları olmak üzere, sayın. Bu yapılardan $E(a, b)$'nin geçerli olduklarının oranının $0$'a da $1$'e de yakınsamadığını gösterin. @thm:frai-zero-one ispatının hangi adımı başarısız olur?
:::

::: exercise exr:frai-aut-rationals {level=3}
$G = \operatorname{Aut}(\mathbb{Q}, <)$ olsun. $L$, $g$'ye bağlı uygun bir rasyonel sayının altındaki bütün $x$'ler için $g(x) = x$ olan $g \in G$'lerin kümesi, $R$, $g$'ye bağlı uygun bir rasyonel sayının üstündeki bütün $x$'ler için $g(x) = x$ olan $g \in G$'lerin kümesi ve $B = L \cap R$ olsun.

1. $B$, $L$ ve $R$'nin $G$'nin normal alt grupları olduğunu, birbirlerinden, $\{1\}$'den ve $G$'den farklı olduklarını gösterin.
2. Her $g \in G$'nin, $l \in L$ ve $r \in R$ olmak üzere bir $g = l r$ çarpımı olduğunu gösterin. @prop:frai-extend-automorphism önermesini kullanın.

:::

::: exercise exr:frai-metric {level=2}
$\mathcal{L}$'nin her rasyonel $q > 0$ için ikili bir $D_q$ bağıntı sembolü olsun. Uzaklıkları rasyonel olan sonlu bir metrik uzay, $D_q(x, y)$'nin $d(x, y) = q$ anlamına geldiği bir $\mathcal{L}$-yapısıdır. Bu yapıların bir Fraïssé sınıfı oluşturduğunu gösterin. $\mathfrak{B}_1$ ile $\mathfrak{B}_2$'nin $\mathfrak{A}$ üzerinde amalgamlanması için $d(b_1, b_2) = \min_{a \in A} \big( d(b_1, a) + d(a, b_2) \big)$'yi deneyin. $A$ boşsa bütün yeni çiftlere, $\mathfrak{B}_1$'in ve $\mathfrak{B}_2$'nin çaplarından küçük olmayan aynı pozitif uzaklığı verin. Dil sonsuzdur, dolayısıyla Kısım 9.5 bu sınıfa uygulanmaz.
:::

::: exercise exr:frai-hrushovski {level=4}
$G$ sonlu bir çizge olsun. Öyle bir sonlu $H$ çizgesi bulunduğunu ispatlayın ki $G$, $H$'nin üretilmiş bir alt çizgesi olsun ve $G$'nin üretilmiş alt çizgeleri arasındaki her izomorfizma $H$'nin bir otomorfizmasına genişlesin. Şu adımları izleyin.

1. $k$, bir köşenin en büyük komşu sayısından $1$ fazla olsun. $\Omega$, $G$'nin ayrıtlarından ve her $v$ köşesi için $k - \deg(v)$ yeni noktadan oluşan bir $F_v$ kümesinden oluşsun. $c(v)$, $v$'deki ayrıtların kümesiyle $F_v$'nin birleşimi olsun.
2. $H$, köşeleri $\Omega$'nın $k$ elemanlı alt kümeleri olan ve kesişen alt kümelerin bağlı olduğu çizge olsun. $c$'nin $G$'yi $H$ içine üretilmiş bir alt çizge olarak gömdüğünü gösterin.
3. $G$'nin üretilmiş alt çizgeleri arasındaki bir $p$ izomorfizmasını, $p$'nin tanım kümesindeki her $v$ için $\pi(c(v)) = c(p(v))$ olacak biçimde $\Omega$'nın bir $\pi$ permütasyonuna genişletin ve ispatı bitirin.

:::

::: exercise exr:frai-directed {level=3}
*Yönlendirilmiş çizge*de, $a \not\to a$ olan ve hiçbir zaman $a \to b$ ile $b \to a$'nın ikisi birden geçerli olmayan bir $\to$ bağıntısı vardır. $n \geq 8$ için $F_n$, $\{0, \dots, n - 1\}$ üzerinde şu turnuva olsun: $i < j$ için $i \to j$; istisna olarak her $i < n - 1$ için $i + 1 \to i$ ve $n - 1 \to 0$.

1. $F_n$'nin her köşesindeki döngüsel üçgenleri sayın ve $8 \leq n < m$ için $F_n$'nin $F_m$ içine gömülmediğini ispatlayın.
2. $S \subseteq \{8, 9, \dots\}$ için $\mathcal{K}_S$, içine $n \in S$ olan hiçbir $F_n$'nin gömülmediği sonlu yönlendirilmiş çizgelerin sınıfı olsun. $\mathcal{K}_S$'nin bir Fraïssé sınıfı olduğunu ispatlayın.
3. İzomorfizma farkıyla, $2^{\aleph_0}$ tane sayılabilir ultrahomojen yönlendirilmiş çizge olduğu sonucunu çıkarın.

:::

::: exercise exr:frai-paley-three {level=2 compute=true}
`randomgraph` paketini kullanın. $3$ için genişletme özelliğini taşıyan en küçük Paley çizgesini bulun ve bu özelliği taşıyan, $q < 50$ olan $P_q$ Paley çizgelerini listeleyin. En küçüğü için @lem:frai-count lemmasındaki sınırı kontrol edin: $f(q, 3) < 1$ midir?
:::

## Konuşalım

- Arkadaşınız şöyle diyor: “Rastgele çizge rastgeledir, bu yüzden onu kuran iki kişi farklı çizgeler elde eder.” Burada ne doğru, ne yanlıştır?
- *Öğretin.* Dört köşe çizin, onları $U$ ve $V$ olarak ikiye ayırın ve para atışlarıyla kurulan büyük bir çizgenin neden hemen hemen kesin olarak bir tanığı olduğunu bir arkadaşınıza açıklayın.
- Proje: Kısım 9.9'un programını, ayrıtları rastgele olan çizgeleri test edecek biçimde değiştirin. $3$ için genişletme özelliği uygulamada kaç köşe gerektirir?
