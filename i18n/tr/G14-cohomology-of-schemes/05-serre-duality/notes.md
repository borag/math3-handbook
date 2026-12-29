---
title: "Notlar"
source: content/G14-cohomology-of-schemes/05-serre-duality/notes.md
source_hash: "c1cca00a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Serre, karmaşık manifoldlar üzerindeki holomorf vektör demetleri için dualite teoremini 1955'te yayımladı [@serre1955b]. Aynı yıl onun bir parçasını, cebirsel kapalı herhangi bir cisim üzerindeki cebirsel varyetelere genişletti [@serre1955]. Bunun için $m \to -\infty$ iken $H^q(X, \mathcal{F}(m))$ gruplarını inceler (No. 75 ve 76).

Grothendieck teoremlerini 1955 ve 1956 kışlarında buldu ve Mayıs 1957'de Séminaire Bourbaki'de anlattı [@grothendieck1958]. Konuşma, $\operatorname{Ext}$ demetleri ve onların spektral dizisiyle başlar. No. 5'te tekil olmayan projektif varyeteler için dualite vardır; No. 6 tekillikleri olan varyeteleri, bir $P$ projektif uzayı üzerindeki $\mathcal{E}xt^i(\mathcal{O}_X, \omega_P)$ demetleriyle ele alır. Oradaki Teorem 3 bis, bazı derecelerdeki dualiteyi, büyük $m$ için $H^i(X, \mathcal{O}_X(-m))$'nin sıfırlanmasıyla karşılaştırır. Demek ki @thm:sdua-duality bu konuşmaya kadar gider. Konuşma, yerel halkalar üzerindeki Cohen ve Macaulay koşulunu ve örnek olarak yerel tam kesişimleri adıyla anar.

Göreli teori için Stacks Project, kaynak olarak Hartshorne'un *Residues and Duality* kitabını [@hartshorne1966] gösterir [@stacksproject2026, Tag 0DWF]. Altman ve Kleiman'ın kitabının adı *Introduction to Grothendieck Duality Theory*'dir [@altmankleiman1970].

@cor:sdua-enriques-severi adını Enriques ve Severi'nin bir lemmasından alır. Zariski'nin 1952 tarihli bir makalesinin adı *Complete linear systems on normal varieties and a generalization of a lemma of Enriques-Severi*'dir [@zariski1952].

Tate, rezidü teoremini 1968'de komütatörlerin bir iziyle ispatladı [@tate1968]. İspatları karakteristiğe bağlı değildir ve rezidülerin toplamının $0$ olduğunu $H^0(C, \mathcal{O}_C)$ ve $H^1(C, \mathcal{O}_C)$'nin sonluluğundan çıkarır. Bizim ispatımız başka bir yol tutar: projektif doğrudan ve tam sayı katsayılarla yapılan bir kontrolden geçer.

@exr:sdua-linkage alıştırmasındaki dualitenin kökleri daha eskidir. Migliore ve Nagel notlarında, bağlaşıklığın (linkage) köklerinin yüz yıldan daha eski olduğunu ve modern biçiminin 1974'te Peskine ve Szpiro ile başladığını yazar [@migliorenagel2002].

## Buradan nereye

Bölüm 6 dualiteyi eğriler için kullanır: @cor:sdua-smooth, bir doğru demetinin $H^1$'ini başka bir doğru demetinin kesitlerine çevirir ve bu, Riemann-Roch teoremini verir. Bölüm 7 onu yüzeyler için, @cor:sdua-connected sonucunu da yüzeylerin üzerindeki eğriler için kullanır.

Başka iki cilt karmaşık tarafı ele alır. G6, $\mathbb{C}$ üzerindeki eğrileri Riemann yüzeyleri olarak inceler. N15, Bölüm 10'unda, karmaşık bir manifold üzerinde $\mathcal{O}$'nun kohomolojisini diferansiyel formlardan bulur.

$A$ bir yerel Noether halkası ve $M \neq 0$ sonlu üreteçli bir $A$-modülü olsun. $M$ üzerinde düzenli olan $\dim A$ uzunluklu bir dizi varsa $M$'ye *maksimal Cohen-Macaulay* denir. 23 Eylül 2026 tarihli bir ön baskı, böyle bir modülü olmayan, boyutu $3$ olan tam ve normal bir yerel tamlık bölgesi bulduğunu iddia ediyor; ön baskı hakem denetiminden geçmemiştir [@openai2026smallcm].

Mathlib'de [@mathlib2026] düzenli diziler vardır: `RingTheory.Sequence.IsRegular`. Ayrıca Rees teoremi `ModuleCat.exists_isRegular_tfae` vardır; bu, @lem:sdua-depth lemmasının 1. maddesini içerir. Kasım 2026 sürümünde orada Cohen-Macaulay halkalarını, $\operatorname{Ext}$ demetlerini ya da dualleyici demetleri bulamadık.

## Başka kitaplar

Vakil'in kitabı [@vakil2025] bu bölüme yakındır. 21 Ekim 2025 tarihli taslağında Bölüm 26 derinliği ve Cohen-Macaulay halkalarını ele alır, Bölüm 29 ise projektif şemalar için dualiteyi $\operatorname{Ext}$ grupları ve $\operatorname{Ext}$ demetleriyle ispatlar. Cohen-Macaulay halkaları hakkındaki başka olgular için Eisenbud'a [@eisenbud1995] gönderir. Stacks Project [@stacksproject2026] teoriyi önce kompleksler için kurar ve $\omega^\circ_X$ demetini ondan çıkarır. İki eski kitap, Hartshorne'un *Algebraic Geometry*'si [@hartshorne1977] ve Serre'in *Algèbre locale*'idir [@serre1965].
