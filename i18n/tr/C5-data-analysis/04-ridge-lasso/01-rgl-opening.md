---
title: "Bir şarabın on bir ölçümü"
source: content/C5-data-analysis/04-ridge-lasso/01-rgl-opening.md
source_hash: "40ca2bcc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 1'deki 1599 kırmızı şarabın her biri için on bir kimyasal ölçüm ve bir kalite notu vardır; bu not, en az üç tadımcının verdiği puanların ortadaki değeridir [@cortez2009]. Dosyadaki notlar 3 ile 8 arasındadır. Ölçümler notu öngörebilir mi?

## Bir test kümesi

400 şarabı test kümesi olarak ayırır ve kalan 1199 şarap üzerinde uydururuz. `examples/C5/cluster` içindeki SplitMix64 üreteci, 4 tohumuyla, dosyadaki sırayla her şarap için bir düzgün dağılmış sayı çeker. En küçük sayılara sahip 400 şarap test kümesini oluşturur. Şarapları 1'den başlayarak sayarsak ilk test şarapları dosyanın 9, 18, 20, 22 ve 24 numaralı satırlarıdır.

$n = 1199$ ve $p = 11$ olsun. Her eğitim sütunundan ortalamasını çıkarır ve sütunu $s_j$ ölçeğine, yani sapmaların karelerinin ortalamasının kareköküne böleriz. Bölen, @def:dmx-standardized içindeki $n - 1$ değil, $n$'dir. Böylece $X$ eğitim matrisinin her $x_j$ sütununun ortalaması 0'dır ve $\lVert x_j \rVert^2 = n$ olur; $X^{\mathsf T} X / n$ ise korelasyon matrisidir. $y_i$ yanıtı, kaliteden onun eğitim ortalaması olan $\bar y = 5.641$ çıkarılarak elde edilir.

Test şarapları, eğitim ortalamaları ve ölçekleriyle standartlaştırılır. Bir $b$ katsayı vektörü, standartlaştırılmış ölçümleri $z$ olan bir şarap için $\bar y + z^{\mathsf T} b$ değerini öngörür. $T$ test kümesi, $q_i$ de $i$ şarabının kalitesi olsun. $b$'nin test hatası şudur:
$$ \frac{1}{400} \sum_{i \in T} \big( q_i - \bar y - z_i^{\mathsf T} b \big)^2 . $$ {#eq:rgl-test-error}
Bu bölümde öngörü hakkındaki her iddia bir test hatasıdır ve hiçbir uydurma test şaraplarını görmez.

## En küçük kareler

@fig:rgl-opening içindeki resim, eğitim şaraplarının $\hat\beta$ en küçük kareler katsayılarını, her iki yanda iki standart hatayla birlikte gösterir. Standart hatalar $\hat\sigma = 0.645$ değerini kullanır; buradaki bölen, on bir ölçüm ve $\bar y$ sabit terimi için $n - 12$'dir.

En büyük katsayı 0.317 ile alkolündür: öteki ölçümler sabit kaldığında, alkolü bir ölçek birimi daha fazla olan bir şarabın notu 0.317 puan daha yüksektir. Onu 0.167 ile sülfatlar izler; uçucu asitliğin katsayısı ise $-0.196$'dır. Beş çubuk 0'ı keser: sabit asitlik, sitrik asit, kalıntı şeker, serbest kükürt dioksit ve yoğunluk.

En geniş çubuklar, standart hatası 0.052 olan sabit asitliğin ve 0.047 olan yoğunluğun çubuklarıdır. Bu iki sütunun varyans şişirme faktörleri en büyüktür: 7.78 ve 6.24 (@prop:ols-vif). Sabit asitliğin yoğunlukla korelasyonu 0.663, sitrik asitle korelasyonu 0.675'tir. Bu, hafif türden bir [[multicollinearity|çoklu doğrusal bağlantı]]dır: $X$'in koşul sayısı 7.18'dir ve hiçbir faktör 10'a yakın değildir.

Test şarapları üzerinde en küçük karelerin hatası 0.436'dır. $b = 0$ ile elde edilen $\bar y$ öngörüsünün hatası ise 0.635'tir. Demek ki ölçümler işe yarar, ama on bir katsayının bazıları yalnızca varyans ekliyor olabilir. Bu bölüm iki çare dener: bütün katsayıları 0'a doğru küçültmek (@sec:rgl-ridge) ya da bazılarını tam olarak 0 yapmak (@sec:rgl-lasso). Her birinin bir $\lambda$ ağırlığı vardır ve @sec:rgl-choose bu ağırlığı seçer.

::: check chk:rgl-opening
1. Merkezlemeden sonra sabit terim neden $b$ içinde yer almaz?
2. Bir ölçüm litre başına gram olarak verilmiştir. Onu litre başına miligram olarak verirsek standartlaştırılmış katsayısı değişir mi?
3. Test şarapları neden kendi ortalamalarını ve ölçeklerini değil de eğitim ortalamalarını ve ölçeklerini kullanmalıdır?
:::
