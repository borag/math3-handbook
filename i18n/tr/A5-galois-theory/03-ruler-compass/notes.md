---
title: Notlar
source: content/A5-galois-theory/03-ruler-compass/notes.md
source_hash: "aff16fa9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Üç problem de Yunan kökenlidir. Heath [@heath1921v1, Bölüm VII], hepsi cetvel ve pergelin ötesine geçen eski çözümleri bir araya getirir. Menaikhmos küpün hacmini konik kesitlerle iki katına çıkardı, Arşimet de işaretli bir cetvelle, yani @fig:rcc-neusis ile gösterilen neusis yöntemiyle açıyı üçe böldü. Dinostratos, hareket eden bir doğrunun çizdiği bir eğri olan Hippias'ın kuadratriksiyle daireyi kareleştirdi. Yunanlılar cetvel ve pergelin bunları yapamayacağına inanmış görünüyor, ama bunu ispatlamanın bir yolu yoktu.

İspat cebirden geldi. Gauss [@gauss1801], 1796'da 18 yaşındayken düzgün 17-genin çizilebileceğini gösterdi. Disquisitiones Arithmeticae kitabının son kısmı $x^n - 1 = 0$ denklemini, düşük dereceli denklemlerden oluşan bir zincirle, yani @exr:rcc-gauss içindeki periyotlarla çözer. Gauss, @thm:rcc-polygon-necessary içindeki koşulu ifade etti ve bunun gerekli olduğunu da öne sürdü. İlk ispatı 1837'de Wantzel [@wantzel1837] verdi. Çizilebilir bir sayının, derecesi 2'nin kuvveti olan indirgenemez bir denklemi sağladığını gösterdi. Bundan yola çıkarak küp, açı ve çokgen problemlerini birkaç sayfada sonuçlandırdı.

Daire daha uzun sürdü, çünkü ispatı cebirden fazlasını ister. Lindemann [@lindemann1882], 1882'de Hermite'in $e$ için verdiği ispata dayanarak $\pi$ sayısının aşkın olduğunu ispatladı. Böylece $\sqrt\pi$ cebirsel değildir, dolayısıyla çizilebilir de değildir.

## Buradan nereye

Bölüm 6, @sec:rcc-converse içindeki tam ölçütü ispatlar: bir cebirsel sayı, ancak ve ancak minimal polinomunun parçalanma cisminin derecesi 2'nin bir kuvveti ise çizilebilirdir. İspat, temel teoremi ve mertebesi $2^n$ olan bir grubun indeksi 2 olan alt gruplardan oluşan bir zincire sahip olduğu bilgisini kullanır. Bölüm 7, $\mathbb{Q}(\zeta_n)$ için Galois grubunun mertebesinin $\varphi(n)$ olduğunu gösterir ve böylece çokgenler üzerindeki teoremi tamamlar. Bölüm 8, köklerle çözümü incelemek için karekökleri her dereceden köklerle değiştirir. Bölüm 10 ise $x^4 - x - 1$ polinomunun Galois grubunu hesaplar.

`construct` paketi, çokgenler için Bölüm 7'de geri döner. Mathlib'de [@mathlib2026] çizilebilir sayı diye bir kavram yoktur. Euler fonksiyonu `Nat.totient` adıyla, $2^{2^n} + 1$ sayıları `Nat.fermatNumber` adıyla bulunur. Üç kat açı formülünün adı `Real.cos_three_mul` olur ve kökü olmayan bir kübik polinom, `Polynomial.irreducible_of_degree_le_three_of_not_isRoot` ile indirgenemezdir. Aşkınlık `Transcendental` ile ifade edilir.

## Başka kitaplar

[@dummitfoote2004, Kısım 13.3], küpün hacmini iki katına çıkarmanın ve açıyı üçe bölmenin imkânsızlığını aynı derece sayımıyla ispatlar ve çokgenleri siklotomik cisimler bölümüne bırakır.
