---
title: "Notlar"
source: content/D4-probabilistic-method/02-alterations/notes.md
source_hash: "15535824"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

P. Erdős, Ramsey sayıları için rastgele boyamayı 1947'de ortaya koydu [@erdos1947]. 1959'da çevre ve kromatik sayı üzerine teoremi, her kısa döngüden bir köşe silerek ispatladı [@erdos1959] ve bu, silme yönteminin ilk kullanımıydı. P. Erdős ve A. Hajnal bunu 1966'da düzgün hiperçizgelere genişletti [@erdoshajnal1966]. Ramsey sınırının $1/e$ çarpanlı silme biçimi, [@alon2016, Bölüm 3] içindeki düzeltmeler bölümünün ilk örneğidir. $R(3, k)$ için Erdős, $(k / \ln k)^2$ mertebesine 1961'de daha ince bir silmeyle ulaştı; J. Spencer aynı mertebeyi 1977'de yerel lemmayla buldu [@spencer1977].

Baskın kümeler üzerindeki sınırı 1974'te V. I. Arnautov ve 1975'te C. Payan buldu. L. Lovász, bir hiperçizgenin açgözlü örtüsü için sınırı 1975'te ispatladı [@lovasz1975b] ve benzer bir açgözlü argüman, @prop:altr-greedy-dominating önermesindekiyle aynı türden bir sınır verir. N. Alon 1990'da sınırın keskin olduğunu gösterdi [@alon1990].

M. Ajtai, V. Chvátal, M. Newborn ve E. Szemerédi kesişme lemmasını 1982'de ispatladı [@ajtai1982]; F. T. Leighton onu 1983'te, çip tasarımı için, bağımsız olarak buldu. Rastgele bir üretilmiş alt çizgeyle yapılan ispat daha sonra bulundu ve B. Chazelle, M. Sharir ve E. Welzl'e aittir. E. Szemerédi ve W. T. Trotter gelişler üzerine teoremlerini 1983'te [@szemereditrotter1983], hücrelerle yapılan uzun bir argümanla ispatladı. L. A. Székely 1997'de, kesişme lemmasının bu teoremi birkaç satırda verdiğini gördü [@szekely1997]. E. N. Gilbert kodlar üzerindeki sınırı 1952'de ispatladı [@gilbert1952]; R. R. Varshamov da onu 1957'de doğrusal kodlar için ispatladı.

## Buradan nereye

Bölüm 3, bir sayımın sıfır olma olasılığını varyansıyla sınırlar ve böylece rastgele nesnelerin, beklenen değerin öngördüğü kötü parçalara sahip olduğunu gösterir. Bölüm 5, @sec:altr-opening ve @sec:altr-limits kısımlarındaki sınırları iyileştiren yerel lemmayı ispatlar. Bölüm 11, rastgele baskın kümeyi koşullu beklenen değerler yöntemiyle deterministik bir algoritmaya dönüştürür. Kesişme lemmasının ayrık geometride birçok kullanımı vardır: birim uzaklıklar için, sayı kümelerinin toplamları ve çarpımları için ve eğrilerin gelişleri için. D5 Kodlama Teorisi, kodları ve @sec:altr-codes kısmındaki sınırları, doğrusal kodlarla birlikte tam olarak ele alır.

## Başka kitaplar

[@alon2016, Bölüm 3] silme yöntemini Ramsey sayıları, bağımsız kümeler ve çevre ile işler; baskın kümeler [@alon2016, Bölüm 1] içindedir. [@molloy2002] silmeyi ve kemirme yöntemini çizge boyamaları için kullanır. [@west2001, Kısım 3.1] baskın kümeleri bir çizge parametresi olarak ele alır. [@diestel2017, Bölüm 11], Erdős'ün çevre üzerine teoremini D3'tekiyle aynı ispatla verir.
