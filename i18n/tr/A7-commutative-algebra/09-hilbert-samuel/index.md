---
title: "Hilbert-Samuel fonksiyonları ve boyut teoremi"
source: content/A7-commutative-algebra/09-hilbert-samuel/index.md
source_hash: "e8db9018"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$xz = y^2$ konisi bir yüzeydir ve $2$ olan boyutu, asal ideal zincirleriyle tanımlanmıştı. $2$ sayısını görmenin başka bir yolu daha vardır: saymak. $x, y, z$'nin derecesi $n$ olan polinomlarından kaçı koni üzerinde bağımsız kalır? Yanıt $2n + 1$'dir; bu, $n$'ye göre derecesi $1$ olan bir polinomdur (@fig:hsam-opening). Bütün uzay için bu sayı $\binom{n + 2}{2}$'dir ve derecesi $2$'dir. Boyut, büyümenin derecesinden bir fazladır.

::: figure fig:hsam-opening {fig=a7-hsam-opening width=0.9}
Solda $xz = y^2$ konisinin gerçek noktaları. Sağda, $n \le 6$ için, koni üzerinde derecesi $n$ olan bağımsız formların $2n + 1$ sayısı. Noktalar bir doğru üzerindedir, dolayısıyla büyümenin derecesi $1$'dir; bu, yüzeyin boyutundan bir eksiktir.
:::

Bu bölüm sayımı bir teoriye dönüştürür. Hilbert teoremi, böyle bir sayının bütün büyük dereceler için bir polinom olduğunu söyler. Bir $(A, \mathfrak{m}, k)$ yerel Noether halkası için bu sayı $A/\mathfrak{m}^n$'nin uzunluğudur ve o da bir polinomdur. Bu polinomun $d(A)$ derecesi, en uzun asal zincirinin uzunluğuna eşittir ve kapalı noktayı belirleyen elemanların en az sayısına da eşittir. Bu, boyut teoremidir. Baş katsayı daha ince bir sayı, katlılığı verir; katlılık pürüzsüz bir noktada $1$'dir, bir düğümde, bir sivri noktada ya da koninin tepe noktasında ise $2$'dir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir idealin homojen olup olmadığına karar vermek ve bir hiperyüzeyin yerel halkasının ilişkili dereceli halkasını hesaplamak;
- polinom halkalarının bölüm halkalarının Hilbert fonksiyonlarını, Hilbert polinomlarını ve Hilbert serilerini elle ve programla hesaplamak;
- Hilbert teoremini ve onun yerel biçimini, yani Hilbert-Samuel fonksiyonu hakkındaki teoremi ifade edip ispatlamak;
- zincirlerle tanımlanan boyutun, $d(A)$ derecesinin ve üreteçlerin en az sayısı olan $\delta(A)$'nın eşit olduğunu ispatlamak;
- teoremi tek bir elemana göre bölüm halkaları ve tamlamalar için kullanmak ve verilen elemanların bir parametre sistemi oluşturup oluşturmadığına karar vermek;
- bir yerel halkanın katlılığını hesaplamak ve onu düzlem eğrileri için denklemin mertebesi olarak okumak.

## Ön koşullar

A4'ten Noether modülleri ve Hilbert taban teoremi ile birlikte [[monomial-ideal|tek terimli idealler]] ve standart tek terimliler (Bölüm 11) gerekir. A6'dan bir modülün [[module-length|uzunluğu]] ve bunun toplamsallığı (Bölüm 9), Nakayama lemması (Bölüm 12) ve bir polinom halkasının Hilbert serisi (Bölüm 8) gerekir. Bu kitaptan [[krull-dimension|Krull boyutu]] (Bölüm 1), [[ring-localization|yerelleştirme]] (Bölüm 2), [[artinian-ring|Artin halkaları]] (Bölüm 3) ve [[associated-prime|ilişkili asallar]] (Bölüm 4) gerekir. Bölüm 7 yükseklik teoreminin karşıtını, Bölüm 8 ise Artin-Rees lemmasını ve tamlamayı verir.
