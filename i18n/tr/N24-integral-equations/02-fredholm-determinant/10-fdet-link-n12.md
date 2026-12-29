---
title: "Bağlantı: çekirdeklerden operatörlere"
source: content/N24-integral-equations/02-fredholm-determinant/10-fdet-link-n12.md
source_hash: "fcf4473b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım determinantları N7 ve N12'nin operatörlerine bağlar. Sonraki hiçbir şey ona bağlı değildir.

## Operatör sınıfları {#sec:fdet-link-schatten link=N12}

N7'de kompakt bir operatörün $s_n(T)$ tekil değerleri vardır (@def:cst-singular-values); N12 ise kompakt operatörleri $\sum_n s_n(T)^p$ toplamlarına göre sınıflandırır. Toplamı sonlu olan operatörler $\mathcal{S}_p$ sınıfını oluşturur (@def:trid-schatten). Bu sınıfların ikisi bu bölümdedir. $\mathcal{S}_2$, Hilbert-Schmidt operatörlerinin sınıfıdır; $\det_2$ onun üzerinde yaşar. $\mathcal{S}_1$, iz sınıfıdır; $\det(I + T)$ onun üzerinde yaşar. @sec:fdet-trace-class kısmı, $\mathcal{S}_1$'in, $A, B \in \mathcal{S}_2$ olan $AB$ çarpımlarının kümesi olduğunu gösterir. Bu, operatörler için Hölder tipinde bir eşitsizliğin bir durumudur (@thm:trid-holder). $p > 2$ bir tam sayı olmak üzere $\mathcal{S}_p$'deki bir operatör için logaritmadan daha çok terim alınır ve $(1 - z) \exp \big( z + \frac{z^2}{2} + \dots + \frac{z^{p-1}}{p-1} \big)$ çarpanları kullanılır. Bunlar N5'teki $E_{p-1}(z)$ çarpanlarıdır.

Sürekli bir çekirdek $\mathcal{S}_2$'de bir operatör verir ve genel olarak daha küçük bir sınıf vermez. Demek ki Fredholm determinantı, $\mathcal{S}_1$'de olmayan operatörler için de vardır. Çekirdek, operatörün sahip olmadığı köşegeni verir.

Lidskii teoremi (@thm:fdet-lidskii), $T \in \mathcal{S}_1$ için köşegenden gelen izin özdeğerlerin toplamı olduğunu söyler. N12 onu @thm:trid-lidskii olarak ifade eder ve spektral teoremin elde olduğu normal operatörler için ispatlar. Bütün $T \in \mathcal{S}_1$ için olağan ispat determinantı kullanır: $\det(I + zT)$, $z$'nin bir tam fonksiyonudur, sıfırları $-\frac{1}{\mu_j}$ sayılarıdır ve büyümesi o kadar yavaştır ki Hadamard çarpımında üstel çarpan yoktur. Bu, bir çekirdeğin yerine bir operatör konmuş hâliyle, @thm:fdet-trace-formula teoreminin yöntemidir.
