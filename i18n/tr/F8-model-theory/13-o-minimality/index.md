---
title: "O-minimal yapılar ve hücre ayrışımı"
source: content/F8-model-theory/13-o-minimality/index.md
source_hash: "8fed589c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x^3 - x$ polinomu nerede pozitiftir? $(-1, 0)$ ve $(1, \infty)$ aralıklarında. Tek değişkenli her polinom için cevap bu biçimdedir: sonlu sayıda aralık. $\sin x = 0$ nerede geçerlidir? Hiçbir aralık içermeyen sonsuz sayıdaki $k\pi$ noktasında. @fig:omin-opening iki kümeyi gösterir.

::: figure fig:omin-opening {fig=f8-omin-opening width=0.95}
Solda: $x^3 - x$'in grafiği ve eksen üzerinde, renkli olarak, pozitif olduğu küme. Sağda: $\sin x$'in grafiği ve sıfırları. Resim sınırsız kısımları göstermez: soldaki küme $+\infty$'a kadar sürer, sağdaki sıfırlar da iki yönde devam eder.
:::

Bu bölüm, yalnızca birinci türden kümelerin ortaya çıktığı sıralı yapıları inceler. Doğrusunun tanımlanabilir her alt kümesi noktaların ve aralıkların sonlu bir birleşimi olan bir yapı *o-minimal*dir. Koşul yalnızca bir boyuttan söz eder, ama bütün boyutlardaki tanımlanabilir kümeleri ve fonksiyonları denetler. Tanımlanabilir her küme, basit biçimli sonlu sayıda hücreye ayrılır. Tanımlanabilir her fonksiyon, böyle bir ayrışımın parçaları üzerinde süreklidir.

Ana örnek, gerçek kapalı olan sıralı bir cisimdir. Orada tanımlanabilir kümeler, Bölüm 6'nın yarı cebirsel kümeleridir. Teori daha zengin yapılar için de geçerlidir; örneğin üstel fonksiyonlu gerçek sayılar cismi için.

Kısım 13.2 tanımı ve örnekleri verir. Kısım 13.3-13.5 ana teoreme, yani hücrelere ayrışıma götürür. Kısım 13.6 ve 13.7 onu bileşenler, düzgün sınırlar, boyut ve Euler karakteristiği için kullanır. Kısım 13.8 analitik fonksiyonlar, üstel fonksiyon ve rasyonel noktalar hakkında bilinenleri ifade eder, Kısım 13.9 ise düzlemin hücrelerini bir programla hesaplar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. birçok sıralı yapının o-minimal olup olmadığına karar vermek;
2. tanımlanabilir bir ailenin her kümesinden, tanımlanabilir bir kuralla bir nokta seçmek;
3. tek değişkenli tanımlanabilir bir fonksiyonun davranışının yalnızca sonlu kez değiştiğini ispatlamak;
4. $M^n$ uzayını, verilen tanımlanabilir kümelere uyan hücrelere ayırmak ve bunun her zaman mümkün olduğunu ispatlamak;
5. tanımlanabilir bir ailedeki bileşen sayısına bir sınır koymak;
6. tanımlanabilir bir kümenin boyutunu ve Euler karakteristiğini hesaplamak ve bunları, tanımlanabilir birebir örten bir dönüşüm bulunmadığını göstermek için kullanmak;
7. polinomlar için düzlemin bir hücre ayrışımını elle ve bir programla hesaplamak.

## Ön koşullar

F2'den tanımlanabilir kümeler (@def:dfn-definable, @thm:dfn-automorphism) ve yoğun sıralamalar (@def:dfn-dlo, @thm:dfn-dlo-qe) gerekir. Bölüm 1'den tanımlanabilir kümelerin kodları (@def:mstr-elimination-imaginaries, @lem:mstr-codes) gerekir. Bölüm 4'ten @def:qelm-doag tanımındaki sıralı gruplar gerekir. Bölüm 6'dan gerçek kapalı cisimler (@thm:rcfm-equivalents, @cor:rcfm-line), Kısım 13.9 için ayrıca Sturm teoremi (@thm:rcfm-sturm) gerekir. Kısım 13.9 resültantları (@def:splf-resultant), ilkel polinomları (@def:pring-primitive) ve Gauss lemmasını (@thm:pring-gauss-lemma) kullanır. Kısım 13.2'deki bir ispat merkezleyenleri (@def:act-centralizer) kullanır. N1'den en küçük üst sınırlar ve doğru üzerindeki sürekli fonksiyonlar gerekir.
