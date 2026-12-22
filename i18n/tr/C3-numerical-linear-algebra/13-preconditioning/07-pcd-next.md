---
title: Ön koşullandırma nereye gidiyor
source: content/C3-numerical-linear-algebra/13-preconditioning/07-pcd-next.md
source_hash: "e41d823d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümdeki ön koşullandırıcıların hepsinde $\kappa(M^{-1} A)$ ağ inceltildikçe büyür. IC(0) $h^{-2}$ mertebesini korur, MIC ve SSOR ise $h^{-1}$ mertebesine ulaşır. Üç fikir daha ileri gider.

**Bölge ayrıştırma.** Bölgeyi örtüşen alt bölgelere kesin ve $R_i$, $i$ numaralı alt bölgenin bilinmeyenlerini seçsin. Toplamsal Schwarz ön koşullandırıcısı şudur:
$$ M^{-1} = \sum_{i} R_i^{\mathsf T} A_i^{-1} R_i , \qquad A_i = R_i A R_i^{\mathsf T} . $$ {#eq:pcd-schwarz}
Yerel çözümler birbirinden bağımsızdır, bu yüzden paralel çalışır. Bilgi her adımda yalnızca bir alt bölge ilerler, bu yüzden yöntemin toplama eklenen bir kaba probleme ihtiyacı vardır. Kaba problemle birlikte $\kappa(M^{-1} A)$, $h$'den ve alt bölge sayısından bağımsız olarak sınırlanabilir. C10 Sayısal KDD teorisi geliştirir.

**Çok ızgaralı yöntem.** Çok ızgaralı yöntemin bir V-döngüsü $r \mapsto z$ biçiminde doğrusal bir dönüşümdür. Düzgünleştirme adımları simetrik ve yakınsak olduğunda simetrik pozitif tanımlıdır. CG için ön koşullandırıcı olarak model problemde $h$'den bağımsız bir $\kappa$ verir, bu yüzden adım sayısı $n$ ile büyümez. Cebirsel çok ızgaralı yöntem, kaba düzeyleri matrisin kendisinden kurar. C10 Sayısal KDD ikisini de işler.

**Deflasyon ve geri dönüşüm.** Sıfıra yakın birkaç özdeğer CG'yi yavaşlatıyorsa, @prop:cgm-cluster içindeki gibi, bunlar ortadan kaldırılabilir. Deflasyon, yinelemeyi bu özdeğerlerin yaklaşık özvektörlerini içeren bir $W$ uzayının tümleyenine izdüşürür. Birbirine yakın matrisli çok sayıda sistem art arda çözülürken geri dönüşüm, böyle bir uzayı bir çözümden ötekine taşır.

## Nasıl seçilir

En iyi ön koşullandırıcı diye bir şey yoktur; belirli bir makinede belirli bir matris sınıfı için en iyi olan vardır. Toplam süre, kurulum artı adım sayısı çarpı bir adımın maliyetidir. Bu bölümden birkaç kural çıkar.

- Önce ölçekleyin. Jacobi ölçeklemesi hiçbir şeye mal olmaz ve @thm:pcd-van-der-sluis gereğince en iyi köşegene yakındır.
- Orta büyüklükte bir eliptik problemden gelen simetrik M-matris için CG ile IC(0), MIC ya da SSOR deneyin. Hepsi vardır ve adım başına iki üçgen çözüme mal olur.
- Simetrik olmayan matris için, durdurma testi gerçek artığı görsün diye sağdan ön koşullandırılmış GMRES ile ILU(0) ya da ILUT kullanın. Adım sayısı, maliyet artışından daha hızlı düşmeyi bırakana kadar dolguyu artırın.
- Paralel bir makinede üçgen çözüm gerektirmeyen ön koşullandırıcıları tercih edin: Jacobi, polinomlar, seyrek yaklaşık tersler ve toplamsal Schwarz.
- Eyer noktası sistemi için, $A$'nın ve Schur tümleyeninin ucuz yaklaşımlarını içeren bir blok ön koşullandırıcı kullanın.
- Kısmi diferansiyel denklemlerden gelen büyük problemlerde, bilinmeyen başına maliyeti $n$ ile büyümeyen çok ızgaralı yöntemi ya da bölge ayrıştırmayı kullanın.

::: check chk:pcd-next
1. Kaba problem toplamsal Schwarz ön koşullandırıcısına ne katar?
2. Bir V-döngüsü neden CG için ön koşullandırıcı olabilir?
3. Bu bölümdeki hangi ön koşullandırıcılar üçgen çözüm gerektirmez?
:::
