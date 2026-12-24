---
title: Notlar
source: content/G9-differential-topology/04-oriented-intersection/notes.md
source_hash: "11538a92"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Poincaré 1885'te, cinsi $p$ olan kapalı bir yüzey üzerindeki bir yön alanının tekil noktalarını saydı. Düğümlerin ve odakların sayısından eyerlerin sayısı çıkarılınca $2 - 2p$ elde edilir [@poincare1885]. Bizim sözlerimizle bunlar $1$ ve $-1$ indisleridir. Brouwer, herhangi bir boyuttaki manifoldlar arasındaki bir dönüşümün derecesini tanımladı [@brouwer1911]. Hopf bunu, *Mathematische Annalen* dergisinin aynı cildinde art arda duran iki makalede kullandı. Birincisi, kapalı ve yönlendirilmiş bir manifolddan küreye giden dönüşümleri dereceyle sınıflandırır [@hopf1927c]. İkincisi, vektör alanları üzerine teoremi her boyutta ispatlar [@hopf1927]. Lefschetz 1926'da çevrimlerin kesişimlerini ve bu yolla bir dönüşümün sabit noktalarını saydı [@lefschetz1926].

@eq:oint-gauss integrali bunların hepsinden daha eskidir. Gauss onu 22 Ocak 1833 tarihli bir nota yazdı. Not, ölümünden sonra, toplu eserlerinin beşinci cildinde yayımlandı [@gauss1867]. Gauss orada, iki kapalı eğrinin birbirinin çevresinde nasıl dolandığını saymayı, konum geometrisi ile büyüklük geometrisi arasındaki sınırda duran bir ana görev olarak adlandırır.

@exr:oint-calugareanu alıştırmasındaki formül Călugăreanu'ya aittir [@calugareanu1961]. Fuller [@fuller1971] kıvrılma sayısına adını ve bir ortalama değer olarak anlamını verdi. Bu sayı, bir yönden bakıldığında görülen öz kesişmelerin işaretleri toplamının bütün yönler üzerinden ortalamasıdır. Fuller'ın aklında, iki ipliği bir şerit oluşturan kapalı DNA vardı.

## Buradan nereye

Bölüm 5'in bir alıştırması, Poincaré-Hopf teoremini sınırı olan bir manifold ve sınırda dışarıyı gösteren bir alan için ele alır. Bölüm 6, gradyanlarının az sayıda sıfırı olan fonksiyonlar bulur ve Bölüm 7, zıt işaretli iki sıfırı fonksiyonu değiştirerek sadeleştirir. Bölüm 8, @thm:oint-hopf-degree içindeki noktaların yerine normal demetin bir çatısıyla birlikte altmanifoldlar koyar ve bu, bir küreye giden dönüşümlerin bütün homotopi sınıflarını verir. Kısım 8.4, G5'teki Hopf değişmezini bir kenetlenme sayısıyla karşılaştırır. Bölüm 9, zıt işaretli iki kesişmeyi bir altmanifoldun izotopisiyle ortadan kaldırır ve bunun için bir homotopiden fazlası gerekir.

@thm:oint-lefschetz-count teoreminin ispatı bir manifold kullanır. @thm:lef-lefschetz sonucu kompakt çokyüzlüler için geçerlidir ama yalnızca bir sabit noktanın varlığını verir. G11, Euler sayısına geri döner: orada bu sayı, demetin eğriliğinden yapılan bir formun integralidir. Bir yüzey için bu, G3'teki Gauss ve Bonnet teoremidir. F3, düzlemdeki dolanım sayısını karmaşık integrallerle ele alır. Bizim @alg:oint-planar-index algoritmamız, karmaşık bir polinomun bir dikdörtgendeki sıfırlarını katlılıklarıyla sayar ve yalnızca kesin kesirler kullanır.

Mathlib'de [@mathlib2026] @exr:oint-lean-index alıştırmasındaki çember integrali vardır; ama bir dönüşümün bir altmanifolda transversalliği, kesişim sayıları, manifoldlar arası dönüşümlerin derecesi ve Poincaré-Hopf teoremi yoktur.

## Başka kitaplar

Guillemin ve Pollack [@guillemin1974, Bölüm 3] yönlü sayıyı aynı biçimde, ters görüntü için aynı kuralla tanımlar ve Lefschetz, Poincaré ve Hopf'un teoremlerine götürür. Milnor [@milnor1965, Kısım 5 ile 7 arası] dereceye ve bir alanın sıfırlarına giden en kısa yoldur. Bott ve Tu [@bott1982, Kısım 6 ve 11] diferansiyel formlarla ilgili kısmı işler ve bir demetin Euler sınıfına kadar ilerler.
