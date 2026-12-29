---
title: Notlar
source: content/N23-special-functions-asymptotics-approximation/05-asymptotic-expansions/notes.md
source_hash: "2b1668af"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Iraksak seriler, bir teorileri olmadan çok önce hesap araçlarıydı. En iyi örnek Stirling serisidir (@sec:eums-divergence) ve Euler, $1 - x + 2! \, x^2 - 3! \, x^3 + \cdots$ serisine bir değer verdi (@sec:smby-borel).

@sec:asxp-definition kısmındaki tanımı Henri Poincaré 1886'da, doğrusal diferansiyel denklemler üzerine bir makalede verdi [@poincare1886]. Sonsuzdaki biçimsel serilerin, ıraksamalarına karşın, yine de çözümleri temsil ettiğini gösterdi. George Neville Watson 1911'de, ıraksak serilerin tutarlı bir teorisinin bu makaleyle başladığını ve Borel'in toplanabilme teorisinin on yıl sonra geldiğini yazdı [@watson1912]. Watson'ın kendi 1911 makalesi, bir fonksiyonun asimptotik serisi tarafından ne zaman belirlendiğini sorar. @exr:asxp-watson-unique o makalenin teoremlerinden biridir. Watson'ın adını taşıyan lemma, parabolik silindir fonksiyonları üzerine 1918 tarihli bir makalededir [@watson1918].

Émile Borel 1895 tarihli tezinde, pürüzsüz bir fonksiyonun bir noktadaki türevlerinin herhangi bir sayı dizisi olabileceğini ispatladı [@borel1895]. Sonsuz bir doğrusal denklem sistemi kullandı. 1916'da Joseph Ritt bir sektörde holomorf olan bir fonksiyon aradı. Soru Edward Kasner'dan gelmişti. Ritt'in çarpanları $1 - e^{-1/(b z^2)}$'dir ve gerçek eksenin çevresindeki sektör, bu karenin izin verdiği kadar geniştir [@ritt1916]. @thm:asxp-borel-ritt içindeki çarpanlarda küpkök vardır, bu yüzden yarıklı düzlemde işe yararlar.

George Gabriel Stokes, sabitlerin sıçramasıyla, gökkuşağının yakınındaki ışığı betimleyen Airy integralini hesaplarken karşılaştı [@stokes1883]. 0'ın bir yanı için olan seri ile öteki yanı için olan seri birbirine uymuyordu. 19 Mart 1857'de, sonradan evlendiği Mary Robinson'a, sabahın üçüne kadar uyumadığını ve sonunda konuyu çözdüğünü yazdı. O yılın makalesinde, sürekli bir fonksiyonun analitik formülünün süreksiz olabileceğini söyler [@stokes1857]. Değişimin, serinin bütün terimlerinin aynı işaretli olduğu yerde gerçekleştiğini de gördü. 1902'ye kadar bu konuya döndü. O zaman daha küçük terimin “sanki bir sisin içine girdiğini, bir süre gözden kaybolduğunu ve katsayısı değişmiş olarak çıktığını” yazdı. Michael Berry bu hikâyeyi anlatır ve kendisi de sisin içine baktı [@berry1988]. En iyi kısmi toplamı çıkarırsanız, küçük üstel fonksiyonun katsayısı sıçramaz. Stokes doğrusunun çevresindeki dar bir sektörde pürüzsüz olarak değişir ve bu değişimin biçimi hata fonksiyonudur [@berry1989].

## Buradan nereye

Bölüm 6, eyer noktası olan integrallerin açılımlarını bulur. Orada Watson lemması son adımdır. Bölüm, bu yöntemle Airy fonksiyonlarını 0'ın iki yanında hesaplar. Bölüm 9'da ilmek integrali ve $w'' = qw$ denklemi, Bessel fonksiyonlarının davranışını verir. Bölüm 10, ters Laplace dönüşümü için @thm:asxp-loop teoremini kullanır.

Bir açılımın katsayıları en iyi terimden sonra da kullanılabilir. Borel'in @sec:smby-borel kısmındaki yöntemi, ıraksak serisinden $S(x)$'i bütün basamaklarıyla elde eder. @exr:asxp-watson-unique, böyle bir fonksiyonun ne zaman tek doğal fonksiyon olduğunu söyler. Fizikte, küçük bir bağlaşım sabitine göre yazılan birçok serinin terimleri $n!$ gibi büyür ve Watson'ın teoremi onlar için iyileştirildi [@sokal1980].

## Başka kitaplar

[@olver1974] bu konunun temel kitabıdır. Bu kitapta Bölüm 1, 3 ve 4 tanımları, Watson lemmasını ve ilmek integrallerini içerir. Aynı kitapta Bölüm 7, @sec:asxp-ode kısmındaki diferansiyel denklemleri, hatalar için sınırlarla ele alır. [@debruijn1958], yineleme yöntemini birçok örnekle öğreten küçük bir kitaptır ve okuması keyiflidir. [@wong2001, Bölüm 1] açılımların teorisini içerir, sonraki bölümler ise integralleri ele alır. Bu bölümün özel fonksiyonlar için formülleri [@olver2026] içindedir. Lambert fonksiyonu için bkz. [@corless1996].

Mathlib'de [@mathlib2026] mertebe sembolleri `Asymptotics.IsBigO` ve `Asymptotics.IsLittleO`'dur ve iki fonksiyon için $f \sim g$ bağıntısı `Asymptotics.IsEquivalent`'tır. Mathlib'de asimptotik ölçek ya da açılım tanımı, Watson lemması ve Borel-Ritt teoremi yoktur. @exr:asxp-lean alıştırmasının çözümü, $\frac1x$'in kuvvetleri için katsayıların tekliğini ispatlar.
