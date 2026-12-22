---
title: "Notlar"
source: content/G7-algebraic-varieties/08-divisors-riemann-roch/notes.md
source_hash: "73452743"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Riemann 1857'de, bir yüzey üzerinde verilen noktalarda en çok basit kutupları olan kaç fonksiyon bulunduğunu sordu ve bir alt sınır buldu [@riemann1857]. Öğrencisi Roch 1865'te bu sayıyı belirledi [@roch1865]. İkisi de $\mathbb{C}$ üzerindeki yüzeylerde integrallerle çalıştı. Brill ve Noether 1874'te teoriyi, başka eğrilerin bir düzlem eğrisi üzerinde kestiği nokta gruplarıyla ele aldı [@brillnoether1874]. @exr:cdiv-clifford alıştırmasındaki, özel bölenler için olan sınır Clifford'a dayanır [@clifford1878b].

Dedekind ve Weber 1882'de teoriyi, yüzeyler olmadan, fonksiyonların cisminden, onun tam elemanlarının halkalarının idealleriyle kurdu [@dedekindweber1882]. Kısım 8.2, onların, bir eğrinin noktalarının cisminde yeniden bulunabileceği fikrini izler. Hurwitz 1891'de kürenin verilen dal noktalarına sahip örtülerini inceledi [@hurwitz1891a]. Weil, Riemann-Roch teoreminin cebirsel bir ispatını 1938'de Hasse'ye bir mektupta yayımladı [@weil1938]. Kısım 8.6'daki, repartisyonlar üzerindeki doğrusal formlar ve bunların fonksiyonların cismi üzerindeki boyutunun $1$ olduğunun ispatı bu çizgiye aittir. Tate 1968'de rezidüyü bir komütatörün iziyle tanımladı. Onun rezidü teoremi ispatı her karakteristikte işler [@tate1968] ve bu ispatı @exr:cdiv-tate alıştırmasında siz verirsiniz.

## Buradan nereye

Bölüm 9 tekil bir düzlem eğrisinin cinsini bulur. @prop:cdiv-plane-differentials içindeki, eğri üzerindeki diferansiyelleri, onun pürüzsüz modeli üzerindekilerle karşılaştırır. Bölüm 12 bölen sınıflarını doğru demetleriyle betimler ve tam bir pürüzsüz eğrinin projektif olduğunu gösterir. Cilt T4 cinsi $1$ olan eğrileri ve noktaları üzerindeki, @exr:cdiv-cubic-classes alıştırmasının sınıf grubunda bulduğu grubu inceler. Herhangi bir cinsteki bir eğri için $\operatorname{Cl}^0(C)$ grubu bir projektif varyetenin, eğrinin Jacobi varyetesinin, noktalarının grubudur. Cilt T10, üzerinde grup işlemi olan böyle varyeteler hakkındadır.

Şemaların dilinde $L(D)$, bir $\mathcal{O}(D)$ doğru demetinin global kesitlerinin uzayıdır. $\mathcal{R}/(\mathcal{R}(D) + k(C))$ uzayı onun birinci kohomoloji grubudur ve @eq:cdiv-serre-duality, bir eğri için Serre'in dualite teoremidir.

Mathlib'de [@mathlib2026] bir ayrık değerleme halkasının bir elemanının mertebesi `IsDiscreteValuationRing.addVal`'dır ve `IsIntegralClosure.finite`, ayrılabilir bir genişlemedeki bir tam kapanışın sonlu olduğunu söyler. @thm:cdiv-degree teoreminin denkleminin orada, sonlu düz cebirler için `Ideal.sum_ramification_inertia_eq_finrank` adlı bir akrabası vardır. Eğriler için bir Riemann-Roch teoremini orada bulamadık.

## Başka kitaplar

Fulton, cebirsel kapalı bir cisim üzerindeki düzlem eğrilerini Riemann-Roch teoremine kadar ele alır [@fulton1969]. Shafarevich teoremi, üçüncü baskının Bölüm 3, Kısım 7'sinde, rezidülerle ve bir dualite teoremiyle ispatlar [@shafarevich2013]. Serre'de, Bölüm II'de, repartisyonlarla yapılan ispat vardır ve orada rezidü formülünü de ispatlar [@serre1959]. Stichtenoth baştan başlayarak fonksiyonların cismiyle çalışır. Onun Bölüm 1'inde, adellerle yapılan ispat vardır; adel, repartisyon için başka bir sözcüktür [@stichtenoth2009]. Hartshorne teoremi, Bölüm IV, Kısım 1'de, demetler için dualite teoreminden çıkarır [@hartshorne1977].
