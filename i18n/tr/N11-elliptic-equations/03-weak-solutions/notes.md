---
title: "Notlar"
source: content/N11-elliptic-equations/03-weak-solutions/notes.md
source_hash: "4564f991"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hilbert, 1900 dolaylarında Dirichlet ilkesini, minimumlaştırıcı diziler üzerine uzun akıl yürütmelerle kurtardı [@hilbert1900; @hilbert1904b]. Uzay değişince ispatlar kısaldı. Zayıf türevleri olan fonksiyonların tam bir uzayında minimum, Hilbert uzayları üzerine bir teorem gereğince vardır ve pürüzsüzlük sorusu ayrı bir soru olur.

Enerjisi olmayan denklemler için yeni bir araç gerekiyordu. Gårding 1953'te, mertebesi herhangi bir çift sayı olan bir eliptik operatörün formunun $\lVert u \rVert^2$'nin bir katı farkıyla koersif olduğunu ispatladı [@garding1953]. Diverjans biçiminde $2$ mertebesi için bu, kısa olan @lem:ewk-energy lemmasıdır. Daha yüksek mertebeler için ispat, Fourier dönüşümünü ve sürekli başkatsayıları kullanır. Bir yıl sonra Lax ve Milgram teoremlerini parabolik denklemler üzerine bir makalede ispatladılar [@laxmilgram1954]. Bu teorem, Riesz ve Fréchet'nin teoremini simetrik olmayan formlara genişletir.

Kirchhoff, bir levhanın serbest kenarındaki doğru koşulları 1850'de buldu [@kirchhoff1850]. Onları enerjiden, doğal sınır koşulları olarak aldı. Ondan önce koşulların sayısı tartışmalıydı.

Courant 1943'te, varyasyon problemleri üzerine bir konferansın son sayfalarında, üçgenler üzerinde doğrusal olan fonksiyonlarla hesap yapmayı önerdi [@courant1943]. Örneği, içi boş bir milin burulmasıydı. Mühendisler yöntemi 1950'lerde uçak yapıları için yeniden buldular ve Clough 1960'ta ona sonlu elemanlar yöntemi adını verdi [@clough1960]. @thm:ewk-fem teoreminin 1. maddesindeki kestirim Céa'ya aittir [@cea1964].

## Buradan nereye

Varlık burada tamamlanmıştır ve cildin geri kalanı çözümler hakkındadır. Bölüm 4, $A$ Lipschitz ve $f \in L^2$ ise $u \in H^2$ olduğunu gösterir. Bölüm 5 maksimum ilkelerini ve onlarla $c \ge 0$ ve herhangi bir sınırlı $b$ için tekliği ispatlar. Bölüm 8, @cor:ewk-spectrum sonucunun istisna olan sayılarını inceler. Bölüm 9, sınırlı ölçülebilir katsayılı zayıf çözümlerin Hölder sürekli olduğunu gösterir. Orada @prop:ewk-stability, pürüzsüz katsayılardan ölçülebilir olanlara geçmek için kullanılır.

Sonlu elemanlar, sayısal matematik ciltlerinde geri gelir. @prop:ewk-harmonic-mean önermesindeki ince katmanlar limiti, homojenleştirmenin, yani ince yapılı malzemeler teorisinin ilk durumudur.

## Başka kitaplar

[@evans2010, Kısım 6.1 ve 6.2] enerji kestirimlerini, Lax-Milgram teoremini ve Fredholm alternatifini neredeyse aynı sırada içerir. [@gilbargtrudinger2001, Kısım 8.1 ve 8.2] birinci mertebeden daha çok terime izin verir ve tekliği zayıf çözümler için bir maksimum ilkesiyle ispatlar. [@brezis2011, Kısım 8.4 ve 9.5], önce bir değişkende, birçok sınır koşulu örneği verir.

Mathlib'de Lax-Milgram teoremi `IsCoercive.continuousLinearEquivOfBilin` olarak vardır [@mathlib2026]. Bu satırlar yazılırken orada açık kümeler üzerinde zayıf çözümler bulamadık, çünkü $H_0^1(U)$ uzayı eksiktir. Koersif bir formdan teklik gibi soyut adımlar şimdiden ifade edilebilir ve ispatlanabilir; @exr:ewk-lean-energy alıştırmasının çözümü bunu yapar.
