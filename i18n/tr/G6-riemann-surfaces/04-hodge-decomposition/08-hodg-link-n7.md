---
title: "Bağlantı: Hilbert uzayları"
source: content/G6-riemann-surfaces/04-hodge-decomposition/08-hodg-link-n7.md
source_hash: "f62af453"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım N7'nin okurları içindir. Cildin geri kalanı onu kullanmaz.

## Hilbert uzayı olarak kare integrallenebilir formların uzayı {#sec:hodg-link-n7-hilbert link=N7}

Bir tam iç çarpım uzayına Hilbert uzayı denir. Demek ki @def:hodg-square-integrable tanımındaki $L^2(X)$ uzayı bir Hilbert uzayıdır ve @thm:hodg-projection, @thm:hilb-decomposition ortogonal ayrışımıdır. N7, ikinci yuvada doğrusal olan iç çarpımlar yazar. Uylaşımın değişmesi bütün iç çarpımların eşleniğini alır ve ortogonallikle ilgili hiçbir ifadeyi değiştirmez.

Ölçü teorisiyle uzayın ikinci bir betimlemesi vardır. Elemanları, hemen her yerde eşitlik farkıyla, katsayıları ölçülebilir ve yüzey üzerinden $\int (|P|^2 + |Q|^2) \, dx \, dy$'si sonlu olan $P \, dx + Q \, dy$ $1$-formlarıdır. Bu bölümün tamlaması ölçülebilir fonksiyonlardan kaçınır ve Weyl lemması, harmonik formlar için hiçbir şey kaybedilmediğini gösterir.

*Zayıf çözümler.* Bir $u$ fonksiyonu, bir diferansiyel denklemi bütün test fonksiyonlarına karşı integral alındıktan sonra sağlıyorsa o denklemin zayıf çözümüdür (@def:hilb-weak-solution). @eq:hodg-weak koşulları $d \xi = 0$ ve $d \star \xi = 0$'ın zayıf biçimidir. Weyl lemması, zayıf bir çözümün gerçekten bir çözüm olduğunu söyler. Bu türden sonuçlara düzenlilik teoremleri denir.

*Fonksiyonelleri temsil etmek.* Varlık teoremine giden, Donaldson'ın kullandığı ikinci bir yol vardır. $X$ kompakt olsun ve $\rho$, $X$ üzerinde $\int_X \rho = 0$ olan pürüzsüz gerçek bir $2$-form olsun. $d \star df = \rho$ olan bir $f$ aranır. $E$ üzerinde $dg \mapsto - \int_X g \rho$ dönüşümü iyi tanımlıdır, çünkü $\int_X \rho = 0$'dır. Bu dönüşüm $\| dg \|$ normuna göre sınırlı ise Riesz-Fréchet teoremi (@thm:hilb-riesz-frechet) $E$'nin onu temsil eden bir elemanını verir ve Weyl lemması bu elemanı pürüzsüz bir $df$ yapar. Sınır, bütün yüzey için @eq:hodg-poincare gibi bir eşitsizliktir.
