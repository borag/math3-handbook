---
title: Kulp ayrışımları
source: content/G9-differential-topology/07-handle-decompositions/index.md
source_hash: "db510e6c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir yüzeyde $1$ boyutlu bir hücre bir çizgidir ve bir çizginin genişliği yoktur. Ona bir genişlik verin; bir diskin kenarına yapıştırabileceğiniz bir şeride dönüşür. @fig:hndl-opening, $3$ boyutlu kalın hücreleri gösteriyor. Bunların her biri bir yuvardır ve aralarındaki tek fark, yüzeylerinin yapıştırılan parçasıdır. Her kompakt manifoldu böyle tuğlalardan kurabilir misiniz ve manifold değişmeden tuğla listesinde neyi değiştirebilirsiniz?

::: figure fig:hndl-opening {fig=g9-hndl-opening width=1.0}
Yüzeylerinin koyu parçası boyunca yapıştırılan, $3$ boyutlu dört kulp. (a) İndeks $0$, hiçbir yere yapıştırılmayan bir yuvar. (b) İndeks $1$, iki ucundan yapıştırılan bir kiriş. (c) İndeks $2$, çevresi boyunca yapıştırılan bir plaka. (d) İndeks $3$, bir deliği kapatan bir yuvar.
:::

Bu bölüm bir Morse fonksiyonunu böyle bir liste olarak okur. $\lambda$ indeksli bir kritik nokta, $\lambda$ indeksli bir kulptur. Kulplar sıraya konabilir, baş aşağı çevrilebilir ve birbirlerinin üzerinden kaydırılabilir. Bir zincir kompleksi için bir kaydırma, Smith normal biçiminin bir adımıdır. Böylece manifoldlarla neredeyse matrislerle olduğu gibi hesap yaparız.

İlk okumada Kısım 7.1-7.6'yı ve Kısım 7.8'den cerrahiyi iziyle birlikte (@def:hndl-surgery, @prop:hndl-trace) okuyun. Bölüm 8 ve 9 bunların üzerine kurulur. Kısım 7.7, Kısım 7.8'in geri kalanı ve Kısım 7.9 bekleyebilir. Bölüm 8 oradan dört olguyu kullanır: kapalı yüzeylerin listesi (@thm:hndl-surfaces), bir düğümün sınırladığı yüzey (@lem:hndl-seifert), Lickorish ve Wallace'ın teoremi (@thm:hndl-lickorish-wallace) ve $E_8$ örneği (@ex:hndl-e8). İhtiyacınız olduğunda bunlara bakabilirsiniz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir manifolda bir kulp yapıştırmak ve yapıştırmanın hangi verilerinin önemli olduğunu söylemek;
- bir Morse fonksiyonunu bir kulp ayrışımına, bir kulp ayrışımını da bir Morse fonksiyonuna dönüştürmek;
- kulpları indekslerine göre sıraya koymak ve $0$ ve $n$ indeksli kulplardan gerekli olmayanları kaldırmak;
- bir kulp ayrışımının zincir kompleksini kesişim sayılarından yazmak ve bir kobordizm için Poincaré dualitesini ondan ispatlamak;
- bir kulpu bir başkasının üzerinden kaydırmak ve bunun matrislere ne yaptığını söylemek;
- kapalı yüzeyleri bir disk üzerindeki bantlarla sınıflandırmak;
- bir 4-manifoldun kesişim formunu ve sınırının homolojisini çatılı bir halkadan hesaplamak;
- homoloji gruplarını kesin tam sayılarla çalışan bir programla hesaplamak.

## Ön koşullar

Bölüm 4'ten kesişim sayılarına (@def:oint-intersection-number) ve kenetlenme sayılarına (@def:oint-linking-number) ihtiyacınız var. Bölüm 5'ten izotopi genişleme teoremine (@thm:tubn-isotopy-extension), disk teoremine (@thm:tubn-disc), yakalara ve yapıştırmaya (@thm:tubn-collar, @prop:tubn-gluing) ve köşelere (@prop:tubn-corners) ihtiyacınız var. Bölüm 6'dan gradyan benzeri alanlarıyla birlikte Morse fonksiyonlarına (@def:mrse-gradient-like) ve bir kritik noktanın iki diskine (@prop:mrse-discs) ihtiyacınız var. G5'ten tam dizileriyle birlikte [[relative-homology|bağıl homolojiye]] (@prop:exc-pair-sequence), küreler arası bir dönüşümün [[sphere-map-degree|derecesine]], dualite teoremine (@thm:pdual-duality) ve yüzeylerin sınıflandırılmasına (@thm:cw-classification) ihtiyacınız var. Hesaplamalar, bir tam sayı matrisinin [[smith-normal-form|Smith normal biçimini]] kullanır.
