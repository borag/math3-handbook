---
title: Filtreler ve ağlar
source: content/G1-topology/08-filters-nets/index.md
source_hash: "fb03eaa5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir metrik uzayda diziler bir kümenin kapanışını bulur, sürekliliği test eder ve kompaktlığı test eder. Genel bir uzayda bu işleri yapamazlar. Bölüm 1 ve 2'de sayılabilir tümleyenler doğrusunu görmüştük: orada bir kümenin kapanışında, kümenin hiçbir dizisinin ulaşmadığı noktalar bulunabilir. Bu bölüm diziyi, daha büyük bir sıralı kümeyle indislenen bir nokta ailesiyle değiştirir. @fig:fil-opening ana örneği gösteriyor: ağın $p$ noktasının her komşuluğunda bir noktası vardır ve daha küçük komşuluklar sıralamada daha sonra gelir.

::: figure fig:fil-opening {fig=g1-fil-opening width=0.8}
$p$ noktasına yakınsayan bir ağ. İndisleri $p$ noktasının komşuluklarıdır ve daha küçük bir komşuluk daha sonra gelir. Ağın her $U$ komşuluğunda bir $x_U$ noktası vardır ve bu nokta bir sonraki, daha küçük kümenin dışında çizilmiştir. Sonraki indislerin noktaları daha küçük kümelerde yer alır, bu yüzden $p$ noktasına yaklaşırlar.
:::

Bu fikri kesinleştirmenin iki yolu vardır. Ağ, resimdeki gibi yönlendirilmiş bir kümeden tanımlı bir fonksiyondur. Filtre, F3'ün Bölüm 9'undaki gibi büyük kümelerden oluşan bir ailedir. İkisi aynı teoriyi verir ve bu bölüm bunu ispatlar. Ağlar dizilere benzer, bu yüzden N3'teki ispatlar az değişiklikle aktarılır. Filtreler küme ailesidir, bu yüzden bir indis kümesine ihtiyaç duymaz ve Mathlib bütün limitler için filtreleri kendi dili olarak alır.

Son kısım ultrafiltreleri kullanır. Bir uzay, ancak ve ancak üzerindeki her ultrafiltre yakınsıyorsa kompakttır. Bölüm 9, Tychonoff teoremini bu testle ispatlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- dizilerin kapanışı bulmadığı uzaylar vermek ve birinci sayılabilir uzayların dizisel olduğunu ispatlamak;
- ağlarla ve filtrelerle kapanışları bulmak, sürekliliği ve Hausdorff özelliğini test etmek;
- bir ağdan onun kuyruk filtresine ve bir filtreden onun ağına geçmek ve ikisinin neden aynı limitleri verdiğini söylemek;
- bir kümelenme noktasından yakınsak bir alt ağ kurmak;
- bir uzayın ancak ve ancak üzerindeki her ultrafiltre yakınsıyorsa ve ancak ve ancak her ağın yakınsak bir alt ağı varsa kompakt olduğunu ispatlamak.

## Ön koşullar

F3'ten filtreleri, ultrafiltreleri ve Zorn lemmasıyla bunların varlığını (@def:club-filter, @def:club-ultrafilter, @prop:club-ultrafilter-char, @thm:club-ultrafilter-exists) ve sayılabilir bir sayılabilir ordinal kümesinin $\omega_1$ altında bir üst sınırı olduğunu (@thm:cof-successor-regular, @lem:cof-bounded) bilmeniz gerekir. N3'ten metrik uzaylardaki dizileri bilmeniz gerekir. Bölüm 1 ve 2'den komşulukları, yakınsak dizileri, sıralama topolojisini, bir noktada sürekliliği ve açık kümelerle kapanışı (@def:tsp-neighbourhood, @def:tsp-convergence, @def:tsp-order-topology, @def:tmap-continuous-at, @prop:tsp-closure-limit-points) bilmeniz gerekir. Bölüm 5 ve 6'dan kapalı kümelerle kompaktlığı, Hausdorff uzaylarını ve birinci sayılabilir uzayları (@thm:tcpt-fip, @def:tcpt-hausdorff, @def:sax-first-countable, @thm:sax-sequence-lemma) bilmeniz gerekir.
