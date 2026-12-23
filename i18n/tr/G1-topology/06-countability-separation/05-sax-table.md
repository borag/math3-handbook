---
title: Bir uzaylar tablosu
source: content/G1-topology/06-countability-separation/05-sax-table.md
source_hash: "bb880b16"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lynn Steen ve Arthur Seebach, her biri sahip olduğu ve olmadığı özelliklerin listesiyle birlikte 143 uzayı bir kitapta topladılar [@steen1978]. Böyle bir tablo, “normal olmayan ayrılabilir bir regüler uzay var mı?” gibi sorulara bir bakışta cevap verir. @fig:sax-table, bu ciltteki on beş uzayı ve Bölüm 5 ve 6'nın on özelliğini içeren bu türden küçük bir tablodur.

::: figure fig:sax-table {fig=g1-sax-table width=1.0}
On özelliğe karşı on beş uzay: $T_0$, $T_1$, Hausdorff ($T_2$), regüler (reg), normal (nor), birinci sayılabilir (1S), ikinci sayılabilir (2S), ayrılabilir (ayr), Lindelöf (Lin) ve kompakt (kpt). Dolu kare uzayın özelliğe sahip olduğunu, boş kare sahip olmadığını gösterir.
:::

Tablodaki elemanların çoğu bu cildin sonuçlarından çıkar. Bir satırdan fazla açıklama gerektiren satırların nedenlerini veriyoruz.

- $\mathbb{R}$, $\mathbb{Q}$ ve @def:cpt-hilbert-cube tanımındaki Hilbert küpü ayrılabilir metrik uzaylardır. Bu yüzden yalnızca Hilbert küpünün sahip olduğu kompaktlık dışında tablodaki her özelliğe sahiptirler (@prop:cpt-hilbert-cube).
- Sayılamaz bir ayrık uzay, farklı noktalar için $1$ olan metrikle bir metrik uzaydır. Her alt küme kapalı olduğundan ayrılabilir değildir.
- $\mathbb{R}$ üzerindeki sonlu tümleyenler topolojisi birinci sayılabilir değildir. $B_1, B_2, \dots$, $x$ noktasının komşulukları olsun. Her biri yalnızca sonlu sayıda noktayı dışarıda bırakır, bu yüzden bir $y \ne x$ noktası hepsinin içindedir ve $\mathbb{R} \setminus \{ y \}$ komşuluğu hiçbir $B_n$'yi içermez. Her sonsuz küme yoğundur ve her alt küme kompakttır.
- $\mathbb{R}$ üzerindeki sayılabilir tümleyenler topolojisi, @thm:sax-sequence-lemma teoreminden sonraki açıklama gereğince birinci sayılabilir değildir. Lindelöf uzayıdır: bir örtünün boş olmayan bir açık kümesi sayılabilir çoklukta nokta dışarıda bırakır ve sayılabilir çoklukta küme daha bunları örter. Sayılabilir bir küme kapalı olduğundan ayrılabilir değildir. Kompakt değildir: $x_1, x_2, \dots$ farklı noktalarsa $\mathbb{R} \setminus \{ x_n, x_{n+1}, \dots \}$ açık kümeleri $n$ ile büyür ve $\mathbb{R}$'yi örter, ama sonlu sayıda tanesi örtmez.
- İki orijinli doğru ikinci sayılabilirdir: $\mathbb{R}$'nin sayılabilir bir tabanının, doğrunun her kopyası için bir tane olmak üzere iki kopyası sayılabilir bir taban verir.
- $[0, \omega_1)$ ve $[0, \omega_1]$ için, $\gamma < \omega_1$, sayılabilir bir kümedeki sayılabilir ordinallerin supremumu olsun. $(\gamma, \omega_1)$ açık kümesi boş değildir ve sayılabilir kümeyle kesişmez, bu yüzden iki uzay da ayrılabilir değildir. @exr:sax-well-ordered-1c alıştırması, $[0, \omega_1)$'in birinci sayılabilir, $[0, \omega_1]$'in ise birinci sayılabilir olmadığını gösterir.
- @ex:tsp-ordered-square örneğindeki sıralı karenin sayılamaz çoklukta ayrık açık kümesi $\{ s \} \times (0, 1)$ vardır, bu yüzden ayrılabilir değildir. Kompakttır: @exr:tcpt-omega-one-closed alıştırmasının ispatı en küçük elemanlar yerine en küçük üst sınırlarla çalışır. @thm:sax-compact-normal gereğince normaldir.

::: example ex:sax-table-reading (Tabloyu okumak)
Ayrılabilir, regüler ve normal olmayan bir uzay, @thm:sax-lindelof-normal gereğince Lindelöf özelliğine sahip olamaz. Tabloda böyle iki uzay var: Sorgenfrey düzlemi ve Moore düzlemi. Kompakt ve normal olmayan bir uzay, @thm:sax-compact-normal gereğince Hausdorff uzayı olamaz; Sierpiński uzayı ve sonlu tümleyenler doğrusu da böyledir.
:::

Resmi çizen program, tabloyu çizmeden önce her satırı @fig:sax-ladder içindeki resimde görülen gerektirmelerle karşılaştırarak kontrol eder. Bu yüzden tablonun hiçbir satırı bu bölümün bir teoremini bozamaz. Tabloda boşluklar var: uzaylarından hiçbiri Hausdorff olup regüler olmayan bir uzay değildir. @ex:sax-k-line örneğindeki uzay bu boşluğu doldurur ve @exr:sax-k-line-row alıştırması bu uzayın satırını bulmanızı istiyor.

::: check chk:sax-table
1. Tablodaki hangi uzaylar birinci sayılabilir ama ikinci sayılabilir değildir?
2. Tabloda, sayılamaz bir kapalı ayrık alt kümesi olan ayrılabilir bir uzay bulun. Normal midir?
3. Tablodaki hangi uzaylar kompakt Hausdorff uzaylarıdır? Hepsinin normal olduğunu kontrol edin.
:::
