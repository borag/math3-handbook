---
title: "Notlar"
source: content/G5-algebraic-topology/12-lefschetz/notes.md
source_hash: "b03141cf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Brouwer 1911'de, kapalı bir yuvarın kendi içine giden her dönüşümünün bir sabit noktası olduğunu [@brouwer1911], aynı makalede tanımladığı dereceyle ispatladı. O çalışmada sürekli dönüşümlere ayrıca simpleksel dönüşümlerle yaklaştı. Alexander 1915'te, bir kompleksin Betti sayılarının yalnızca uzayına bağlı olduğunu ispatlamak için simpleksel yaklaşımı kullandı [@alexander1915]. Kısım 12.3'ün teoremi, onların yönteminin bugün kitaplarda bulunan biçimidir.

Lefschetz, teoremini 1926'da kapalı ve yönlendirilebilir manifoldlar için ispatladı [@lefschetz1926]. Sabit noktaları, $f$'nin grafiğinin $M \times M$'nin köşegeniyle kesişimleri olarak saydı ve bu kesişim sayısını homoloji üzerindeki izlerle hesapladı. Hopf, @thm:lef-hopf-trace teoreminin iz formülünü 1929'da ispatladı [@hopf1929] ve onunla teoremi, Kısım 12.4'ün yolundan, bütün sonlu çokyüzlülere genişletti. İki yıl önce, kapalı bir manifold üzerindeki bir vektör alanının indekslerinin toplamının Euler karakteristiği olduğunu göstermişti [@hopf1927].

Artin ve Mazur, bir dönüşümün periyodik noktalarının zeta fonksiyonunu 1965'te tanıttı [@artin1965]. Smale 1967'de, onun, Aksiyom A'sını sağlayan difeomorfizmalar için rasyonel olup olmadığını sordu [@smale1967] ve Manning 1971'de rasyonel olduğunu ispatladı [@manning1971]. Simitlerin doğrusal dönüşümleri için Kısım 12.7'nin Lefschetz sayıları zaten rasyonel bir fonksiyon verir.

## Buradan nereye

Sabit nokta indeksi, teoremin yerel biçimidir. Yalıtılmış bir sabit nokta için bir yerel derecedir ve $f$'nin sabit noktaları üzerinden toplamı $L(f)$'dir. Hopf'un vektör alanları üzerine teoremi, @thm:lef-euler teoreminden sonra alıntılanan karşıtın düşündürdüğü gibi, birim dönüşüme yakın bir dönüşümün durumudur. Kapalı bir manifold üzerinde Lefschetz sayısı, grafiğin köşegenle kesişim sayısıdır; bu, Lefschetz'in kendi ispatının bakış açısıdır. Poincaré dualitesi (@thm:pdual-closed) ve kesişim formu (@def:pdual-intersection-form) bunu kesin kılar. Kısım 12.5'in Nielsen sayısı, bir homotopi sınıfındaki en az sabit nokta sayısının teorisinin başlangıcıdır.

Mathlib'de [@mathlib2026] bir sabit nokta `Function.IsFixedPt`, sabit noktaların kümesi `Function.fixedPoints`, periyodik bir nokta ise en küçük periyodu için `Function.minimalPeriod` ile birlikte `Function.IsPeriodicPt`'dir. $2 \times 2$ bir matrisin $\det A = a d - b c$ formülü `Matrix.det_fin_two`'dur ve @exr:lef-lean-cat onu kedi dönüşümü için kullanır. Simpleksel yaklaşım, Lefschetz sayısı ve Brouwer ile Lefschetz'in sabit nokta teoremleri henüz Mathlib'de yoktur.

## Başka kitaplar

Hatcher [@hatcher2002, Kısım 2.C] teoremi, bu bölümün yaptığı gibi, simpleksel yaklaşım ve iz formülüyle ispatlar ve eki, kompakt bir manifoldun sonlu bir simpleksel kompleksin bir retraktı olduğunu gösterir. Brown [@brown1971] sabit nokta indeksini ve Kısım 12.5'in Nielsen sayısını ele alır.
