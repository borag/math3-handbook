---
title: Notlar
source: content/N10-dynamical-systems/06-circle-homeomorphisms/notes.md
source_hash: "54d37f59"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Poincaré çember dönüşümleriyle, diferansiyel denklemlerle tanımlanan eğriler üzerine yazdığı makalenin üçüncü kısmında karşılaştı [@poincare1885]. Simit üzerinde denge noktası olmayan bir akışın, her integral eğrisinin kestiği bir kapalı eğrisi vardır ve bu eğriye dönüş dönüşümü bir çember homeomorfizmasıdır. Poincaré bu dönüşümün ortalama dönmesini tanımladı, bunun başlangıç noktasına bağlı olmadığını ispatladı ve ortalama dönmenin ancak ve ancak kapalı bir integral eğrisi varsa rasyonel olduğunu gösterdi. İrrasyonel bir sayı için yörüngelerin bir dönmenin yörüngeleri gibi sıralandığını ispatladı ve bir yörüngenin limit kümesinin her zaman bütün çember olup olmadığını sordu.

Denjoy soruyu 1932'de yanıtladı [@denjoy1932]. Dönüş dönüşümünün türevi sınırlı değişimli ise yanıtın evet olduğunu ispatladı ve gezgin aralığı olan bir $C^1$ dönüşüm kurdu. Bu dönüşüm için yanıt hayırdır. @thm:rotn-denjoy ispatı, onun fikrini izler: $f^q$ dönüşümünün türevlerini, en yakın dönüşe kadar olan yayların noktalarında karşılaştırmak.

Arnold çember dönüşümlerine 1961'de geri döndü [@arnold1961]. Bu makale, küçük paydalar üzerine çalışmalarını başlatan makaledir. $x \mapsto x + \omega + \varepsilon \sin 2\pi x$ ailesini inceledi ve rasyonel dönme sayılı bölgeleri çizdi. Bu bölgelere bugün Arnold dilleri denir. Diofant türünden bir dönme sayısına sahip, bir dönmeye yakın analitik bir dönüşümün, o dönmeye analitik olarak eşlenik olduğunu ispatladı. Herman, uzun bir makalede pürüzsüz dönüşümler için yakınlık koşulunu kaldırdı [@herman1979]. Yoccoz resmi 1980'lerde, kesin aritmetik koşulla ve kritik noktaları olan dönüşümlerle tamamladı [@demelo1993]. $K = 1$ için Arnold ailesinin merdiveni tamdır: Świątek, dönme sayısı irrasyonel olan parametrelerin uzunluğunun $0$ olduğunu ispatladı [@swiatek1988].

Üç uzaklık teoremini Steinhaus sanı olarak ortaya attı. Vera Sós, Stanisław Świerczkowski ve başkaları onu 1958 civarında ispatladı [@swierczkowski1958]. Teorem o zamandan beri birçok ispat aldı.

## Buradan nereye

Bölüm 5 çemberle yeniden karşılaşır: bu kez bir Neimark-Sacker çatallanmasında doğan değişmez çember olarak, ve bu çember üzerindeki dönüşümün bir dönme sayısı vardır. Arnold ailesi, zorlanmış bir osilatörün en basit modelidir ve dilleri, kalpten elektronik devrelere kadar iki ritmin etkileştiği her yerde yeniden ortaya çıkar. Bölüm 11, irrasyonel bir dönmenin tek türlü ergodik olduğunu ispatlar: her yörünge bir yayda, yayın uzunluğuna eşit bir zaman payı geçirir. @thm:rotn-poincare ile birlikte aynı şey, dönme sayısı irrasyonel olan her çember homeomorfizması için de geçerlidir. @sec:rotn-link-t1 kısmındaki sürekli kesirler, Bölüm 12'deki burulma dönüşümleri için Kolmogorov, Arnold ve Moser teorisinin küçük paydalarında geri döner.

## Başka kitaplar

[@devaney2003], çember homeomorfizmalarını, dönme sayısını ve Denjoy teoremini bu bölümün düzeyinde ele alır ve Arnold ailesini örnek olarak kullanır. [@strogatz2018, Kısım 8.6], simit üzerindeki akışları ve birbirine bağlı iki osilatörün kilitlenmesini birçok uygulamayla inceler. [@demelo1993, Bölüm I] başvuru kitabıdır: Denjoy teoremini, kritik noktaları olan dönüşümler için Yoccoz teoremini ve eşlenikliğin pürüzsüzlüğü üzerine sonuçları ispatlar.

Mathlib'de, derecesi $1$ olan çember dönüşümlerinin yükseltmeleri `CircleDeg1Lift` tipi olarak bulunur. Bu tipin öteleme sayısı `CircleDeg1Lift.translationNumber`, @def:rotn-rotation-number tanımındaki $\rho(F)$ sayısıdır [@mathlib2026]. `translationNumber_conj_eq`, yükseltmeler için @prop:rotn-conjugacy önermesidir. `translationNumber_pow`, $\rho(F^n) = n\rho(F)$ eşitliğini verir. `translationNumber_eq_of_dist_bounded` ise, yinelemeleri sınırlı bir uzaklıkta kalan iki yükseltmenin aynı öteleme sayısına sahip olduğunu söyler, tıpkı @exr:rotn-semiconjugate-rho alıştırmasında olduğu gibi. `translationNumber_eq_rat_iff`, @thm:rotn-rational teoreminin ilk maddesidir ve `translationNumber_mono`, @prop:rotn-continuity önermesinin ilk maddesidir. @exr:rotn-lean, `translationNumber_translate` ifadesini kullanır. Poincaré'nin sınıflandırması ve Denjoy teoremi Mathlib'de yoktur.
