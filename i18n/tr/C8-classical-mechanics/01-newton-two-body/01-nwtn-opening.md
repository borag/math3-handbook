---
title: "Bir eğri olarak hareket"
source: content/C8-classical-mechanics/01-newton-two-body/01-nwtn-opening.md
source_hash: "91b5af6b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$N$ noktanın bir hareketi $(\mathbb{R}^3)^N$'de bir eğridir. Doğada hangi eğrilerin ortaya çıktığını söylemek için, bütün gözlemcilerin paylaştığı bir uzay ve zaman betimlemesi ve hareketleri seçen bir yasa gerekir. Bu kısım ikisini de verir [@arnold1989, §§1-2].

## Uzay, zaman ve Galilei grubu

Bir olay, $\mathbb{R} \times \mathbb{R}^3$'ün bir $(t, \mathbf{x})$ noktasıdır: bir zaman ve bir yer. Gözlemciler, iki olay arasındaki $t_2 - t_1$ zaman aralığında ve eşzamanlı iki olay arasındaki $\lvert \mathbf{x}_2 - \mathbf{x}_1 \rvert$ uzaklığında uyuşur. Farklı zamanlardaki olaylar arasındaki uzaklıkta uyuşmazlar: trendeki bir yolcu bir fincanı trene göre bir yere, ama zemine göre iki yere koyar.

::: definition def:nwtn-galilean-group (Galilei grubu)
Bir Galilei dönüşümü, $\mathbb{R} \times \mathbb{R}^3$'ün, herhangi iki olay arasındaki zaman aralığını ve eşzamanlı herhangi iki olay arasındaki uzaklığı koruyan bir afin birebir örten dönüşümüdür. Bu dönüşümler bileşke altında bir grup oluşturur; bu gruba **Galilei grubu** (Galilean group) denir.
:::

::: lean def:nwtn-galilean-group
:::

Üç tür kolayca görülür. $\mathbf{u}, \mathbf{b} \in \mathbb{R}^3$, $s \in \mathbb{R}$ ve $R \in O(3)$ olsun. Düzgün hareket $g_1(t, \mathbf{x}) = (t, \mathbf{x} + \mathbf{u} t)$, kaydırma $g_2(t, \mathbf{x}) = (t + s, \mathbf{x} + \mathbf{b})$ ve yansıma da içerebilen dönme $g_3(t, \mathbf{x}) = (t, R\mathbf{x})$'tir.

::: proposition prop:nwtn-galilean-structure (Bir Galilei dönüşümünün biçimi)
$\mathbb{R} \times \mathbb{R}^3$'ün bir $g$ dönüşümü, ancak ve ancak şu eşitliği sağlayan biricik $s \in \mathbb{R}$, $\mathbf{u}, \mathbf{b} \in \mathbb{R}^3$ ve $R \in O(3)$ varsa bir Galilei dönüşümüdür:
$$ g(t, \mathbf{x}) = (t + s, \ R\mathbf{x} + \mathbf{u} t + \mathbf{b}) . $$ {#eq:nwtn-galilean}
Demek ki her Galilei dönüşümü, tam olarak bir yolla, bir düzgün hareketin, bir kaydırmanın ve bir dönmenin $g_1 \circ g_2 \circ g_3$ çarpımıdır.
:::

::: proof
@eq:nwtn-galilean biçimindeki bir dönüşüm afindir ve zaman aralıklarını korur. $t$ anındaki iki olay için görüntülerin farkı $R(\mathbf{x}_2 - \mathbf{x}_1)$'dir ve bunun uzunluğu $\lvert \mathbf{x}_2 - \mathbf{x}_1 \rvert$'dir. Tersi $(t, \mathbf{x}) \mapsto (t - s, R^{\mathsf T}(\mathbf{x} - \mathbf{u}(t - s) - \mathbf{b}))$'dir.

Tersine, bir afin dönüşüm, bir $3 \times 3$ $B$ matrisiyle $g(t, \mathbf{x}) = (\alpha t + \mathbf{a} \cdot \mathbf{x} + s, \ B\mathbf{x} + \mathbf{u} t + \mathbf{b})$ biçimindedir. $g$ bir Galilei dönüşümüyse, bütün olaylar için $\alpha(t_2 - t_1) + \mathbf{a} \cdot (\mathbf{x}_2 - \mathbf{x}_1) = t_2 - t_1$'dir, dolayısıyla $\alpha = 1$ ve $\mathbf{a} = \mathbf{0}$'dır. Eşzamanlı olaylar için görüntüler eşzamanlıdır ve uzaklıkları $\lvert B(\mathbf{x}_2 - \mathbf{x}_1) \rvert$'dir. Demek ki her $\mathbf{w}$ için $\lvert B\mathbf{w} \rvert = \lvert \mathbf{w} \rvert$'dir ve $B$ ortogonaldir.

Parametreler biriciktir: $g(0, \mathbf{0}) = (s, \mathbf{b})$'dir, $g(t, \mathbf{0})$'ın yeri $\mathbf{u} t + \mathbf{b}$, $g(0, \mathbf{x})$'in yeri de $R\mathbf{x} + \mathbf{b}$'dir. Son olarak $g_1 \circ g_2 \circ g_3 (t, \mathbf{x}) = (t + s, R\mathbf{x} + \mathbf{b} + \mathbf{u}(t + s))$'dir. Bu, ancak ve ancak kaydırma $\mathbf{b}$ yerine $\mathbf{b} - \mathbf{u} s$ kullanırsa $g$'dir.
:::

::: lean prop:nwtn-galilean-structure
:::

Demek ki grubun $1 + 3 + 3 + 3 = 10$ parametresi vardır ve @exr:nwtn-galilean-dimension, grubun 10 boyutlu bir manifold olduğunu gösterir.

## Eylemsiz referans çerçeveleri

Bir çerçeve, $(t, \mathbf{x})$ koordinatlarının bir seçimidir. Galileo, durgun sudaki bir geminin kamarasını betimledi: içeride hiçbir deney geminin hareket edip etmediğini göstermez.

::: definition def:nwtn-inertial-frame (Eylemsiz referans çerçevesi) {lean="none: it is a principle about nature and not a definition inside mathematics"}
Galileo'nun görelilik ilkesi, **eylemsiz referans çerçeveleri** (inertial frames) denen öyle çerçeveler olduğunu söyler ki eylemsiz bir çerçevenin her Galilei dönüşümü de eylemsizdir. Kapalı bir sistemin hareket yasaları her eylemsiz çerçevede aynı biçimdedir. Kapalı bir sistem, dışındaki hiçbir şeyin etki etmediği bir noktalar sistemidir.
:::

İlke bir deneyim olgusudur, bir teorem değildir. Dönen bir atlıkarıncada bozulur; orada nesneler nedensiz yere yana doğru hareket ediyormuş gibi görünür. @fig:nwtn-galilean bir hareketi iki eylemsiz çerçevede gösteriyor. Yollar farklıdır, ama ivmeler aynıdır.

::: figure fig:nwtn-galilean {fig=c8-nwtn-galilean width=1.0}
$K$ çerçevesinde $(t, 2t - t^2/2)$ noktasında bulunan bir taş; zamanlar $0, 0.5, \dots, 4$. $(1.5, 0)$ hız vektörüyle hareket eden $K'$ çerçevesinde taş $(-0.5 t, 2t - t^2/2)$ noktasındadır. Yaylar farklıdır, ama $(0, -1)$ ivmesi (oklar) aynıdır.
:::

## Newton denklemleri

Newton'un belirlenimcilik ilkesi, bütün noktaların bir andaki konumlarının ve hız vektörlerinin bütün hareketi belirlediğini söyler. Demek ki bunlar ivmeleri de belirler. Kütleleri $m_i > 0$ olan $N$ nokta ve $\mathbf{x} = (\mathbf{x}_1, \dots, \mathbf{x}_N)$ için
$$ m_i \, \mathbf{x}_i'' = \mathbf{F}_i(\mathbf{x}, \mathbf{x}', t), \qquad i = 1, \dots, N , $$ {#eq:nwtn-newton}
denklemlerine **Newton denklemleri** (Newton's equations) denir ve $\mathbf{F}_i$, $i$ noktası üzerindeki kuvvettir. Fizik, kütle çekimi yasasında olduğu gibi, kuvvetleri deneyle bulur. Matematik onları verilmiş sayar.

$\mathbf{v} = \mathbf{x}'$ ile @eq:nwtn-newton, $\mathbb{R}^{6N}$'de birinci mertebeden $\mathbf{x}' = \mathbf{v}$, $\mathbf{v}_i' = \mathbf{F}_i/m_i$ sistemi olur. Bundan sonra kuvvetler $C^1$ sınıfındandır, dolayısıyla yerel Lipschitz'tir. O zaman Picard ve Lindelöf teoremi (@thm:exu-picard-lindelof) her başlangıç zamanı, konumu ve hız vektörü için tam olarak bir çözüm verir. Matematik, belirlenimcilik ilkesiyle uyuşur.

## Görelilik kuvvetler hakkında ne söyler

Kapalı bir sistemin kuvvetleri, her Galilei dönüşümünün kendisine götürdüğü bir $(\mathbf{x}, \mathbf{v}, t)$ kümesi üzerinde tanımlı olsun; burada $\mathbf{x}$ ve $\mathbf{v}$ bütün noktalar için birliktedir. Kütle çekimi, hiçbir iki noktanın buluşmadığı yerde tanımlıdır. Bir $g$ Galilei dönüşümü, bir hareketin her $(t, \mathbf{x}_i(t))$ olayını $g(t, \mathbf{x}_i(t))$'ye taşır. @def:nwtn-inertial-frame gereğince her hareketin görüntüsü yine bir harekettir.

::: proposition prop:nwtn-galilean-invariance (Kuvvetlerin Galilei değişmezliği)
Her Galilei dönüşümü @eq:nwtn-newton denklemlerinin çözümlerini çözümlere götürsün. O zaman:

1. kuvvetler $t$'ye bağlı değildir;
2. konumlara ve hız vektörlerine yalnızca $\mathbf{x}_i - \mathbf{x}_j$ ve $\mathbf{x}_i' - \mathbf{x}_j'$ farkları aracılığıyla bağlıdırlar;
3. her $R \in O(3)$ için $\mathbf{F}_i(R\mathbf{x}, R\mathbf{v}) = R \, \mathbf{F}_i(\mathbf{x}, \mathbf{v})$'dir; burada $R$ her nokta üzerinde etki eder.
:::

::: proof
$g$'nin parametreleri @eq:nwtn-galilean içindekiler olsun. Bir çözümün görüntüsü $\mathbf{y}_i(t + s) = R\mathbf{x}_i(t) + \mathbf{u} t + \mathbf{b}$'dir. O zaman $\mathbf{y}_i' = R\mathbf{x}_i' + \mathbf{u}$ ve $\mathbf{y}_i'' = R\mathbf{x}_i''$'dür. $\mathbf{y}$ bir çözüm olduğundan
$$ R \, \mathbf{F}_i(\mathbf{x}, \mathbf{x}', t) = \mathbf{F}_i(R\mathbf{x} + \mathbf{u} t + \mathbf{b}, \ R\mathbf{x}' + \mathbf{u}, \ t + s) . $$
@thm:exu-picard-lindelof gereğince her $(\mathbf{x}, \mathbf{v})$'den her $t$ anında bir çözüm geçer, dolayısıyla bu, kümenin tamamında geçerlidir. $R = I$ ve $\mathbf{u} = \mathbf{b} = \mathbf{0}$ ile 1. maddeyi elde ederiz. $R = I$, $s = 0$, $\mathbf{u} = \mathbf{0}$ ve $\mathbf{b} = -\mathbf{x}_1$ ile kuvvetler, $\mathbf{x}_j - \mathbf{x}_1$ noktalarındaki değerlerine eşittir. $t = 0$, $\mathbf{b} = \mathbf{0}$ ve $\mathbf{u} = -\mathbf{v}_1$ ile aynısı hız vektörleri için geçerlidir. Bu, 2. maddedir. Madde 3, $s = 0$, $\mathbf{u} = \mathbf{b} = \mathbf{0}$ durumudur.
:::

::: lean prop:nwtn-galilean-invariance
:::

::: example ex:nwtn-inertia (Boş uzayda bir nokta)
Bir nokta için fark yoktur, dolayısıyla $\mathbf{F}$ kuvveti sabit bir vektördür. $R = -I$ ile 3. madde gereğince $-\mathbf{F} = \mathbf{F}$'dir, dolayısıyla $\mathbf{F} = \mathbf{0}$'dır. Nokta bir doğru üzerinde sabit hızla hareket eder. Bu, Galileo'nun eylemsizlik yasası, yani Newton'un birinci yasasıdır.
:::

::: pitfall pit:nwtn-frame-earth (Dünya tam olarak eylemsiz bir çerçeve değildir)
Zemin günde bir kez döner, dolayısıyla ona bağlı bir çerçeve eylemsiz değildir. Kısa ve yavaş hareketler için hata küçüktür. Bu bölüm yalnızca eylemsiz çerçeveler kullanır.
:::

::: check chk:nwtn-opening
1. $(t, \mathbf{x}) \mapsto (2t, \mathbf{x})$ bir Galilei dönüşümü müdür? $(t, \mathbf{x}) \mapsto (t, \mathbf{x} + (t^2, 0, 0))$ bir Galilei dönüşümü müdür?
2. $(t, \mathbf{x}) \mapsto (t + 1, \mathbf{x})$ ve $(t, \mathbf{x}) \mapsto (t, \mathbf{x} + \mathbf{u} t)$ dönüşümleri değişmeli midir?
3. Tek bir nokta, her eylemsiz çerçevede $-\mathbf{x}$ kuvvetini hissedebilir mi?
:::
