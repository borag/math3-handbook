---
title: Paradoksal ayrışımlar
source: content/N6-measure/01-riemann-not-enough/06-riem-paradoxes.md
source_hash: "c4d3ba09"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Vitali kümesi sayılabilir toplamsallığı bozar. Üç boyutta sonlu toplamsallık da bozulur: bir yuvar, sonlu sayıda parçaya kesilebilir ve bu parçalar katı hareketlerle taşınarak aynı büyüklükte iki yuvar oluşturabilir. Önce bu düzeneği, çizilebildiği bir kelime ağacı üzerinde görürüz.

## İki harfli kelimeler

$a$, $b$, $a^{-1}$, $b^{-1}$ harfleriyle yazılan indirgenmiş kelime, hiçbir harfin yanında kendi tersinin durmadığı sonlu bir dizgidir. $a b^{-1} a a$ buna bir örnektir. Boş kelime $e$ ile gösterilir. Kelimeler art arda yazılıp sadeleştirilerek çarpılır: $(a b) \cdot (b^{-1} a) = a a$. Bu, $a$ ve $b$ üzerindeki serbest grup $F$'yi verir. @fig:riem-free-group kelimeleri bir ağaç olarak çizer. Her kelime, kendisinden bir harf uzun kelimelere bağlanır.

::: figure fig:riem-free-group {fig=n6-riem-free-group width=0.95}
Uzunluğu en çok $4$ olan indirgenmiş kelimeler bir ağaç olarak: $w$ kelimesinden $wa$ kelimesine giden ayrıt sağa, $w a^{-1}$ kelimesine giden sola, $wb$ kelimesine giden yukarı, $w b^{-1}$ kelimesine giden aşağı gider. Solda: $a$, $a^{-1}$, $b$ ve $b^{-1}$ ile başlayan kelimeler, boş kelime $e$ çevresinde $W(a)$, $W(a^{-1})$, $W(b)$, $W(b^{-1})$ dört parçasını oluşturur. Sağda: $W(a^{-1})$ kümesini soldan $a$ ile çarpmak $a W(a^{-1})$ kümesini verir. Bu küme, $a$ ile başlamayan bütün kelimelerden oluşur. $W(a)$ ile birlikte bütün ağaç olur.
:::

$W(x)$, $x$ harfiyle başlayan indirgenmiş kelimelerin kümesi olsun. O zaman $F$ şu ayrık birleşimdir:
$$ F = \{e\} \cup W(a) \cup W(a^{-1}) \cup W(b) \cup W(b^{-1}) . $$
Şimdi $W(a^{-1})$ parçasını soldan $a$ ile çarpın. $a^{-1} w$ kelimesi $w$ olur ve $w$, $a$ ile başlamayan herhangi bir indirgenmiş kelimedir, $e$ de dahil. Yani $a W(a^{-1})$, $a$ ile başlamayan bütün kelimelerin kümesidir ve
$$ F = W(a) \cup a W(a^{-1}) = W(b) \cup b W(b^{-1}) , $$ {#eq:riem-free-halves}
ikincisi de aynı biçimde elde edilir. Grup dört parçaya kesilip iki parçası taşınarak ikiye katlanmıştır.

## Paradoksal kümeler

Aynı örüntü, bir grubun etki ettiği her kümede görülebilir. $X$ bir küme, $G$ de $X$ üzerinde bire bir örten fonksiyonlardan oluşan bir grup olsun. Yani $G$, her elemanının tersini ve herhangi ikisinin bileşkesini içeren bir bire bir örten fonksiyonlar kümesidir.

::: definition def:riem-paradoxical (Paradoksal ayrışım)
Aşağıdaki eşitliği sağlayan ayrık $A_1, \dots, A_n, B_1, \dots, B_k \subseteq E$ kümeleri ve $g_1, \dots, g_n, h_1, \dots, h_k \in G$ dönüşümleri varsa, $E \subseteq X$ kümesinin $G$ altında bir **paradoksal ayrışım**ı (paradoxical decomposition) vardır:
$$ E = g_1 A_1 \cup \dots \cup g_n A_n = h_1 B_1 \cup \dots \cup h_k B_k . $$
Bu durumda $E$ kümesine paradoksal denir.
:::

@eq:riem-free-halves eşitliğinden dolayı serbest grup $F$ kendi elemanlarıyla soldan çarpmalar altında paradoksaldır. Paradoksal bir kümenin makul bir büyüklüğü olamaz.

::: proposition prop:riem-paradox-no-measure (Paradoksal kümelerin büyüklüğü yoktur)
$m$, $X$'in bütün alt kümelerinde tanımlı, değerleri $[0, \infty]$ içinde olan, sonlu toplamsal ve $G$ altında değişmez olsun: her $g \in G$ ve $A \subseteq X$ için $m(gA) = m(A)$. $E$, $G$ altında paradoksal ise $m(E) = 0$ ya da $m(E) = \infty$ olur.
:::

::: proof
Sonlu toplamsallık, @prop:riem-wish-consequences içindeki gibi monotonluğu verir. Ayrıca her $C$ ve $D$ için $m(C \cup D) \le m(C) + m(D)$ olur, çünkü $C \cup D$, $C$ ile $D \setminus C$ kümelerinin ayrık birleşimidir. @def:riem-paradoxical içindeki kümelerle
$$ m(E) \ge \sum_{i=1}^{n} m(A_i) + \sum_{j=1}^{k} m(B_j) = \sum_{i=1}^{n} m(g_i A_i) + \sum_{j=1}^{k} m(h_j B_j) \ge m(E) + m(E) . $$
Yani $m(E) \ge 2 m(E)$ olur ve geriye yalnızca $0$ ile $\infty$ kalır.
:::

## Banach ve Tarski teoremi

Hausdorff, 1914'te uzayın, $a$ ve $b$ gibi davranan iki dönmesini buldu: bunlarla yazılan boş olmayan hiçbir indirgenmiş kelime özdeşlik dönmesi değildir [@hausdorff1914]. [[axiom-of-choice|Seçim aksiyomu]], küre üzerinde dönmelerin her yörüngesinden bir nokta seçer. Her yörünge, ağacın kesildiği gibi kesilir. Banach ve Tarski ise yuvara geçti [@banachtarski1924].

::: theorem thm:riem-banach-tarski (Banach-Tarski)
$\mathbb{R}^3$ içindeki kapalı birim yuvarın, katı hareketler grubu altında paradoksal bir ayrışımı vardır. Bu grup, $\mathbb{R}^3$'ün dönmelerinden, ötelemelerinden ve bunların bileşkelerinden oluşur. Beş parça yeter.
:::

[@tomkowiczwagon2016] tam bir ispat verir. Bu teorem @prop:riem-paradox-no-measure ile birlikte şunu verir:

::: corollary cor:riem-no-volume-on-all-sets (Uzayın bütün alt kümelerinde hacim yoktur)
$\mathbb{R}^3$'ün bütün alt kümelerinde tanımlı, katı hareketler altında değişmez, sonlu toplamsal hiçbir fonksiyon, birim yuvara $(0, \infty)$ içinde bir büyüklük vermez.
:::

Doğruda ve düzlemde böyle fonksiyonlar vardır [@banach1923]. Fark gruplardadır: doğrunun ötelemeleri değişmeli bir grup oluşturur, $F$'de ise $ab \ne ba$'dır. Bu yüzden ötelemeler $F$'nin hiçbir kopyasını içermez. Uzayın dönmeleri ise Hausdorff teoremine göre içerir.

Demek ki $\mathbb{R}^3$'te sonlu toplamsallık bile bütün alt kümelerde ayakta kalamaz. Bölüm 2'den itibaren yalnızca ölçülebilir kümelerle çalışırız.

::: check chk:riem-paradoxes
1. $(a b^{-1} a) \cdot (a^{-1} b a)$ çarpımını ve tersini hesaplayın.
2. $b W(b^{-1})$ kümesinin uzunluğu en çok $1$ olan kelimelerini sıralayın ve $b W(b^{-1})$ ile $W(b)$ kümelerinin neden ayrık olduğunu söyleyin.
3. @eq:riem-free-halves içinde $\{e\}$, $W(a)$, $W(a^{-1})$, $W(b)$, $W(b^{-1})$ beş kümesinden hangisi kullanılmıyor? Bunun @def:riem-paradoxical için önemi var mı?
:::
