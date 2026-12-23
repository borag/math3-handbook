---
title: "Eliptik sistemler ve De Giorgi'nin karşı örneği"
source: content/N11-elliptic-equations/12-elliptic-systems/index.md
source_hash: "a363e783"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir lastik şeridi çekin. Uzar ve aynı zamanda incelir. Çekme tek bir yöndedir, ama şeridin noktaları iki ya da üç yönde hareket eder. Demek ki yer değiştirme birkaç bileşeni olan bir fonksiyondur ve bir bileşenin denklemi ötekileri de içerir.

Her bileşen, bu kitabın denklemlerine benzer bir şeyin çözümüdür. Teoremlerimiz hâlâ geçerli midir?

::: figure fig:esy-opening {fig=n11-esy-opening width=0.95}
Uzunluğu $3$, yüksekliği $1$ olan, sol yanından tutulan ve sağ yanından aşağı çekilen bir levha. (a) Yükten önce. (b) Yükten sonraki biçim; $\lambda = \mu$ için doğrusal elemanlarla hesaplanmış ve büyütülmüş yer değiştirmelerle çizilmiştir. Yatay doğrular eğrilir ve levha aşağıya olduğu gibi sola ve sağa da hareket eder.
:::

Enerji yöntemleri ayakta kalır. Zayıf çözümler, Caccioppoli eşitsizliği ve Schauder kestirimleri yeni bir soruyla birlikte sistemlere taşınır: matrislerden oluşan bir matris için “eliptik” ne demektir? Maksimum ilkesi ayakta kalmaz. Onunla birlikte De Giorgi, Nash ve Moser teoremi de gider. 1968'de De Giorgi'nin kendisi, katsayıları sınırlı ve bir çözümü sınırsız olan doğrusal bir sistem buldu.

Teorinin sonu bu değildir. Doğrusal olmayan sistemlerin geniş bir sınıfı için bir çözüm, küçük bir kapalı kümenin dışında pürüzsüzdür. Bu bölüm iki yanı da ispatlar: örneği ve küçük küme hakkındaki teoremi.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir sistemi zayıf biçimde yazmak ve güçlü ya da zayıf anlamda eliptik olup olmadığına karar vermek;
- bir sistemin enerjisinin koersif olduğunu ispatlamak;
- ankastre bir elastik cismin denklemlerini Korn eşitsizliğiyle çözmek;
- hangi düzenlilik teoremlerinin sistemler için geçerli olduğunu ve nedenini söylemek;
- De Giorgi'nin örneğini elle ve bilgisayarla kontrol etmek;
- bir çözümün, ölçeklenmiş enerjisinin küçük olduğu her noktanın yakınında Hölder sürekli olduğunu ispatlamak ve geri kalanın büyüklüğünü kestirmek.

## Ön koşullar

Bölüm 3'ten: zayıf çözümler ve $f - \operatorname{div} F$ fonksiyonelleri (@prop:ewk-dual), Lax-Milgram teoremiyle (@thm:hilb-lax-milgram) birlikte. Bölüm 4'ten: fark bölümleri (@prop:edq-quotients) ve Caccioppoli eşitsizliğinin ispatı (@prop:edq-caccioppoli). Bölüm 6'dan: salınım integralleri (@thm:esc-campanato), yineleme lemması (@lem:esc-iteration) ve @thm:esc-divergence teoreminin ispatı. Bölüm 7'den: Gehring lemması (@lem:ecz-gehring). Bölüm 2'den: gömmeler (@thm:esm-embedding) ve @cor:esm-sobolev-poincare. @thm:edg-holder ile karşılaştırırız, ama onun ispatını kullanmayız. N8'den: Plancherel teoremi (@thm:plch-plancherel). N6'dan: Vitali örtü lemması (@thm:ldiff-vitali-lemma) ve Hausdorff ölçüsü (@def:haus-measure).

Bu bölümde $n \ge 2$'dir ve $N \ge 1$ bilinmeyen fonksiyonların sayısıdır. Yunan harfi olan bir üst indis hiçbir zaman bir kuvvet değildir: $u^\alpha$, $u$'nun $\alpha$ bileşenidir. Aynı boyuttaki iki matris için $\xi : \eta$, elemanlarının çarpımlarının toplamıdır ve $|\xi|^2 = \xi : \xi$'dir. $p \in \mathbb{R}^N$ ve $q \in \mathbb{R}^n$ için $p \otimes q$ matrisinin elemanları $p^\alpha q_i$'dir. $C$ sabitleri, ayrıca söylenmeden $n$'ye ve $N$'ye bağlı olabilir.
