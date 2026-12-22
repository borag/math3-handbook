---
title: Alıştırmalar
source: content/D12-algorithms/10-strings/exercises.md
source_hash: "56d26184"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:str-pi-hand {level=1}
$p = \text{abcabdabcabc}$ örüntüsünün önek fonksiyonunu @alg:str-prefix-function ile hesaplayın. Sonra bu örüntü için @alg:str-kmp algoritmasını abcabdabcabdabcabc metni üzerinde çalıştırın. Geçişleri ve karşılaştırma sayısını verin.
:::

::: exercise exr:str-sa-hand {level=1}
abracadabra kelimesinin soneklerini sıralı olarak yazın. Sonek dizisini, lcp dizisini ve tekrarlanan en uzun faktörü verin. Kelimenin boş olmayan kaç farklı faktörü vardır?
:::

::: exercise exr:str-rk-hand {level=1}
@alg:str-rabin-karp algoritmasını 10 tabanında, 7 modülünde, 14142135623730 basamakları üzerinde 35 örüntüsüyle çalıştırın. Her pencerenin parmak izini yazın; geçişleri ve yanlış eşleşmeleri işaretleyin.
:::

::: exercise exr:str-shortest-border {level=2}
$w$, uzunluğu $n$ olan ve boş olmayan bir kenarlığı bulunan bir kelime olsun. $u$ da onun boş olmayan en kısa kenarlığı olsun. $u$'nun boş olmayan bir kenarlığı olmadığını ve $2|u| \le n$ olduğunu gösterin. $2|u| = n$ olan bir kelime verin.
:::

::: exercise exr:str-pi-changes {level=2}
$\pi$, uzunluğu $m$ olan bir örüntünün önek fonksiyonu olsun. $\pi(q + 1) \le \pi(q) + 1$ olduğunu ve $\pi(q) - \pi(q + 1) > 0$ olan düşüşlerin toplamının $m$'den küçük olduğunu gösterin. Buradan $\sum_{q=1}^{m-1} |\pi(q + 1) - \pi(q)| < 2m$ sonucunu çıkarın.
:::

::: exercise exr:str-all-periods {level=2}
(a) abaabaab kelimesinin bütün periyotlarını bulun. (b) $r$, uzunluğu $n$ olan bir $w$ kelimesinin en küçük periyodu olsun. Ancak ve ancak $r < n$ ise ve $r$, $n$'yi bölüyorsa bir $u$ kelimesi ve bir $k \ge 2$ için $w = u^k$ olduğunu gösterin. (c) Bir metinde $p$'nin iki geçişi, $s' - s < |p|$ olmak üzere $s < s'$ kaydırmalarında başlıyor. $p$'nin $s' - s$ periyodu olduğunu gösterin. (d) $p$'nin en küçük periyodu $r$ olsun. @thm:str-fine-wilf teoremini kullanarak, $s' - s \le |p| - r$ olan iki geçiş arasındaki uzaklığın $r$'nin bir katı olduğunu gösterin.
:::

::: exercise exr:str-wildcard {level=2}
Bir örüntü, herhangi bir harfle eşleşen ? sembolünü içerebilir. (a) Tek bir ? içeren $p = p' \, ? \, p''$ örüntüsü için, uzunluğu $n$ olan bir metindeki bütün geçişleri @alg:str-kmp algoritmasıyla $O(n + m)$ adımda bulun. (b) Herhangi bir sayıda ? için @def:str-fingerprint içindeki parmak izlerini uyarlayın: ? konumlarını toplamın dışında bırakın. Örüntüdeki ? sayısı sabitse her pencerenin yine $O(1)$ adımda güncellenebildiğini gösterin.
:::

::: exercise exr:str-distinct-abab {level=2}
abab kelimesinin sonek dizisini ve lcp dizisini hesaplayın. Boş olmayan farklı faktörlerinin sayısını bulmak için @prop:str-distinct-substrings önermesini kullanın, sonra sayıyı kontrol etmek için bu faktörleri tek tek yazın.
:::

::: exercise exr:str-fine-wilf-sharp {level=3}
(a) @thm:str-fine-wilf teoreminin $n \ge p + q - \gcd(p, q)$ yerine $n \ge p + q$ ile verilen daha zayıf biçimini, $q < p$ iken $w$'nin kendisinin $p - q$ periyodu olduğunu göstererek ispatlayın. (b) $q \ge 2$ ve $p = q + 1$ olsun. $a^{q-1} b \, a^{q-1}$ kelimesinin $p$ ve $q$ periyotları olduğunu, uzunluğunun $p + q - \gcd(p, q) - 1$ olduğunu, ama 1 periyodu olmadığını gösterin. Böylece teoremin sınırı bu çiftler için keskindir.
:::

::: exercise exr:str-lcp-range {level=3}
$\mathrm{lcp}$, $s$ kelimesinin lcp dizisi olsun ve $i < j$ olsun. Şunu gösterin:
$$ \operatorname{lcp}\bigl(s[\mathrm{sa}[i]:], s[\mathrm{sa}[j]:]\bigr) = \min\{\mathrm{lcp}[i + 1], \dots, \mathrm{lcp}[j]\} . $$
$\mathrm{sa}$ ve $\mathrm{lcp}$ verilmişken, $s$ içinde en az $k$ kez geçen en uzun faktörü $O(nk)$ adımda bulmak için bunu kullanın.
:::

::: exercise exr:str-rk-false {level=3}
(a) $a = 0$ ve $b = 1$ harflerini, $q = 11$ asalını ve $m = 3$ değerini alın. baa ve aab kelimelerinin parmak izlerinin aynı olduğu bütün $b$ tabanlarını bulun. Buradan @thm:str-rabin-karp teoremindeki $(m - 1)/q$ sınırına ulaşıldığı sonucunu çıkarın. (b) $q > n m^2$ ise @alg:str-rabin-karp algoritmasının beklenen karşılaştırma sayısının, $k$ geçişlerin sayısı olmak üzere $mk + 1$'den küçük olduğunu gösterin. (c) Monte Carlo biçimi, parmak izi eşleşen her pencereyi bildirir. Çıktısının yanlış olma olasılığını sınırlayın.
:::

::: exercise exr:str-min-rotation {level=3}
Uzunluğu $n$ olan bir $w$ kelimesinin dönmeleri $w[i:] \, w[0:i]$ kelimeleridir. Bunların $ww$ kelimesinin uzunluğu $n$ olan faktörleri olduğunu gösterin. $ww$ kelimesinin sonek dizisiyle, sözlük sırasına göre en küçük dönmeyi $O(n \log n)$ adımda bulun. Booth, önek fonksiyonuna dayanan $O(n)$ adımlık bir yöntem buldu [@booth1980].
:::

::: exercise exr:str-common-substring {level=3}
$x$ ve $y$ kelimeler olsun ve $\#$ ikisinde de bulunmayan bir harf olsun. $x$ ile $y$'nin en uzun ortak faktörünün uzunluğunun, $x\#y$ kelimesinin sonek dizisindeki belirli komşular üzerinden alınan $\max \mathrm{lcp}[i]$ olduğunu gösterin. Bunlar, bir sonekin $x$'te, öbürünün $y$'de başladığı komşulardır. Buradan $O((|x| + |y|) \log(|x| + |y|))$ adımlık bir algoritma çıkarın.
:::

::: exercise exr:str-kmp-paper {level=4 source=knuthmorrispratt1977}
Knuth, Morris ve Pratt [@knuthmorrispratt1977], eşleyicinin metnin tek bir harfinde en çok kaç bağ izleyebileceğini inceler. Onların analizini okuyun ve $f_1 = \text{b}$, $f_2 = \text{a}$ ve $f_k = f_{k-1} f_{k-2}$ ile verilen Fibonacci kelimeleri üzerinde kontrol edin. Sınırı, @thm:str-kmp teoremindeki $2n$ karşılaştırmayla karşılaştırın.
:::

::: exercise exr:str-fine-wilf-paper {level=4 source=fine1965}
Fine ve Wilf [@fine1965], teoremlerini ardışık terimlerden oluşan bir blokta uyuşan iki periyodik dizi için ifade eder. Onların biçiminin ve @thm:str-fine-wilf teoreminin birbirini gerektirdiğini gösterin. Sonra onların gerçek değişkenli fonksiyonlar için verdiği biçimi okuyun ve diziler için olan biçimle karşılaştırın.
:::

::: exercise exr:str-manber-paper {level=4 source=manber1993}
Manber ve Myers [@manber1993], bir sonek dizisinde $O(m + \log n)$ adımda arama yapar. Örüntünün arama aralığının uçlarıyla lcp değerini nasıl kullandıklarını okuyun. Aralığın ortasındaki bir karşılaştırmanın, iki ucun örüntüyle zaten paylaştığı harfleri neden atlayabildiğini açıklayın.
:::

::: exercise exr:str-kasai-paper {level=4 source=kasai2001}
Kasai ve arkadaşları [@kasai2001], sonek ağacında yapraklardan yukarı doğru bir dolaşmayı taklit etmek için lcp dizisini kullanır. Yöntemlerini okuyun ve onu, her $\ell$ uzunluğu için, en az iki kez geçen $\ell$ uzunluğundaki farklı faktörlerin sayısını bulmakta kullanın.
:::

::: exercise exr:str-karp-rabin-paper {level=4 source=karp1987}
Karp ve Rabin [@karp1987] tabanı sabitler ve asalı rastgele seçer. Yanlış eşleşme olasılığı için verdikleri, bir sayının asal bölenlerini sayan sınırı okuyun. Bunu, asalın sabit ve tabanın rastgele olduğu @thm:str-rabin-karp teoremiyle karşılaştırın.
:::

::: exercise exr:str-doubling-compute {level=2 compute=true}
$\{a, b, c, d\}$ üzerinde $10^6$ harflik rastgele bir metnin sonek dizisini üç yolla kurun: `SuffixArray` ile, sonekler üzerinde `sort.Slice` ile ve Go standart kütüphanesindeki `suffixarray.New` ile. Üç yöntemin süresini ölçün ve ikiye katlama turlarını sayın. Aynı işlemi $a^{10^6}$ metniyle tekrarlayın ve değişikliği açıklayın.
:::
