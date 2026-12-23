---
title: "Notlar"
source: content/T3-analytic-number-theory/07-explicit-formula/notes.md
source_hash: "4fff0e1f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Riemann, asalların sayısı için formülü 1859'da bir ispat taslağıyla ifade etti ve $T$ yüksekliğine kadar olan sıfırların sayısını da ifade etti [@riemann1859]. H. von Mangoldt açık formülleri, bunların arasında $\psi(x)$ için olanı, 1895'te ispatladı [@vonmangoldt1895]. 1905'te $N(T)$ için formülün $O(\log T)$ hatasıyla ispatını verdi [@vonmangoldt1905]. Jensen formülüyle yapılan kısa ispat R. Backlund'u izler [@backlund1918]. O. Perron formülünü genel Dirichlet serileri için 1908'de ispatladı [@perron1908].

Ch.-J. de la Vallée Poussin $\sqrt{\log x}$'li hata terimini 1899'da ispatladı [@vallee1899]. H. von Koch 1901'de Riemann hipotezinin ne verdiğini gösterdi [@vonkoch1901], L. Schoenfeld ise 1976'da iyi sabitler buldu [@schoenfeld1976]. J. E. Littlewood 1914'te $\pi(x) - \operatorname{li}(x)$'in işaretini sonsuz kez değiştirdiğini ispatladı [@littlewood1914].

## Buradan nereye

Bölüm 8, @thm:anxf-explicit-l teoremini bir istisnai sıfırla kullanır. Bölüm 11, hatanın neredeyse $\sqrt x$'e kadar olan modüller üzerinden ortalama olarak küçük olduğunu hipotezsiz ispatlar. Bölüm 12, $x$'i kısa bir aralıkta alır; orada $\beta_\rho$'su büyük olan sıfırların sayısı belirleyicidir.

@thm:anxf-smooth, asal kuvvetleri üzerinden bir toplamı sıfırlar üzerinden bir toplamla eşler. Bu, $\mathbb{Z}$ üzerinden bir toplamı dual grup üzerinden bir toplamla eşleyen Poisson formülüne benzer. A. P. Guinand [@guinand1948] ve A. Weil [@weil1952b] açık formülü bu biçime soktu. N8 cildi Fourier analizinin dualitesini geliştirir, T18 ise onunla $\zeta(s)$'nin sıfırlarının korelasyonunu inceler.

## Başka kitaplar

[@davenport2000, Bölüm 15-19], $q$'ya bağlı olmayan sabitlerle yapılan ispatlara örnek alınmıştır. [@montgomeryvaughan2007, Bölüm 5, 12, 13 ve 15] Perron formülünün daha çok biçimini, pürüzsüz formülü ve salınım üzerine teoremleri içerir. [@ingham1932, Bölüm 4 ve 5] Littlewood teoremini ispatlar. [@titchmarsh1986, Bölüm 9] $N(T)$ ve $S(T)$ üzerine daha çok şey içerir. [@edwards1974] Riemann'ı ve von Mangoldt'u yakından izler.

Mathlib'de [@mathlib2026] sıfırların kümesi `riemannZetaZeros` olarak, `IsCompact.inter_riemannZetaZeros_finite` teoremi ve $\frac{\zeta'}{\zeta}$'nın fonksiyonel denklemi `logDeriv_riemannZeta_one_sub` olarak vardır. Orada ne Perron formülünü ne sıfırların sayımını ne de açık formülü bulduk. Bu bölüm için bir Lean modülü `Math3/T3/Ch07ExplicitFormula.lean` olurdu.
