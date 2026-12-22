---
title: Notlar
source: content/G3-curves-and-surfaces/11-minimal-surfaces/notes.md
source_hash: "9152f9ab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Lagrange, verilen bir sınırı olan en küçük alanlı yüzey problemini 1760'ta, yeni varyasyon yönteminin bir örneği olarak ortaya koydu. Grafikler için minimal yüzey denklemini türetti [@lagrange1760] (@exr:msf-lagrange-source). Çözüm olarak yalnızca düzlemleri buldu. Meusnier 1785'te katenoidi ve helikoidi buldu ve koşulun, iki asli eğrilik yarıçapının eşit ve zıt işaretli olması anlamına geldiğini gördü [@meusnier1785] (@exr:msf-meusnier-source). Scherk, yüzeyini 1835'te @sec:msf-examples kısmındaki değişkenlere ayırma yöntemiyle buldu [@scherk1835]. Catalan 1842'de, helikoidin düzlemden başka tek regle minimal yüzey olduğunu ispatladı [@catalan1842].

Enneper 1864'te, Weierstrass 1866'da, karmaşık fonksiyonlardan bütün minimal yüzeyleri veren @sec:msf-weierstrass kısmındaki formülleri buldu [@enneper1864; @weierstrass1866]. Bir fizikçi olan Plateau, sabun zarlarını uzun yıllar inceledi ve onların biçimlerinin yasalarını 1873 tarihli kitabında belirtti [@plateau1873]. Bernstein kendi teoremini 1915'te ispatladı [@bernstein1915]. Radó ve Douglas, Plateau problemini 1930 ve 1931'de bütün eğriler için çözdü [@rado1930; @douglas1931]. Douglas, bu çalışması için 1936'da ilk iki Fields Madalyası'ndan birini aldı (@exr:msf-douglas-source).

Osserman'ın 1964 tarihli makalesi, tam minimal yüzeylerin global teorisini başlattı [@osserman1964]. Bombieri, De Giorgi ve Giusti 1969'da, Bernstein teoreminin $n \ge 8$ için $\mathbb{R}^n$ üzerindeki grafiklerde geçerli olmadığını gösterdi [@bombieri1969]. Jorge ve Meeks 1983'te, toplam eğrilik için topoloji cinsinden yazılan formülü buldu [@jorge1983]. Costa 1984'te, katenoitten sonra sonlu toplam eğrilikli ilk yeni gömülü örneği buldu [@costa1984]. Hoffman ve Meeks, bilgisayar resimlerinin yardımıyla onun gömülü olduğunu ispatladı [@hoffman1985] (@exr:msf-costa-source).

## Buradan nereye

Varyasyonlar hesabı cildi, alanın ikinci varyasyonunu hesaplar ve kararlı minimal yüzeyleri inceler. İki halka arasındaki katenoit bunların ilk örneğidir. Aynı cilt Plateau probleminin varlık kısmını da ispatlar. Karmaşık analiz cildi, Weierstrass-Enneper formüllerini holomorf ve meromorf verilerle verir. Bu verilerde $g$ kutuplara sahip olabilir ve yüzeyler kulplara ve uçlara sahip olabilir. Geometrik akışlar cildi, bir yüzeyi normali boyunca $H$ hızıyla hareket ettiren ortalama eğrilik akışını inceler. @eq:msf-first-variation gereğince bu akış alanı olabildiğince hızlı azaltır ve minimal yüzeyler onun durağan noktalarıdır. Daha yüksek boyutlarda, Riemann manifoldlarının minimal altmanifoldları hacmin kritik noktalarıdır ve pozitif kütle teoreminin ve Willmore sanısının ispatlarında yer alırlar.

## Başka kitaplar

[@docarmo2016, Kısım 3-5], minimal yüzeyleri izotermal koordinatlarda ele alır ve katenoit, helikoit, Enneper yüzeyi ve Scherk yüzeyini işler. Alıştırmaları arasında Weierstrass-Enneper formülleri ve ilişkili aile vardır. [@pressley2010, Bölüm 12], alanın birinci varyasyonunu, harmonik koordinatlar üzerine teoremi ve Gauss dönüşümünün konformluğunu ispatlar ve resimli birçok örnek verir. Mathlib'de iç çarpım uzayları üzerindeki harmonik fonksiyonlar `InnerProductSpace.HarmonicOnNhd` olarak, hiperbolik fonksiyonlar ise `Real.cosh_sq_sub_sinh_sq` ile bulunur [@mathlib2026]. Bir yüzeyin ortalama eğriliği Mathlib'de yoktur.
