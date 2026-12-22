---
title: Özet
source: content/D1-discrete-mathematics/01-counting/summary.md
source_hash: "14fed16b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $A$ sonlu kümesinin büyüklüğü, $[n] = \{1, \dots, n\}$ kümesinden $A$'ya birebir örten bir fonksiyon olduğunda $n$'dir (@def:finite-count). Birebir örten bir fonksiyon büyüklüğü korur (@prop:cnt-same-size) ve bu, bölümdeki her sayımın temelidir.
- Toplama ilkesi: ayrık sonlu kümelerin birleşiminin büyüklüğü, büyüklüklerin toplamıdır (@thm:sum-rule). Tümleyen kuralı bir kümenin dışarıda bıraktığını sayar. Örtüşmeler ve eksik durumlar iki sık hatadır.
- Çarpma ilkesi: $\lvert A \times B \rvert = \lvert A \rvert \cdot \lvert B \rvert$ olur. Genel biçimiyle, $i$. seçimin her zaman $n_i$ seçeneği olduğu $k$ seçimlik bir dizi, $n_1 n_2 \cdots n_k$ sonuç verir (@thm:product-rule).
- $A$ alfabesi üzerinde $k$ uzunluğundaki bir kelime, $A^k$ kümesinin bir elemanıdır (@def:word). $n$ harf üzerinde $k$ uzunluğunda $n^k$ kelime vardır ve $A$'dan $B$'ye $\lvert B \rvert^{\lvert A \rvert}$ fonksiyon vardır (@thm:count-functions).
- $n$ elemanlı bir kümenin $2^n$ alt kümesi vardır (@thm:count-subsets). Bu sonuç, alt kümeler ile ikili kelimeler arasındaki birebir örten fonksiyondan çıkar. Bir program, ikili düzende 0'dan $2^n - 1$'e kadar sayarak bunları listeler (@alg:enumerate-subsets).
- Eşleme yoluyla ispat, iki kümenin aynı büyüklükte olduğunu aralarındaki birebir örten bir fonksiyonla gösterir. 1 elemanını ekleyip çıkarmak, $[n]$ kümesinin çift sayıda elemanlı ve tek sayıda elemanlı alt kümelerinin eşit sayıda olduğunu gösterir (@prop:cnt-even-odd).
- İki yoldan sayma, bir ikililer kümesini satırlara göre ve sütunlara göre sayar ve iki toplam birbirine eşittir (@thm:double-counting). Her iki tarafın da saydığı kümeyi her zaman adlandırın.
- El sıkışma sayımı: derecelerin toplamı, el sıkışma sayısının iki katıdır (@prop:handshake-count). Bu yüzden el sıkışma sayısı tek sayı olan kişilerin sayısı çift sayıdır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $[n]$ | ilk $n$ pozitif tam sayının oluşturduğu $\{1, 2, \dots, n\}$ kümesi | @sec:what-counting-means |
| $\lvert A \rvert$ | $A$ sonlu kümesinin eleman sayısı | @sec:what-counting-means |
| $A^{k}$ | $A$ alfabesi üzerinde $k$ uzunluğundaki kelimelerin kümesi | @sec:functions-subsets-words |
| $B^{A}$ | $A$'dan $B$'ye fonksiyonların kümesi | @sec:functions-subsets-words |
| $\chi_{S}$ | $S$ alt kümesinin gösterge fonksiyonu; $S$ üzerinde değeri 1, $S$ dışında 0'dır | @sec:functions-subsets-words |
| $\mathcal{P}(A)$ | $A$'nın kuvvet kümesi, yani alt kümelerinin kümesi | @sec:functions-subsets-words |
| $\lfloor x \rfloor$ | $x$'in tam değeri, yani $x$'ten büyük olmayan en büyük tam sayı | @sec:double-counting |
| $\deg(p)$ | $p$'yi içeren el sıkışmaların sayısı | @sec:handshake-count |
