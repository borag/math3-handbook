---
title: ℕ'den ℚ'ya
source: content/F1-proofs/11-n-to-q/index.md
source_hash: "791786d7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$-3$ sayısı nedir? Onu kullanabilirsiniz: $5 + (-3) = 2$ olduğunu ve $(-3) \cdot (-3) = 9$ olduğunu bilirsiniz. Peki bu sayı nereden gelir ve eksi çarpı eksi neden artı eder? Aynı sorular $\frac23$ için ve 2 sayısının kendisi için de geçerlidir. Okulda sayı sistemleri birbiri ardından gelir, her birinin kuralları vardır ve bu kurallar ispatlanmaz, öğrenilir. Bu bölüm sistemleri tek bir başlangıçtan sırayla kurar. Başlangıç, Dedekind ve Peano'ya ait, doğal sayılar için kısa bir aksiyom listesidir. Bu aksiyomlardan $\mathbb{N}$ üzerinde toplamayı, çarpmayı ve sıralamayı tanımlar, kurallarını ispatlarız. Sonra, Bölüm 6'daki gibi iki bölüm kümesi tam sayıları ve rasyonel sayıları verir. Her birinin kuralları, bir önceki sistemin kurallarından ispatlanır.

::: figure fig:number-towers {fig=f1-number-towers width=0.8}
Bu bölümün sayı sistemleri, her biri bir sonrakinin içinde. Her adım yeni sayılar ekler ve bunlarla birlikte daha küçük sistemin her zaman izin vermediği bir işlemi getirir: $\mathbb{Z}$ her çıkarmaya, $\mathbb{Q}$ ise 0'dan farklı bir sayıya her bölmeye izin verir. Son adım, $\mathbb{R}$'ye geçiş, en küçük üst sınırları ekler. Bu bölüm bu adımın neden gerekli olduğunu gösterir ve N1 onu yapar.
:::

@fig:number-towers planı gösterir. Her adımda yeni sistem, eskisini içinde barındırır ve eski sayılar üzerindeki işlemler aynı kalır. Sonunda yöntemin sınırıyla karşılaşırız. Rasyonel sayıların boşlukları vardır: karesi 2'den küçük olan rasyonel sayılar kümesi üstten sınırlıdır ama $\mathbb{Q}$ içinde bir en küçük üst sınırı yoktur. Gerçek sayılar bu boşlukları doldurur. Son kısımlar gerçek sayıların neyi sağlaması gerektiğini söyler ve yapının ilk adımlarını Lean'de gösterir.

Bu bölüm, önceki bölümlerin araçlarıyla yapılan uzun bir alıştırmadır. Her ispat kısadır ve çoğu ispat tümevarımla veya temsilciler üzerinde bir kontrolle yapılır. Mesele, kuralların şaşırtıcı olması değildir. Mesele, birkaç aksiyomun hepsini ispatlamaya yetmesi ve ispatları görebilmenizdir. Hesapları bir arkadaşınızla birlikte yapın: biri kuralı yazsın, öteki her adımın zaten ispatlanmış bir kural kullandığını kontrol etsin.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Peano aksiyomlarını ifade etmek ve bir başlangıcı ve bir adımı olan bir kümenin Peano sistemi olup olmadığını test etmek;
- özyineleme teoremini ifade etmek ve ispatının neden bir ikililer kümesi kurduğunu açıklamak;
- $\mathbb{N}$ üzerinde toplamayı, çarpmayı ve sıralamayı özyinelemeyle tanımlamak ve kurallarını tümevarımla ispatlamak;
- tam sayıları doğal sayı ikililerinin sınıfları olarak, çarpmaları ve sıralamalarıyla birlikte tanımlamak ve her işlemin iyi tanımlı olduğunu kontrol etmek;
- rasyonel sayıları tam sayı ikililerinin sınıfları olarak tanımlamak, cisim işlemlerinin iyi tanımlı olduğunu ispatlamak ve ondalık açılımları hesaplamak;
- karesi 2'den küçük olan rasyonel sayılar kümesinin $\mathbb{Q}$ içinde en küçük üst sınırı olmadığını ispatlamak;
- gerçek sayıların sahip olması gereken özellikleri listelemek;
- doğal sayıların bir Lean tanımını ve bu tanım hakkındaki kısa Lean ispatlarını okumak.

## Ön koşullar

Bölüm 7'deki doğal sayılara ve tümevarıma (@def:natural-numbers, @thm:induction) ve özyinelemeli tanımlara (@prop:recursion-unique) ihtiyacınız var. Bölüm 6'dan denklik bağıntılarına, bölüm kümelerine ve iyi tanımlı fonksiyonlara (@def:quotient-set, @prop:well-defined-quotient-map), ikililerin sınıfları olarak tam sayılara (@def:int-pair, @prop:int-from-pairs), tam sıralamalara (@def:total-order) ve en küçük üst sınırlara (@def:least-upper-bound) ihtiyacınız var. Bölüm 3'ten, karesi 2 olan bir rasyonel sayı bulunmadığının ispatına (@thm:no-rational-square-two) ihtiyacınız var. Ondalık açılımlar kısmı Bölüm 10'daki güvercin yuvası ilkesini (@cor:card-pigeonhole) kullanır. En sade biçim üzerindeki ispat ise Bölüm 8'deki en büyük ortak böleni ve Bézout özdeşliğini kullanır.
