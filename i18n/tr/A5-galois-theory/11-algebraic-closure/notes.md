---
title: Notlar
source: content/A5-galois-theory/11-algebraic-closure/notes.md
source_hash: "d3343b41"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Liouville [@liouville1844], 1844 tarihli iki notta ilk aşkın sayıları verdi. Derecesi $d$ olan bir cebirsel sayıya $c/q^d$ değerinden daha çok yaklaşılamayacağını ispatladı ve bu tür her sınırı aşan $\sum 10^{-k!}$ gibi sayılar kurdu. Örnekleri hem sürekli kesirler hem de seriler olarak verdi. 1851'de, bugün Liouville sabiti denen ondalık serinin bulunduğu daha uzun bir makale yayımladı.

Cantor [@cantor1874], 1874'te gerçek cebirsel sayıların sayılabilir olduğunu, gerçek sayıların ise sayılabilir olmadığını ispatladı. Yüksekliğe göre yaptığı sıralama @exr:aclo-cantor-1874 alıştırmasıdır. Demek ki, hiçbirinin adı verilmeden, aşkın sayıların var olduğu ve hemen her gerçek sayının aşkın olduğu görülür. @fig:aclo-diagonal ile gösterilen köşegen yöntemi daha sonra, 1891'de geldi.

Hermite [@hermite1873], 1873'te ortak paydalı $e^x, e^{2x}, \dots$ rasyonel yaklaşımlarıyla $e$'nin aşkın olduğunu ispatladı. Lindemann [@lindemann1882], 1882'de yöntemi genişleterek her cebirsel $\alpha \neq 0$ için $e^\alpha$'nın aşkın olduğunu ispatladı. $e^{i\pi} = -1$ olduğundan bu, $\pi$'nin aşkın olduğunu ve cetvel ve pergelle çemberin kareye dönüştürülemeyeceğini gösterdi. Nesterenko 1996'da $\pi$ ile $e^\pi$'nin cebirsel bağımsız olduğunu ispatladı. $e$ ile $\pi$'nin cebirsel bağımsız olup olmadığı hâlâ açıktır.

Steinitz [@steinitz1910], 1910'da cisimlerin soyut teorisini kurdu. Her cismin, izomorfizmaya kadar tek olan bir cebirsel kapanışı olduğunu ispatladı ve aşkınlık tabanlarını ile derecelerini tanımladı. Cebirsel kapalı cisimleri karakteristiğe ve aşkınlık derecesine göre sınıflandırdı (@prop:aclo-closed-isomorphic). İyi sıralama teoremini kullandı. Her polinom için bir değişken alan @thm:aclo-existence ispatı Artin'e aittir ve [@lang2002, Kısım V.2] içinde yer alır.

Lüroth [@luroth1876], teoremini 1876'da $\mathbb{C}(t)$'nin alt cisimleri için ispatladı. Steinitz bunu her $K$ cismine genişletti. Castelnuovo 1894'te $\mathbb{C}$ üzerinde ünirasyonel bir yüzeyin rasyonel olduğunu ispatladı. Üç boyutta benzer önerme geçerli değildir; birkaç yazar bunu 1970'lerin başında gösterdi.

## Buradan nereye

Bölüm 12, sonsuz cebirsel genişlemeler için Galois teorisini kurar. $\operatorname{Gal}(\overline{\mathbb{F}}_p/\mathbb{F}_p)$ ve $\operatorname{Gal}(\overline{\mathbb{Q}}/\mathbb{Q})$ grupları, Krull topolojisiyle birer profinit gruptur ve kapalı alt gruplar ara cisimlere karşılık gelir. Birincisi, Kısım 2'deki Frobenius dönüşümü tarafından topolojik olarak üretilir. İkincisinin sayılamaz çoklukta elemanı vardır (@exr:aclo-galois-qbar) ve hâlâ tam olarak anlaşılmış değildir.

Aşkınlık derecesi, cebirsel geometrinin boyutudur. $K$ üzerinde bir $V$ varyetesinin boyutu $\operatorname{trdeg}_K K(V)$ ile, yani fonksiyon cisminin derecesiyle verilir. Eğri, boyutu 1 olan bir varyetedir ve Lüroth teoremi, doğru tarafından örtülen bir eğrinin kendisinin bir doğru olduğunu söyler. Bir eliptik eğrinin fonksiyon cisminin aşkınlık derecesi 1'dir ama bu cisim saf aşkın değildir. T4 konuyu buradan sürdürür.

Cebirsel sayılar $\overline{\mathbb{Q}}$ ve onların sonlu alt cisimlerindeki tam sayılar halkaları, cebirsel sayılar teorisinin konusudur. Diofant yaklaşımı Liouville sınırını keskinleştirir. Roth 1955'te, her cebirsel irrasyonel $\alpha$ ve her $\varepsilon > 0$ için $|\alpha - p/q| < 1/q^{2 + \varepsilon}$ eşitsizliğinin yalnızca sonlu sayıda $p/q$ çözümü olduğunu ispatladı.

`transcend` paketi gerçek cebirsel sayıları yüksekliğe göre sıralar, Liouville sayısının kısmi toplamlarını hesaplar ve aşkınlık derecelerini Jacobi rankı ile bulur. Mathlib'de [@mathlib2026], `IsAlgClosed` @def:aclo-closed tanımıdır ve `AlgebraicClosure K`, @thm:aclo-existence içindeki inşadır. `IsAlgClosure.equiv` tekliği, `IsAlgClosed.lift` ise @thm:aclo-uniqueness içindeki gömmelerin genişletilmesini verir. `Algebraic.countable`, @prop:aclo-countable önermesidir. `Liouville x` yüklemi @def:aclo-liouville tanımıdır ve `Liouville.transcendental`, @cor:aclo-liouville-transcendental sonucudur. `liouvilleNumber m`, $\sum_{i \geq 0} m^{-i!}$ sayısıdır ve `liouville_liouvilleNumber` bunun bir Liouville sayısı olduğunu ispatlar. `AlgebraicIndependent` @def:aclo-independent tanımıdır. `IsTranscendenceBasis` ve `exists_isTranscendenceBasis`, @def:aclo-basis tanımı ile @thm:aclo-degree-invariant teoreminin varlık kısmıdır. `Algebra.trdeg` aşkınlık derecesidir. @prop:aclo-closed-isomorphic sınıflandırması `IsAlgClosed.equivOfTranscendenceBasis` ile verilir ve `IsAlgClosed.ringEquiv_of_equiv_of_char_eq`, aynı kardinalite ve karakteristikteki sayılamaz cisimler için bunun sonucudur.

## Başka kitaplar

[@lang2002, Bölüm V ve VIII], cebirsel kapanışların varlığını ve tekliğini Artin'in inşasıyla ispatlar, sonra aşkınlık tabanlarını ve aşkınlık derecesini işler. [@dummitfoote2004, Kısım 13.4 ve 14.9], ana örnek olarak $\mathbb{C}$'yi alarak cebirsel kapanışı, aşkınlık tabanlarını ve aşkınlık derecesini ele alır. İkisi de Liouville teoremini ispatlamaz. Aşkın sayılar için Hardy ve Wright'ın Introduction to the Theory of Numbers kitabı, Bölüm XI'de Liouville teoremini ve $e$ ile $\pi$'nin aşkın olduğunu ispatlar.
