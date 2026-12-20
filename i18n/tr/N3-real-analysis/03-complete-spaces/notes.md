---
title: Notlar
source: content/N3-real-analysis/03-complete-spaces/notes.md
source_hash: "96a6a1cd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Bir dizinin terimleri üzerindeki koşul, metrik uzaylardan daha eskidir. Augustin-Louis Cauchy bu koşulu 1821 tarihli dersinde [@cauchy1821] bir serinin kısmi toplamları için ifade etti: terim bloklarının toplamları istenildiği kadar küçüldüğünde seri yakınsar. Bunu apaçık kabul etti. Gerçek sayıların bir tanımı olmadan, böyle bir dizinin limiti olduğunu ispatlayamazdı. Sonraki elli yılın kuruluşları bu boşluğu doldurdu.

Bu boşluğu ilk dolduran Charles Méray oldu, 1869 tarihli bir makalede [@meray1869]. Cauchy koşulunu sağlayan rasyonel sayı dizilerini yeni sayılar olarak aldı ve farkları $0$'a yakınsayan iki diziye eşit dedi. Georg Cantor aynı kuruluşu 1872'de, yığılma noktalarını da adlandıran trigonometrik seriler makalesinde verdi [@cantor1872]. Cantor bu dizilere temel diziler dedi. Yeni sayıların temel dizilerini de oluşturdu ve bunların yeni bir şey vermediğini gözlemledi. Böylece süreç, @sec:cmpl-reals-padics içindeki gibi, bir adımdan sonra durur. Aynı yıl Richard Dedekind gerçek sayıları kesimlerle kurdu [@dedekind1872] ve N1 onun yöntemini izler.

Felix Hausdorff, 1914 tarihli kitabında [@hausdorff1914] kuruluşu sayılardan uzaylara taşıdı. Temel dizilerinin her biri yakınsayan bir metrik uzaya tam dedi ve bir metrik uzayın tamlamasını, @sec:cmpl-completion kısmının yöntemiyle, bu dizilerin sınıflarından kurdu. Stefan Banach, tam normlu uzayları 1922 tarihli tezinin [@banach1922] zemini yaptı. Bu tezde Bölüm 8'deki büzülme dönüşümü teoremini de ispatladı. Kazimierz Kuratowski, 1935'te [@kuratowski1935] her metrik uzayı bir izometriyle sınırlı fonksiyonlarının uzayının içine yerleştirdi. Bu, @exr:cmpl-kuratowski-embedding içindeki gibi, tamlamayı dizi sınıfları olmadan verir.

$p$-adik sayılar analizden değil, sayı teorisinden geldi. Kurt Hensel onları 1897'de [@hensel1897], bir fonksiyonun bir nokta çevresindeki kuvvet serisine benzetmeyle, sayıların bir asalın kuvvetleri cinsinden açılımları olarak getirdi. Polinomların köklerini bu sayılarda, @alg:cmpl-hensel algoritmasının yöntemiyle, basamak basamak buldu. $\mathbb{Q}_p$'nin, $\mathbb{Q}$'nun $p$-adik uzaklığa göre tamlaması olarak görülmesi daha sonra geldi ve bugün olağan ilk tanımdır [@gouvea1997].

## Buradan nereye

Bölüm 4, bir metrik uzayın ancak ve ancak tam ise ve her $\varepsilon$ için $\varepsilon$-yuvarlarıyla sonlu bir örtüsü varsa kompakt olduğunu gösterir. Yani tamlık, kompaktlığın yarısıdır. Bölüm 7, tam bir normlu uzaya Banach uzayı der ve bu bölümdeki $\ell^1$, $\ell^2$, $\ell^\infty$ ve $C[a, b]$ uzaylarını onların arasında bulur. Bölüm 8, tam bir metrik uzayın bir büzülme dönüşümünün tek bir sabit noktası olduğunu ispatlar ve bunu denklemler ile diferansiyel denklemler için kullanır. Bölüm 9, @thm:cmpl-cantor-intersection içindeki iç içe yuvarlarla, tam metrik uzaylar için Baire teoremini ispatlar. Bölüm 13, @prop:cmpl-l1-incomplete önermesine basamak fonksiyonlarıyla döner ve Lebesgue integralinin $L^1$ uzayının onların tamlaması olduğunu belirtir. $p$-adik sayılar T rafında, sayı cisimleri ve yerel cisimler ciltlerinde geri döner. Orada Hensel yöntemi ilk araçtır.

## Başka kitaplar

[@rudin1976, Bölüm 3] tam metrik uzayları Cauchy dizileriyle tanımlar ve tamlamayı bir alıştırmaya bırakır. [@pugh2015, Bölüm 2] tamlamayı Cauchy dizilerinin sınıflarıyla kurar, ayrıca sınırlı fonksiyonlara gömmeyle de kurar. [@tao2016b, Bölüm 1] tam alt uzaylar üzerindeki sonuçları özenle ispatlar ve tamlamayı alıştırmalarında ele alır. [@searcoid2006] tamlığa bütün bir bölüm ayırır ve tam ve tam olmayan uzaylardan çok sayıda örnek verir. [@gouvea1997] $\mathbb{Q}_p$'yi bir tamlama olarak kurar ve Hensel lemmasını, bu bölüme yakın bir düzeyde ispatlar. [@koblitz1984, Bölüm 1] aynı konuları daha hızlı işler ve $p$-adik analize geçer. Mathlib tamlığı `CauchySeq`, `CompleteSpace` ve `IsComplete` ile ifade eder, tamlamayı `UniformSpace.Completion` olarak kurar ve `Padic` türünü rasyonel sayıların $p$-adik norma göre tamlaması olarak, $p$-adik tam sayılar için de `PadicInt` ile tanımlar [@mathlib2026].
