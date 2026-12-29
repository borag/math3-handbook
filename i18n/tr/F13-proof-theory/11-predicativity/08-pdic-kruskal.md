---
title: "Sonlu ağaçlar üzerine bir teorem"
source: content/F13-proof-theory/11-predicativity/08-pdic-kruskal.md
source_hash: "12c803e0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tek kişilik bir oyun oynayın. Köklü sonlu bir ağaç, sonra bir başkasını yazın ve böyle sürdürün. Tek kural, önceki hiçbir ağacın yeni ağaca gömülebilir olmamasıdır. İstediğiniz kadar büyük ağaçlar alabilirsiniz. Sonsuza kadar sürdürebilir misiniz? Sürdüremezsiniz: Buna **Kruskal ağaç teoremi** (theorem of Kruskal) denir. Onu ispatlıyoruz, sonra her ağacı $\Gamma_0$'ın altında bir ordinal olarak okuyoruz. O zaman bu ordinallerden aşağı inen her yol, oyunu oynamanın bir yoludur.

## Sonsuz kötü dizisi olmayan sıralamalar

Bir $\le$ *ön sıralaması*, yansımalı ve geçişli bir bağıntıdır. Farklı iki şey birbirinin altında olabilir; mutlak değerleri karşılaştırırsak $-2$ ve $2$ böyledir.

::: definition def:pdic-well-quasi-order (İyi ön sıralamalar) {lean="none: planned as a tie to WellQuasiOrdered of Mathlib"}
$\le$, bir $Q$ kümesi üzerinde bir ön sıralama olsun. $Q$'daki sonlu ya da sonsuz bir $q_0, q_1, \dots$ dizisi için $q_i \le q_j$ olan hiçbir $i < j$ yoksa diziye *kötü* denir. Hiçbir sonsuz dizi kötü değilse $\le$ ile birlikte $Q$'ya bir **iyi ön sıralama** (well-quasi-order) denir.
:::

Bir iyi sıralama bir iyi ön sıralamadır, çünkü kötü bir dizide her eleman önceki bütün elemanlardan küçüktür. $=$ ile sonlu bir küme de öyledir, çünkü bir eleman iki kez gelir. Her yerdeki sıralamayla doğal sayı ikilileri de öyledir: Bu, Dickson lemmasıdır (@thm:noeth-dickson). “Böler” bağıntısıyla doğal sayılar öyle değildir, çünkü asal sayılar kötü bir dizidir.

Bu terim @sec:noeth-dickson kısmında da geçer. Orada, sonsuz azalan dizisi olmayan ve herhangi iki elemanı karşılaştırılamayan sonsuz bir eleman kümesi bulunmayan bir sıralama anlamına gelir. @exr:pdic-not-well iki tanımın aynı şeyi söylediğini gösterir.

Tanımda bir $i < j$ ikilisi elde ederiz. Her zaman çok daha fazlasını elde edebiliriz.

::: lemma lem:pdic-rising-part (Yükselen bir parça) {lean="none: planned as a tie to WellQuasiOrdered of Mathlib"}
Bir iyi ön sıralamada her sonsuz $(q_i)$ dizisinin, $i_0 < i_1 < i_2 < \dots$ olmak üzere $q_{i_0} \le q_{i_1} \le q_{i_2} \le \dots$ biçiminde sonsuz bir parçası vardır.
:::

::: proof
$q_i \le q_j$ olan hiçbir $j > i$ yoksa $i$'ye *uç* diyelim. Uçlardaki $q_i$'ler kötü bir dizi oluşturur, dolayısıyla yalnızca sonlu sayıda uç vardır. $i_0$ hepsinden büyük olsun. $i_0$ bir uç olmadığından $q_{i_0} \le q_{i_1}$ olan bir $i_1 > i_0$ vardır. Bu da bir uç değildir ve böyle sürer.
:::

## En küçük bir kötü dizi

Kötü bir ağaç dizisi olduğunu varsayalım. C. Nash-Williams'ın fikri, ağaçları birbiri ardına olabildiğince küçük olan bir tanesini almaktı [@nashwilliams1963]. O zaman bu ağaçların *parçaları* iyi davranır. Bunu, bir boyutu ve parçaları olan her türden şey için ifade ediyoruz.

::: lemma lem:pdic-minimal-bad-sequence (En küçük bir kötü dizi) {lean="none: planned as a tie to Set.PartiallyWellOrderedOn.exists_min_bad_of_exists_bad of Mathlib"}
$Q$'nun bir $\le$ ön sıralaması olsun ve her $q \in Q$'nun, doğal sayılarda bir $|q|$ boyutu ve $Q$'da bir *parçalar* kümesi olsun; $q$'nun her $p$ parçası için $p \le q$ ve $|p| < |q|$ olsun. $Q$ bir iyi ön sıralama değilse, bütün $q_i$'lerin bütün parçalarının $P$ kümesi bir iyi ön sıralama olacak biçimde sonsuz bir $q_0, q_1, \dots$ kötü dizisi vardır.
:::

::: proof
*Seçim.* $q_0$, sonsuz kötü dizilerin birinci elemanları arasında en küçük boyutlu olsun. $q_0, \dots, q_{i-1}$ seçilmişse onlarla başlayan bütün sonsuz kötü dizilere bakın ve $q_i$'nin boyutu, $i$ yerinde geçen en küçük boyut olsun. $q_0, q_1, \dots$ dizisi kötüdür, çünkü her $q_i, q_j$ ikilisi kötü bir dizinin başlangıcında birlikte bulunur.

*Parçalar.* $p_0, p_1, \dots$'nin $P$'de sonsuz bir kötü dizi olduğunu varsayalım. $p_j$, $q_{n(j)}$'nin bir parçası olsun. $n(j)$'si en küçük olan $j$'yi seçin ve $n = n(j)$ koyun. Şu dizinin kötü olduğunu iddia ediyoruz:
$$ q_0, \dots, q_{n - 1}, \; p_j, p_{j + 1}, p_{j + 2}, \dots $$ {#eq:pdic-smaller-sequence}
@fig:pdic-bad-sequence içinde bunu $n = 2$ için görürsünüz. $q$'lardan ikisi iyi bir ikili oluşturmaz, $p$'lerden ikisi de oluşturmaz. $i < n$ ve $l \ge j$ olmak üzere $q_i \le p_l$ ise, $q$'ların seçimine aykırı olarak, $q_i \le p_l \le q_{n(l)}$ ve $i < n \le n(l)$ olur. Demek ki dizi kötüdür. $q_0, \dots, q_{n-1}$ ile başlar ve $n$ yerinde $q_n$'den küçük olan $p_j$ vardır. Bu, $q_n$'nin seçimine aykırıdır.
:::

::: figure fig:pdic-bad-sequence {fig=f13-pdic-bad-sequence width=0.95}
İspatın, $n = 2$ için, adımı. Yukarıda en küçük kötü dizi, altında ise kötü olduğu varsayılan parçalar vardır. Kesikli bir çizgi bir parçayı ait olduğu elemanla birleştirir. $q_0$ ve $q_1$'i tutup sonra parçalara inen yol, 2 yerinde daha küçük bir elemanı olan kötü bir dizidir.
:::

$q_i$'nin seçimi bütün sonsuz kötü dizilere birden bakar ve sonsuz kez yapılır. Bu olağan matematiktir, ama güçlüdür. Bu kısmın sonunda, Bölüm 10'un $\mathsf{ATR}_0$ teorisinin Kruskal teoremini ispatlamadığını göreceğiz. Tanım yüklemsel de değildir: Dizi, kendisi de içlerinde olmak üzere, bütün diziler arasından seçilir.

İlk kullanım sözcükler üzerinedir. $u$ sözcüğünün harflerini, sıralarıyla, her birini kendisi ya da daha büyük bir harf olarak $v$ sözcüğünde bulabilirsek $u$, $v$'ye *gömülür* deriz: $u = a_1 \dots a_m$, $v = b_1 \dots b_n$'dir ve $j_1 < \dots < j_m$ yerleri için $a_i \le b_{j_i}$ olur.

::: lemma lem:pdic-higman (Higman'ın lemması) {lean="none: Mathlib has it in another form, with sets of lists"}
Harfler bir $Q$ iyi ön sıralamasıysa, $Q$ üzerindeki sonlu sözcükler, sözcüklerin gömülmesiyle birlikte, bir iyi ön sıralamadır.
:::

::: proof
Bir sözcüğün boyutu uzunluğudur. Birinci harfi $a$ olan bir $a w$ sözcüğünün tek parçası $w$'dir, boş sözcüğün ise parçası yoktur. İddia yanlışsa @lem:pdic-minimal-bad-sequence, parçaları bir iyi ön sıralama olan bir $w_0, w_1, \dots$ kötü dizisi verir. Hiçbir $w_i$ boş değildir, çünkü boş sözcük her sözcüğe gömülür. Demek ki $w_i = a_i v_i$'dir. @lem:pdic-rising-part gereğince $a_{i_0} \le a_{i_1} \le \dots$ olan $i_0 < i_1 < \dots$ vardır. $v_{i_0}, v_{i_1}, \dots$ sözcükleri parçalardır. Demek ki $v_{i_k}$'nin $v_{i_l}$'ye gömüldüğü $k < l$ vardır. Bu, $a_{i_k} \le a_{i_l}$ ile birlikte, $w_{i_k}$'yi $w_{i_l}$'ye gömer ve dizi kötü değildir.
:::

Buna **Higman lemması** (lemma of Higman) denir. G. Higman onu 1952'de daha genel bir biçimde ispatladı [@higman1952]. Biz onu, harfler ağaçlar olmak üzere kullanacağız.

## Ağaçlar

Sıradaki tanım @sec:indp-outlook kısmında da vardır; burada onu eksiksiz veriyoruz. Köklü sonlu bir ağacın $x$ ve $y$ düğümleri için $x \wedge y$, kökten $x$'e ve $y$'ye giden yolların son ortak düğümü olsun. $S$'nin düğümlerinden $T$'nin düğümlerine, $f(x \wedge y) = f(x) \wedge f(y)$ olan birebir bir $f$ varsa $S$ ağacı $T$'ye gömülebilirdir. Bir düğümün çocuklarının bir sırası yoktur. Kökün bir çocuğundaki ağaca $T$'nin bir *çocuk alt ağacı* denir.

::: lemma lem:pdic-embedding-children (Çocuklarla gömmeler) {lean="none: Mathlib does not have the theorem of Kruskal"}
$S$, ancak ve ancak şunlardan biri geçerliyse $T$'ye gömülebilir:

1. $S$, $T$'nin bir çocuk alt ağacına gömülebilir;
2. $S$'nin çocuk alt ağaçları, her biri görüntüsüne gömülebilir olacak biçimde, $T$'nin *farklı* çocuk alt ağaçlarına gönderilebilir.
:::

::: proof
Durum 1'de çocuk alt ağacına bir gömme, $T$'ye bir gömmedir. Durum 2'de kökü köke gönderin ve çocuk alt ağaçlarında verilen gömmeleri kullanın. $x$ ve $y$, $S$'nin aynı çocuk alt ağacındaysa koşul orada geçerlidir. Değilse $x \wedge y$, $S$'nin köküdür. Görüntüleri $T$'nin aynı çocuk alt ağacında değildir, dolayısıyla $f(x) \wedge f(y)$, $T$'nin köküdür.

Şimdi $f$ bir gömme ve $r$, $S$'nin kökü olsun. Her $x$ düğümü için $f(r) = f(r \wedge x) = f(r) \wedge f(x)$'tir. Demek ki bütün görüntüler $f(r)$'deki alt ağaçtadır. $f(r)$, $T$'nin kökü değilse durum 1 elimizdedir.

$f(r)$ kök olsun. $c$, $r$'nin bir çocuğuysa, aynı argümanla $f$, $c$'deki çocuk alt ağacını $f(c)$'deki alt ağacın içine gönderir. Bu, $T$'nin bir $T_c$ çocuk alt ağacındadır, çünkü $f(c)$ kök değildir. $c'$ başka bir çocuksa $c \wedge c' = r$'dir, dolayısıyla $f(c) \wedge f(c')$ köktür ve $T_c$ ile $T_{c'}$ farklıdır. Bu, durum 2'dir.
:::

@fig:pdic-kruskal küçük ağaçlardan hangisinin hangisine gömülebilir olduğunu gösterir.

::: figure fig:pdic-kruskal {fig=f13-pdic-kruskal width=0.95}
En çok dört düğümlü sekiz ağaç, boyutlarına göre. Bir çizgi, bir ağaçtan yukarıya, onun gömülebildiği, bir sonraki boyuttaki her ağaca gider. Üç düğümlü yol, üç yapraklı yıldıza gömülebilir değildir. İki yapraklı yıldız, dört düğümlü yola gömülebilir değildir.
:::

::: theorem thm:pdic-kruskal (Kruskal teoremi) {lean="none: Mathlib does not have the theorem of Kruskal"}
Köklü sonlu ağaçlar, gömülebilirlikle birlikte, bir iyi ön sıralamadır. Demek ki köklü sonlu ağaçların her sonsuz $T_0, T_1, \dots$ dizisinde $T_i$'nin $T_j$'ye gömülebildiği $i < j$ vardır.
:::

::: proof
Bir ağacın boyutu düğümlerinin sayısıdır ve parçaları çocuk alt ağaçlarıdır. Bunlar daha küçüktür ve ağaca gömülebilirdir. Teoremin yanlış olduğunu varsayalım. O zaman @lem:pdic-minimal-bad-sequence, bütün $T_i$'lerin bütün çocuk alt ağaçları bir $P$ iyi ön sıralaması oluşturacak biçimde bir $T_0, T_1, \dots$ kötü dizisi verir.

$T_i$'nin çocuk alt ağaçlarını herhangi bir sırayla art arda yazın. Bu, $P$ üzerinde bir $w_i$ sözcüğüdür. @lem:pdic-higman gereğince $w_i$'nin $w_j$'ye gömüldüğü $i < j$ vardır. Demek ki $T_i$'nin çocuk alt ağaçları, $T_j$'nin, gömülebildikleri farklı çocuk alt ağaçlarına gider. Bu, @lem:pdic-embedding-children içindeki durum 2'dir, dolayısıyla $T_i$, $T_j$'ye gömülebilirdir ve dizi kötü değildir.
:::

## Bir ağacın ordinali

Bölüm 6'da bir ağaç, $\omega$'nın kuvvetlerinin bir toplamıydı ve bütün ağaçlar birlikte $\varepsilon_0$'ın altındaki ordinalleri veriyordu. Bir gömme ordinali küçültemiyordu. Aynısını $\Gamma_0$ ile istiyoruz, dolayısıyla toplamlar ve bütün $\varphi_{\alpha}$ fonksiyonları bir ağacın biçiminden gelmelidir. Hangi işlemin kastedildiğini *çocuk sayısı* söyleyebilir.

$a_1 \ge a_2 \ge \dots$, $T$'nin çocuk alt ağaçlarının, büyüklüğe göre ve tekrarlarıyla sıralanmış ordinalleri olsun. $T$'nin $h(T)$ *ordinali* $F_i(a_1, a_2)$'dir; burada $i$, çocuk sayısıdır, ama en çok 4 alınır, ve eksik bir değer 0'dır.

| çocuklar | $h(T) = F_i(a_1, a_2)$ |
| --- | --- |
| 0 | $F_0 = 0$ |
| 1 | $F_1 = a_1$ |
| 2 | $F_2 = a_1 + a_2$ |
| 3 | $F_3 = \varphi_{a_2}(a_1)$, ama $\varphi_{a_2}(a_1) = a_1$ olan *özel durumda* $F_3 = a_1 + a_2$ |
| 4 ya da daha çok | $F_4 = \varphi_{a_1}(a_2)$ |

Bir kökteki üç yaprak $\varphi_0(0) = 1$ verir. Bu, en çok dört düğümlü ağaçlar arasında ordinali 0'dan farklı olan tek ağaçtır. Çocukların ordinalleri $1, 0, 0$ ise ağacın 7 düğümü vardır ve ordinali $\varphi_0(1) = \omega$'dır. Kökte bir yaprak daha, 8 düğüm ve $\varphi_1(0) = \varepsilon_0$ verir. Bölüm 6'da hiçbir ağacın ordinali bu değildi.

::: theorem thm:pdic-kruskal-gamma (Ağaçlar ve Γ₀'ın altındaki ordinaller) {lean="none: Mathlib does not have the theorem of Kruskal"}

1. $S$, $T$'ye gömülebilirse $h(S) \le h(T)$ olur.
2. $\Gamma_0$'ın altındaki her ordinal, sonlu bir $T$ ağacı için $h(T)$'dir ve bütün $h(T)$'ler $\Gamma_0$'ın altındadır.
3. Demek ki Kruskal teoremi, azalan sonsuz bir kod dizisi olmadığını, yani $\Gamma_0$'ın iyi sıralı olduğunu gerektirir.
:::

::: proof
@prop:pdic-gamma-closed gereğince bütün değerler $\Gamma_0$'ın altındadır. $\varphi$'nin değerlerinin $\omega$'nın kuvvetleri olduğunu, dolayısıyla daha küçük iki ordinalin toplamının daha küçük kaldığını ve indisi ya da argümanı büyütürsek $\varphi$'nin azalmadığını kullanırız. Ayrıca $\Gamma_0$'ın altında doğru olan $a < \varphi_a(0)$'ı kullanırız. Adım 1 ve 2, madde 1 olan adım 3'ü hazırlar.

*Adım 1. Her $F_i$ monotondur:* $a_1 \ge a_2$ ve $b_1 \ge b_2$ olmak üzere $a_1 \le b_1$ ve $a_2 \le b_2$ ise $F_i(a_1, a_2) \le F_i(b_1, b_2)$ olur. Yalnızca $F_3$ açık değildir. İki ikilinin hiçbiri özel değilse $\varphi$'nin monotonluğunu kullanın. İkisi de özelse toplamınkini kullanın. İki karışık durum vardır.

- Yalnızca $b$ özeldir. O zaman $\varphi_{a_2}(a_1) \le \varphi_{b_2}(b_1) = b_1 \le b_1 + b_2$ olur.
- Yalnızca $a$ özeldir. O zaman $a_2 \le a_1 \le b_1 < \varphi_{b_2}(b_1)$'dir, dolayısıyla $a_1 + a_2 < \varphi_{b_2}(b_1)$ olur.

*Adım 2. Daha çok çocuk değeri küçültmez:* aynı $a_1 \ge a_2$ için $F_0 \le F_1 \le F_2 \le F_3 \le F_4$'tür. İlk ikisi açıktır. $F_2 \le F_3$: Özel durumda bunlar eşittir; değilse $a_2 \le a_1 < \varphi_{a_2}(a_1)$'dir, dolayısıyla toplam, $\omega$'nın bu kuvvetinin altındadır. $F_3 \le F_4$: $v = \varphi_{a_1}(a_2)$ olsun. $a_1 < \varphi_{a_1}(0) \le v$'dir. Özel durumda ayrıca $a_1 + a_2 < v$ olur. Durum özel değilse ve $a_1 = a_2$ ise $F_3 = F_4$'tür. Özel değilse ve $a_2 < a_1$ ise $\varphi_{a_2}(a_1) < \varphi_{a_2}(v) = v$ olur, çünkü $\varphi_{a_2}$, $\varphi_{a_1}$'in değerlerini yerinden oynatmaz.

*Adım 3. Gömmeler.* $S$ ve $T$'nin düğümlerinin toplam sayısı üzerinde, @lem:pdic-embedding-children içindeki iki durumla, tümevarım kullanırız. Adım 2 gereğince $h(T) \ge a_1$'dir. Demek ki $h(T)$, her çocuk alt ağacının ordinalinden büyük ya da ona eşittir ve durum 1 hipotezden çıkar. Durum 2'de $S$'nin her çocuk alt ağacının ordinali en çok görüntüsününki kadardır ve görüntüler farklıdır. Demek ki $S$'deki en büyük ordinal en çok $T$'deki en büyük ordinaldir, ikincisi de en çok ikincisidir. $T$'nin en az $S$'ninki kadar çocuğu vardır. Adım 1 ve 2, $h(S) \le h(T)$ verir.

*Adım 4. Her ordinal ortaya çıkar.* Kodun boyutu üzerinde tümevarım kullanırız. 0 kodu, tek düğümlü ağaca aittir. İki ya da daha çok terimli bir toplam için, son terimi çıkarılmış toplam ve son terim için ağaçlar alın. Bu iki çocuğu olan bir kökün ordinali, toplamın tamamı olan $F_2$'dir. Şimdi tek bir $\varphi_a(b)$ terimi alın. Bir kodda $b < \varphi_a(b)$'dir. $b \ge a$ ise ordinalleri $b, a, 0$ olan üç çocuk alın. Durum özel değildir, dolayısıyla $F_3 = \varphi_a(b)$ olur. $b < a$ ise ordinalleri $a, b, 0, 0$ olan dört çocuk alın. O zaman $F_4 = \varphi_a(b)$ olur.

*Madde 3.* $c_0 > c_1 > c_2 > \dots$ kodlar olsun. Adım 4, $h(T_i) = c_i$ olan ağaçlar verir. Kruskal teoremi gereğince $T_i$'nin $T_j$'ye gömülebildiği $i < j$ vardır. O zaman madde 1 gereğince, $c_i > c_j$'ye aykırı olarak, $c_i \le c_j$ olur.
:::

@fig:pdic-codes içindeki kod bu yolla 32 düğümlü bir ağaç alır. Özel durum tuhaf görünür, ama o olmadan madde 1 yanlıştır (@exr:pdic-special-case).

## Teoremin gerektirdiği

Madde 3'ün ispatının, Kruskal teoreminden başka neye ihtiyaç duyduğuna bakın. Ağaçlar sonludur ve geri kalan her şey kodlar hakkındaki olgulardır: Sıralamaları doğrusaldır, toplamlar ve $\varphi$ monotondur ve $\varphi$'nin bir değerinin altındaki kodlar toplamlar altında kapalıdır. Burada bunları ordinallerden elde ediyoruz. Ama her biri sonlu kodlar hakkında bir ifadedir ve *boyutları* üzerinde tümevarımla ispatlanabilir. İspatta $\Gamma_0$ boyunca bir tümevarım gizli değildir. H. Friedman, Kruskal teoreminden “$\Gamma_0$ iyi sıralıdır” ifadesine giden gerektirmenin $\mathsf{ACA}_0$'da ispatlanabildiğini gördü ([@gallier1991, Kısım 10] ve [@simpson1985]).

Demek ki $\mathsf{ACA}_0$'ı içeren ve $\Gamma_0$'ın iyi sıralı olduğunu ispatlamayan bir teori Kruskal teoremini ispatlayamaz. $\mathsf{ATR}_0$ teorisi böyledir ve bu, @thm:pdic-atr içindeki ordinaline uyar. Dolayısıyla *$\mathsf{ATR}_0$ Kruskal teoremini ispatlamaz*. Burada ispatlamadığımız tek adım, $\mathsf{ATR}_0$'ın $\Gamma_0$'ın iyi sıralı olduğunu ispatlamadığıdır. Gallier bunu aynı kısımda Friedman, K. McAloon ve Simpson'ın bir sonucu olarak ifade eder.

::: check chk:pdic-kruskal

1. Üç düğümlü yol, kökünün iki çocuğu ve her çocuğunun bir çocuğu olan bir ağaca gömülebilir mi? Kaç farklı gömme vardır?
2. Şu iki ağacın ordinallerini bulun: beş yapraklı bir kök ve ikisi de üç yaprağın kökü olan iki çocuklu bir kök.
3. @thm:pdic-kruskal ispatı, yalnızca bir ağacın değil, *bütün* $T_i$'lerin çocuk alt ağaçlarının birlikte bir iyi ön sıralama olmasını nerede kullanır?
:::
