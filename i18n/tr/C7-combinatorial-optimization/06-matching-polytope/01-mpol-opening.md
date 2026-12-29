---
title: "İki üçgende yarımlar"
source: content/C7-combinatorial-optimization/06-matching-polytope/01-mpol-opening.md
source_hash: "374354c0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Altı oyuncuyu bir kez daha alın. Çizgede $abc$ ve $def$ üçgenleri ile $ad$, $be$, $cf$ ayrıtları var. Okumayı sürdürmeden önce bütün mükemmel eşlemelerini yazın ve bir üçgendeki bir ayrıtın maliyeti 1, üçgenler arasındaki bir ayrıtınki 10 ise en ucuzunu bulun.

Bir mükemmel eşleme, üçgenler arasında en az bir ayrıt içerir. $ad$'yi içeriyorsa $b$, $c$ ile ya da $e$ ile birleşir. Birinci durumda $e$, $f$ ile, ikinci durumda $c$, $f$ ile eşleşir. Demek ki dört mükemmel eşleme vardır:
$$ \{ad, be, cf\}, \qquad \{ad, bc, ef\}, \qquad \{be, ac, df\}, \qquad \{cf, ab, de\} . $$
İlkinin maliyeti 30, öbür üçününki 12'dir.

## Denklemler yetmez

Şimdi bir doğrusal program seçsin. Dokuz ayrıtın her biri için bir $x_e \ge 0$ bilinmeyeni ve her $v$ köşesi için $x(\delta(v)) = 1$ denklemi vardır. Üçgenlerin altı ayrıtında $h_e = \frac12$, öbür üç ayrıtta $h_e = 0$ olan $h$ noktası bunların hepsini sağlar. Maliyeti 3'tür.

Denklemler neye izin verir? Dokuz bilinmeyen için altı denklem vardır. $p = x_{ad}$, $q = x_{be}$ ve $r = x_{cf}$'yi serbestçe seçin. $a$, $b$, $c$'deki denklemler şunu söyler:
$$ x_{ab} + x_{ac} = 1 - p, \qquad x_{ab} + x_{bc} = 1 - q, \qquad x_{ac} + x_{bc} = 1 - r . $$
İlk ikisini toplayın ve üçüncüyü çıkarın. Bu $x_{ab} = \frac12 (1 - p - q + r)$ verir; $x_{ac}$ ve $x_{bc}$'yi de aynı yoldan elde ederiz. $def$ üçgeninin üç denklemi aynıdır, bu yüzden $x_{de} = x_{ab}$, $x_{df} = x_{ac}$ ve $x_{ef} = x_{bc}$ olur. Dokuz $x_e \ge 0$ koşulu, üç sayı için altı koşula dönüşür:
$$ p, q, r \ge 0, \qquad p + q \le 1 + r, \qquad p + r \le 1 + q, \qquad q + r \le 1 + p . $$ {#eq:mpol-double-pyramid}

Bu altı düzlem bir çift piramidi sınırlar. $(p, q, r)$ köşeleri şunlardır:
$$ (1, 1, 1), \qquad (1, 0, 0), \qquad (0, 1, 0), \qquad (0, 0, 1), \qquad (0, 0, 0) . $$
Bunların dördü, yukarıdaki listenin sırasıyla dört mükemmel eşlemedir. Beşinci köşe $h$'dir. Bu, öbürlerinin bir karışımı değildir, çünkü bir politopun köşesi hiçbir zaman başka noktaların bir karışımı olmaz.

## Bir kesim köşeyi atar

$h$'yi eşlemelerden tek bir eşitsizlik ayırır. $U = \{a, b, c\}$ olsun. $\delta(U)$ kesimi $ad$, $be$ ve $cf$'den oluşur. Her mükemmel eşlemenin onda bir ayrıtı vardır, çünkü $U$'nun köşe sayısı tektir. Demek ki her mükemmel eşleme $x(\delta(U)) = p + q + r \ge 1$ koşulunu sağlar. Ama $h(\delta(U)) = 0$'dır. $p + q + r = 1$ düzlemi $(1, 0, 0)$, $(0, 1, 0)$ ve $(0, 0, 1)$ köşelerinden geçer. Çift piramidi iki piramide böler ve köşesi $h$ olanı atar. Geriye kalan, köşeleri dört eşleme olan piramittir. Demek ki bu çizge için başka hiçbir şey eksik değildir.

Yeni eşitsizlikle en iyi maliyet 12'dir. Gerçekten, $x$'in maliyeti $10(p + q + r)$ artı öbür altı ayrıttaki değerlerdir. Bunların toplamı $3 - (p + q + r)$'dir, çünkü dokuz değerin hepsinin toplamı, altı denklemin toplamının yarısıdır. Demek ki maliyet $3 + 9(p + q + r) \ge 12$'dir.

## Politop ve sistem

::: definition def:mpol-perfect (Mükemmel eşleme politopu) {lean="none: Mathlib has perfect matchings of simple graphs, but not the hull of their incidence vectors"}
$G = (V, E)$ bir çizge olsun. $G$'nin mükemmel eşlemelerinin geliş vektörlerinin $\mathbb{R}^E$'deki dışbükey örtüsüne $G$'nin **mükemmel eşleme politopu** (perfect matching polytope) denir. Onu $\operatorname{PM}(G)$ ile gösteririz.
:::

Bu, @def:pldy-polytope-of-problem anlamında bir problemin politopudur. Demek ki bir en ucuz mükemmel eşlemenin maliyeti $\min \{cx : x \in \operatorname{PM}(G)\}$'dir ve politopun köşeleri, $M$ mükemmel eşlemelerinin $\chi^M$ vektörleridir (@prop:pldy-linear-over-hull). $G$'nin mükemmel eşlemesi yoksa politop boştur. Bu bölümde bir çizgenin paralel ayrıtları olabilir, ama ilmekleri olamaz: bir ilmek hiçbir eşlemede değildir.

Tek sayıda köşesi olan bir $U \subseteq V$ kümesine kısaca *köşe sayısı tek olan küme* deriz. Her mükemmel eşleme şu sistemin bir çözümünü verir:
$$ x_e \ge 0 \ (e \in E), \qquad x(\delta(v)) = 1 \ (v \in V), \qquad x(\delta(U)) \ge 1 \ (U \subseteq V \text{, köşe sayısı tek}) . $$ {#eq:mpol-system}
Sistemin üçüncü parçasında her $\delta(U)$ [[odd-cut|tek pariteli kesimi]] için bir eşitsizlik vardır. Ona $U$'nun *tek pariteli kesim eşitsizliği* deriz.

Eşitsizliklerin bazıları yeni bir şey söylemez:

- $U = \{v\}$ ise eşitsizlik $v$'nin denkleminden çıkar.
- $n$ çift sayıysa $U$ ile $V \setminus U$'nun ikisinin de köşe sayısı tektir ve kesimleri aynıdır. Bu yüzden $n = 4$ için her tek pariteli kesim bir köşenin yıldızıdır ve yeni bir şey yoktur.
- $n$ tek sayıysa $U = V$'nin köşe sayısı tektir ve kesimi boştur. Eşitsizlik $0 \ge 1$ der. Demek ki sistemin çözümü yoktur ve bu doğrudur: çizgenin mükemmel eşlemesi yoktur.

::: example ex:mpol-k4 (Dört köşe)
1, 2, 3, 4 üzerindeki $K_4$ tam çizgesinin üç mükemmel eşlemesi vardır: $\{12, 34\}$, $\{13, 24\}$ ve $\{14, 23\}$. Üç $\chi^M$ noktası bir doğru üzerinde değildir. Demek ki $\operatorname{PM}(K_4)$, $\mathbb{R}^6$ uzayında bir üçgendir; bunu @ex:pldy-k4 de bulmuştu. 1 ve 2'deki denklemlerden 3 ve 4'tekileri çıkarın. Bu $2 x_{12} = 2 x_{34}$ verir. Aynı yoldan $x_{13} = x_{24}$ ve $x_{14} = x_{23}$ olur. $x \ge 0$ ve $x_{12} + x_{13} + x_{14} = 1$ denklemiyle bu, bir tek pariteli kesimin hiçbir yardımı olmadan, o üçgendir.
:::

::: pitfall pit:mpol-convex (Bir karışım bir seçim değildir)
$h$ noktası her oyuncuya “ortalama olarak” bir eş verir. Yine de hiçbir çekiliş onu kullanamaz. Bir mükemmel eşleme çeken bir çekilişin her $e$ ayrıtı için bir $x_e$ olasılığı vardır ve bu $x$, $\operatorname{PM}(G)$'dedir. Her akşam bir çift kasabalar arasında karşıya geçer, bu yüzden karşıya geçen üç çiftin olasılıklarının toplamı en az 1'dir.
:::

::: check chk:mpol-opening
1. Çift piramidin $p = q = r = \frac13$ olan noktasını bulun. Öbür altı değer nedir? Bu nokta dört eşlemenin bir karışımı mıdır?
2. Üçgenlerdeki ayrıtların maliyeti 1, aralarındaki ayrıtların maliyeti 0. $x \ge 0$ ile denklemlerin en küçük maliyeti ve mükemmel eşlemelerin en küçük maliyeti nedir?
3. İki üçgeni yalnızca bir ayrıtla birleştirin. Tek pariteli kesim eşitsizliği bu ayrıt hakkında ne söyler?
4. Bir çizgenin köşeleri $a, b, c, d, e, f, g$ ve bazı ayrıtları var. @eq:mpol-system sisteminin neden çözümü yoktur?
:::
