---
title: Alıştırmalar
source: content/G17-geometric-group-theory/02-quasi-isometries/exercises.md
source_hash: "1eec2af1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:qiso-sine {level=1}
$f(x) = 2x + \sin x$ fonksiyonunun $\mathbb{R}$'nin bir kuazi izometrisi olduğunu gösterin. $C = 0$ olan sabitler ve $L = 2$ olan sabitler verin.
:::

::: exercise exr:qiso-square {level=1}
$f(x) = x^2$ fonksiyonunun $\mathbb{R}$'den $\mathbb{R}$'ye bir kuazi izometrik gömme olmadığını gösterin.
:::

::: exercise exr:qiso-bounded {level=1}
Bir metrik uzayın bir noktaya ancak ve ancak sınırlı ise kuazi izometrik olduğunu gösterin.
:::

::: exercise exr:qiso-translations {level=1}
Hangi $v \in \mathbb{R}^2$ için $n \cdot x = x + nv$ ile verilen, $\mathbb{Z}$'nin düzlem üzerindeki etkisi geometriktir?
:::

::: exercise exr:qiso-composite {level=2}
$f_1 \colon X \to Y$ ve $f_2 \colon Y \to Z$, sabitleri $(L_1, C_1)$ ve $(L_2, C_2)$ olan kuazi izometrik gömmeler olsun. $f_2 \circ f_1$ bileşkesinin, @eq:qiso-composite ile verilen sabitlerle bir kuazi izometrik gömme olduğunu gösterin. $f_1$ ve $f_2$ kuazi izometri ise bileşkenin $(L_1L_2, L_2C_1 + 2C_2)$ sabitleriyle bir kuazi izometri olduğunu gösterin.
:::

::: exercise exr:qiso-half-line {level=2}
$\mathbb{R}$'den $[0, \infty)$ aralığına hiçbir kuazi izometrik gömme olmadığını gösterin. Dönüşümün sürekli olduğunu varsaymayın.
:::

::: exercise exr:qiso-dihedral {level=2}
$D_\infty$, $\mathbb{R}$'nin $x \mapsto -x$ ve $x \mapsto 1 - x$ dönüşümlerinin ürettiği izometri grubu olsun. Bu grubun $\mathbb{Z}$'ye kuazi izometrik olduğunu iki yolla ispatlayın.
:::

::: exercise exr:qiso-polygon {level=2}
$n \geq 5$ için $\mathbb{H}^2$ içinde, açılarının toplamı $2\pi$ olan bir düzgün $n$-gen kurun. Kenarı $s$ ile çevrel yarıçapı $R$'nin $\cosh \frac{s}{2} = \cot \frac{\pi}{n}$ ve $\cosh R = \cot^2 \frac{\pi}{n}$ eşitliklerini sağladığını gösterin. Her ikisini cinsi $3$ olan yüzey için hesaplayın. Büyük $n$ için $s$'ye ne olur?
:::

::: exercise exr:qiso-heisenberg {level=3}
$H(\mathbb{Z})$ Heisenberg grubundan $\mathbb{Z}^3$'e hiçbir kuazi izometrik gömme olmadığını gösterin. Yuvarlardaki nokta sayılarını karşılaştırın.
:::

::: exercise exr:qiso-tree-plane {level=3}
$\mathbb{H}^2$'den $T_3$ ağacına hiçbir kuazi izometrik gömme olmadığını gösterin. Büyük bir çemberin karşılıklı iki noktası arasındaki iki yayının görüntülerine bakın.
:::

::: exercise exr:qiso-tree-cone {level=3}
$k \geq 3$ olsun. Birebir bir yolun görüntüsüne yay denir. $\operatorname{Cone}_\omega(T_k)$ uzayının herhangi iki noktasının tek bir yayın uçları olduğunu gösterin. Her nokta için, $\operatorname{Cone}_\omega(T_k)$ uzayından o nokta çıkarıldığında en az üç yol bileşeni kaldığını gösterin.
:::

::: exercise exr:qiso-volume {level=4 source=milnor1968}
$M$ kompakt ve bağlantılı bir Riemann manifoldu olsun. Evrensel örtüsü $X$'in Riemann metriği $M$'den yükseltilmiş metrik olsun ve $V(s)$, $x_0 \in X$ çevresindeki $s$ yarıçaplı yuvarın hacmi olsun. $b(s)$, $\pi_1(M)$'nin kelime uzunluğu en çok $s$ olan elemanlarının sayısı olsun. Öyle bir $A$ sabiti olduğunu gösterin ki şunlar sağlansın:
$$ b(s) \leq A \, V(As + A) \quad \text{ve} \quad V(s) \leq A \, b(As + A) \qquad \text{şu değerlerin hepsi için: } s \geq 0 . $$
$X$ içindeki her yuvarın hacminin sonlu olduğunu kullanabilirsiniz.
:::

::: exercise exr:qiso-orbit-constants {level=2 compute=true}
$g = 2$ olsun. $n = 5$ için @alg:qiso-octagon ile verilen listeyi oluşturun ve ilk $5000$ elemanı tutun. $(|\gamma|, d(0, \gamma 0))$ ikilileri ve $C = 0, 1, 2, 3$ için @alg:qiso-constants ile verilen en iyi $L$'yi hesaplayın. @eq:qiso-embedding içindeki iki taraftan hangisi belirleyicidir? Bütün grup için hangi $L$ mümkündür?
:::

::: exercise exr:qiso-lean-composite {level=2 lean=true}
@exr:qiso-composite alıştırmasındaki üst kestirimi Lean'de ispatlayın: bütün $x, x'$ için $d(f_1(x), f_1(x')) \leq L_1 d(x, x') + C_1$ ise ve aynısı $f_2$ için de geçerliyse, bileşke bu kestirimi $L_1L_2$ ve $L_2C_1 + C_2$ ile sağlar.
:::

## Konuşalım

1. Yalnızca Öklid düzlemini bilen bir arkadaşınıza $\mathbb{Z}^2$ ile $\mathbb{R}^2$'nin neden aynı şekle sahip olduğunu ve her köşesinde üç ayrıt bulunan bir ağacın şeklinin neden farklı olduğunu açıklayın. Hiç formül kullanmayın.
2. Küçük bir proje: $\mathbb{Z}^2$'nin, $5$ kareli bir şeklin kopyalarıyla döşemesini çizin; indeksi $5$ olan bir alt grubun her elemanı için bir kopya olsun. $\mathbb{Z}^2$'den alt gruba giden hangi dönüşüm her kareyi kendi kopyasına gönderir? Bu dönüşümün sabitlerini bulun ve farklı şekilleri karşılaştırın.
