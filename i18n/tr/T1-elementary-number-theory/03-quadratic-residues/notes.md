---
title: Notlar
source: content/T1-elementary-number-theory/03-quadratic-residues/notes.md
source_hash: "19b53689"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Fermat, $x^2 + 1$ ve $x^2 - 2$ biçimindeki sayıları hangi küçük asalların böldüğünü biliyordu. Euler ise hangi asalların $x^2 - a$ ifadesini böldüğü sorusu üzerinde uzun yıllar çalıştı. @thm:qres-euler-criterion içindeki ölçütü 1740'larda buldu ve 1755'te yazılıp 1761'de basılan bir makalede ispatladı [@euler1761]. Aynı çalışmada, @thm:ord-power-residue teoreminin konusu olan daha yüksek kuvvetlerin kalanlarını da inceledi.

Adrien-Marie Legendre, $\left(\frac{a}{p}\right)$ sembolünü 1798 tarihli *Essai sur la théorie des nombres* adlı kitabında tanıttı [@legendre1798]. Bu sembolle karesel karşılıklılığı, Bölüm 4'te ispatlanan biçimde ifade etti ama ispatında boşluklar vardı. Gauss, 1801 tarihli *Disquisitiones Arithmeticae* kitabının dördüncü kısmını karesel kalanlara ayırdı [@gauss1801]. $-1$, $\pm 2$, $\pm 3$, $\pm 5$ ve $\pm 7$ durumlarını tek tek buldu, sonra karşılıklılığın ilk tam ispatını verdi. @thm:qres-gauss-lemma içindeki lemma, 1808'de yayımlanan üçüncü ispatından gelir.

Alberto Tonelli karekök algoritmasını 1891'de yayımladı [@tonelli1891], Michele Cipolla ise kendi yöntemini 1903'te verdi. Daniel Shanks, @alg:qres-sqrt içindeki yöntemi yeniden buldu ve 1973'te anlattı [@shanks1973]. Bu yöntem o zamandan beri asal modüller için standart yöntemdir.

En küçük kalan olmayanın da kendine ait uzun bir tarihi vardır. Ivan Vinogradov 1919'da, her $c > 1/(2\sqrt{e})$ için ve yeterince büyük $p$ için $n_p < p^{c}$ olduğunu ispatladı. David Burgess 1957'de, kısa aralıklardaki Legendre sembolü toplamları için yeni bir sınırla, üssü $1/(4\sqrt{e})$'ye düşürdü [@burgess1957]. Eric Bach 1990'da, genelleştirilmiş Riemann hipotezi altında $n_p < 2 (\ln p)^2$ sınırını ispatladı [@bach1990]. Bu sınırla Tonelli-Shanks algoritması, bu hipotez altında deterministik olur.

## Buradan nereye

Bölüm 4, $\left(\frac{q}{p}\right)$ değerini $\left(\frac{p}{q}\right)$ değerinden hesaplatan karesel karşılıklılığı ispatlar ve sembolü Jacobi sembolü olarak tek sayı olan modüllere genişletir. Bölüm 6, $p \equiv 1 \pmod 4$ asalı modülünde, @sec:qres-minus-one-two kısmındaki gibi bulunan bir $-1$ karekökünden başlar ve $p$'yi iki karenin toplamı olarak yazar. Bölüm 11, Euler ölçütünü asallar için Solovay-Strassen testine dönüştürür. Bu cildin dışında, @sec:qres-sums kısmındaki sayımlar, sonlu cisimler üzerindeki eğrilerin noktalarını saymanın ilk durumlarıdır; bu, T2'nin bir konusudur.

## Başka kitaplar

[@irelandrosen1990, Bölüm 5] kalanları, Gauss lemmasını ve karşılıklılığı daha çok cebir kullanarak birkaç sayfada işler. [@nivenzuckerman1991, Kısım 3.1] bu bölümün konularını $2^k$ modülündeki denklikler dahil birçok alıştırmayla sunar.
