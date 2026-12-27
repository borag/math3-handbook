---
title: Schmidt'in alt uzay teoremi
source: content/T8-diophantine-approximation/09-subspace-theorem/index.md
source_hash: "097cf8d3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Roth teoremi, iki doğrusal formun çarpımını tam sayı noktalarında sınırlar. Schmidt'in alt uzay teoremi, $n$ değişkenli $n$ formun çarpımını sınırlar: çarpımın $\lvert x\rvert^{-\delta}$ değerinden küçük olduğu noktalar sonlu sayıda öz alt uzayda bulunur. Teorem, cebirsel sayılara eşzamanlı yaklaşım için en iyi üsleri, norm formu denklemleri için sonluluğu ve tekrarlanan basamak blokları olan sayılar için aşkınlığı verir. @fig:dsub-planes bir örnek gösterir: küçük değerlerin neredeyse hepsi üç düzlemde bulunur.

::: figure fig:dsub-planes {fig=t8-dsub-planes width=0.85}
$\lvert u\rvert = \max(\lvert x\rvert, \lvert y\rvert, \lvert z\rvert) \leq 60$ ve $\lvert u\rvert\,\lvert L_1L_2L_3(u)\rvert < 1$ koşullarını sağlayan $24$ tam sayı noktası $u = (x, y, z)$; buradaki üç form $x + \sqrt2\,y + \sqrt3\,z$, $x + \sqrt2\,y - \sqrt3\,z$ ve $x - \sqrt2\,y - \sqrt3\,z$ formlarıdır. Bunların yirmisi, gri çizilen $x = 0$, $y = 0$ ve $z = 0$ düzlemlerinde bulunur. Öteki dördü, kesikli çizilen iki doğru üzerindedir.
:::

Teoremi $n = 3$ için, bir $Q$ parametresiyle değişen bir dışbükey cisim, değişken blokları cinsinden Roth polinomu ve hiperdüzlemler için Roth lemması ile ispatlarız. $n \geq 4$ için ve sonlu sayıda yer için teoremi ifade ederiz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- teoremi parametrik biçimine indirgemek ve cisimlerin minimumlarını hesaplamak;
- rasyonel bir hiperdüzlemin yüksekliğini hesaplamak;
- $n = 3$ için ispatı, seçimleri doğru sırada yaparak izlemek;
- teoremi yaklaşım, norm formları ve basamaklar için kullanmak.

## Ön koşullar

Bölüm 1'den ardışık minimumlar (@def:dgeo-successive-minima), Minkowski'nin ikinci teoremi (@thm:dgeo-second-theorem) ve kutupsal cisimler (@prop:dgeo-polar) gerekir. Bölüm 5'ten bir sayı cisminde Siegel lemması (@cor:dgsc-siegel-number-field) ve Liouville eşitsizliği (@lem:dgsc-liouville) gerekir. Bölüm 7'den bir çekirdeğin kafesi (@prop:dsie-kernel-lattice), Bölüm 8'den de Roth teoremi (@thm:drot-roth) ve Roth lemması (@thm:drot-roth-lemma) gerekir.
