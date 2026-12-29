---
title: Notlar
source: content/N23-special-functions-asymptotics-approximation/13-jackson-and-bernstein/notes.md
source_hash: "4bf368cd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

1912'de Bernstein, Weierstrass teoreminin $B_n f$ polinomlarıyla ve olasılıktan gelen bir akıl yürütmeyle kısa ispatını verdi [@bernstein1912]. Aynı yıl Jackson, trigonometrik toplamlarla ve polinomlarla yaklaşım için sınırlarını yayımladı [@jackson1912]. Bernstein'ın $|x|$ üzerine uzun makalesi 1914'te çıktı [@bernstein1914b]. $n E_n(|x|)$'in bir limiti olduğunun ispatı oradadır.

Marcel Riesz türev için formülünü 1914'te buldu ve ondan polinomlar için birkaç eşitsizlik çıkardı [@rieszm1914]. V. A. Markov'un yüksek mertebeli türevler üzerine makalesi 1916'da Almanca bir çeviriyle yayımlandı [@markoff1916]. 1 üssü için olan sınıf adını, onu 1945'te pürüzsüz fonksiyonlar üzerine bir makalede inceleyen Zygmund'dan alır [@zygmund1945].

Varga ve Carpenter, $\frac{1}{2\sqrt\pi}$ hakkındaki soruyu 1985'te iki taraftan ispatlanmış sınırlarla çözdü [@vargacarpenter1985]. Hesaplanan $n E_n(|x|)$ sayıları böyle bir şeyi tek başlarına ispatlamaz. O kadar yavaş büyürler ki $n = 104$'te hâlâ $0.28016$'nın altındadırlar.

## Buradan nereye

Bu bölümde üç pozitif çekirdek ortaya çıkar: Bernstein polinomları, Fejér çekirdeği ve Jackson çekirdeği. Her birinde hızı, Bölüm 10'daki çekirdeklerde olduğu gibi, $|t|$'nin ya da $t^2$'nin çekirdekle ortalaması verir.

Bloklar yöntemi bu bölümden çok daha ileri gider. Frekansları $2^k$ yakınında olan parçaların toplamları birçok pürüzsüz fonksiyon uzayını betimler ve N13, Littlewood ve Paley teorisini onların üzerine kurar. Hatalar $L^p$ içinde ölçülür ve ağırlıklarla toplanırsa Besov uzayları elde edilir. Rasyonel fonksiyonlar için hız N39'a aittir. @thm:chba-newman teoreminin gösterdiği gibi, orada $|x|$ artık yavaş bir fonksiyon değildir.

Spline'ların, yani polinom parçalarından oluşan fonksiyonların da doğrudan ve ters teoremleri vardır. Derecenin yerini parçaların sayısı alır. Bu, sonlu elemanlarla sayısal yöntemlerin temelidir.

## Başka kitaplar

DeVore ve Lorentz [@devorelorentz1993], bu bölümün konuları için standart kaynaktır. En iyi sabitleri, Timan teoremini, doygunluğu ve spline'ları içerir. Cheney [@cheney1966], Jackson teoremlerini bir ders kitabı üslubuyla ispatlar. Holomorf fonksiyonlar için ve bir bilgisayarda görülebilen hızlar için Trefethen'i [@trefethen2019, Bölüm 7 ve 8] okuyun.

Mathlib'de [@mathlib2026] Bernstein polinomlarının düzgün yakınsaması (`bernsteinApproximation_uniform`), Weierstrass teoremi (`exists_polynomial_near_of_continuousOn`) ve bir polinomun $(-1, 1)$ dışındaki noktalarda türevleri için sınırlar (`Polynomial.Chebyshev.eval_iterate_derivative_le_of_forall_abs_le_one`) vardır. Süreklilik modülü, yaklaşım hızı ve ters teorem bulamadık.
