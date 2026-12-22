---
title: Vitali kümesi
source: content/N6-measure/01-riemann-not-enough/05-riem-vitali.md
source_hash: "968c5853"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:riem-length içindeki üç kural birlikte geçerli olamaz. Vitali, bu kuralları bozan kümeyi 1905'te buldu [@vitali1905]. Bu kısım kümeyi, fikrin çizilebildiği bir çember üzerinde kurar ve sonra kümenin bir uzunluğu olmadığını gösterir.

## Çember üzerinde sınıflar

$[0, 1)$ aralığının uçlarını yapıştırarak bir çember yapın. $[0, 1)$ içindeki $x$ ve $y$ noktalarına, $x - y$ rasyonel olduğunda ilişkili deyin ve $x \sim y$ yazın. Bu bir [[equivalence-relation|denklik bağıntısı]]dır, çünkü $x - x = 0$'dır ve rasyonel sayıların toplamları ile negatifleri rasyoneldir. $x$'in [[equivalence-class|sınıfı]], $r$ rasyonel olmak üzere $x + r$ noktalarının mod $1$ alınmasıyla elde edilen kümedir. @fig:riem-vitali-circle, $0$, $\sqrt 2 - 1$ ve $\pi - 3$ sınıflarının her birinden sekiz nokta gösteriyor.

::: figure fig:riem-vitali-circle {fig=n6-riem-vitali-circle width=0.5}
Uçları yapıştırılmış $[0, 1)$ çemberi ve $x_0 = 0$, $\sqrt 2 - 1$, $\pi - 3$ için $x_0 + k/8$ mod $1$, $k = 0, \dots, 7$ noktaları. Her renk, $x - y \in \mathbb{Q}$ bağıntısının bir sınıfının parçasıdır. Ok, her sınıfı kendi üzerine taşıyan $\frac14$ kadarlık dönmeyi gösterir. Halkalar her sınıftan bir noktayı işaretler, yani bir Vitali kümesinin yaptığı seçimi.
:::

Resim dört olguyu gösterir.

1. Farklı iki sınıf kesişmez. $0$ ve $\sqrt 2 - 1$ sınıfları farklıdır, çünkü $\sqrt 2 - 1$ irrasyoneldir.
2. Her sınıf sayılabilirdir ve yoğundur: çemberin her yayıyla kesişir.
3. Sayılamaz çoklukta sınıf vardır, çünkü sınıflar [[uncountable-set|sayılamaz küme]] olan $[0, 1)$'i örter (@ex:card-reals-uncountable).
4. Çemberi rasyonel bir miktar döndürmek her sınıfı kendi üzerine taşır.

## Her sınıftan bir nokta seçmek

Her sınıftan bir nokta seçin. Sayılamaz çoklukta sınıfın her birinden hangi noktanın alınacağını söyleyen bir kural yoktur, ama [[axiom-of-choice|seçim aksiyomu]] (@def:zfc-choice) bir seçimin yapılabileceğini söyler.

::: definition def:riem-vitali-set (Vitali kümesi)
$x \sim y \iff x - y \in \mathbb{Q}$ bağıntısının her sınıfından tek bir nokta içeren bir $V \subseteq [0, 1)$ kümesine **Vitali kümesi** (Vitali set) denir.
:::

@fig:riem-vitali-circle içindeki halkalar seçimlerden üçünü gösterir. $V$'nin hiçbir iki noktasının farkı rasyonel değildir, bu yüzden $V$ hiçbir aralık içermez.

## Çelişki

Doğru üzerinde, yapıştırma olmadan, $V$'nin rasyonel ötelemeleri $[0, 1)$'i üst üste binmeden doldurur. @fig:riem-vitali-tiles bunlardan altısını gösteriyor. $V$'nin yerine bir nokta tozu konmuştur.

::: figure fig:riem-vitali-tiles {fig=n6-riem-vitali-tiles width=0.85}
$q = -1$, $-\frac12$, $0$, $\frac13$, $\frac12$ ve $1$ için $V + q$ ötelemeleri; bunlar sayılabilir çoklukta rasyonel $q \in [-1, 1]$ sayısından altısıdır. $V$'nin yerine $40$ noktalık bir toz konmuştur. Satırlar ayrıktır, birlikte boyalı $[0, 1)$ bandını örter ve hepsi $[-1, 2)$ içinde kalır. $V$'nin bir uzunluğu olsaydı, satırların toplam uzunluğu $0$ ya da sonsuz olurdu ve aynı zamanda $1$ ile $3$ arasında olurdu.
:::

::: theorem thm:riem-vitali (Vitali)
$\mathbb{R}$'nin bütün alt kümeleri üzerinde tanımlı, değerleri $[0, \infty]$ içinde olan, uzunluğu genişleten (L1), öteleme altında değişmeyen (L2) ve sayılabilir toplamsal (L3) olan bir $m$ fonksiyonu yoktur.
:::

::: proof
$m$'nin üç kuralı sağladığını varsayalım ve $V$ bir Vitali kümesi olsun. $[-1, 1]$ içindeki rasyonel sayıları $q_1, q_2, q_3, \dots$ diye sıralayalım (@thm:rationals-countable) ve $V_n = V + q_n$ diyelim.

$V_n$ kümeleri ayrıktır. $v, w \in V$ için $v + q_n = w + q_k$ ise $v - w = q_k - q_n$ rasyoneldir, yani $v$ ve $w$ aynı sınıftadır. $V$ her sınıftan tek bir nokta içerdiği için $v = w$ olur, dolayısıyla $q_n = q_k$ olur.

Birleşimleri $[0, 1)$'i içerir. $x \in [0, 1)$ olsun ve $v$, $x$'in sınıfındaki $V$ noktası olsun. O zaman $x - v$ rasyoneldir ve $(-1, 1)$ içindedir, yani bir $n$ için $x - v = q_n$ olur ve $x = v + q_n \in V_n$ bulunur.

Birleşimleri $[-1, 2)$ içinde kalır, çünkü $V \subseteq [0, 1)$ ve $q_n \in [-1, 1]$'dir.

L2'ye göre her $V_n$ için $m(V_n) = m(V)$'dir. L3 ve monotonluk (@prop:riem-wish-consequences) ile L1'e göre şunu buluruz:
$$ 1 = m([0, 1)) \le m\left(\bigcup_n V_n\right) = \sum_{n=1}^\infty m(V) \le m([-1, 2)) = 3 . $$
$m(V) = 0$ ise toplam $0$'dır, $m(V) > 0$ ise toplam sonsuzdur. İkisi de $[1, 3]$ içinde değildir.
:::

## Hangi kuraldan vazgeçmeli

Bir şeyden vazgeçmek gerekir. L1 ve L2 uzunluk derken kastettiğimiz şeydir, bu yüzden adaylar şunlardır.

1. Sayılabilir toplamsallıktan vazgeçmek. Banach, uzunluğun doğrunun bütün alt kümelerine sonlu toplamsal ve öteleme altında değişmeyen bir genişlemesini buldu [@banach1923]. Ama bu genişleme tek değildir ve @prop:riem-wish-consequences önermesinin 3. maddesini sağlamaz.
2. Seçim aksiyomundan vazgeçmek. Küme teorisinin, seçim aksiyomunun geçerli olmadığı ve doğrunun her alt kümesinin bir uzunluğunun bulunduğu modelleri vardır [@tomkowiczwagon2016], ama analiz seçimi birçok yerde kullanır.
3. Yalnızca bazı kümeleri ölçmek: limitlerin kullandığı sayılabilir işlemler altında kapalı olan ölçülebilir kümeleri. Bu, Lebesgue'in yoludur [@lebesgue1902] ve bu kitabın yoludur.

Bölüm 2 ve 3 böyle bir topluluğu kurar. $V$ bu topluluğun içinde değildir.

::: check chk:riem-vitali
1. $\frac12$, $\frac13$ ile ilişkili mi? $\frac12$, $\frac{\sqrt 2}{2}$ ile ilişkili mi?
2. @thm:riem-vitali ispatındaki $V + q_n$ kümelerinin bazıları neden $[0, 1)$ dışına taşar ve ispat neden onları mod $1$ almaz?
3. İspatı $[-1, 1]$ içindeki rasyonel sayılar yerine $[-\frac12, \frac12]$ içindekilerle yürütün. Hangi adım bozulur?
:::
