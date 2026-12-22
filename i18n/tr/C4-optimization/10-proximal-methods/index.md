---
title: Proksimal yöntemler
source: content/C4-optimization/10-proximal-methods/index.md
source_hash: "25b84db9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$Q$, satırları $(1, \frac12)$ ve $(\frac12, 1)$ olan $2 \times 2$ matris ve $c = (2, \frac12)$ olmak üzere $f(x) = \frac12 (x - c)^{\mathsf T} Q (x - c)$ olsun. $f$'yi $\lVert x \rVert_2 \le 1$ yuvarı üzerinde minimize ederseniz minimum noktası $(0.8858, 0.4640)$ olur ve iki elemanı da sıfırdan farklıdır. $f$'yi $\lVert x \rVert_1 \le 1$ yuvarı üzerinde minimize ederseniz minimum noktası $(1, 0)$ köşesidir: ikinci eleman tam olarak sıfırdır. 1-normunun köşeleri vardır ve 1-normu içeren problemlerin minimum noktaları bu köşelere oturmayı sever. @fig:prox-opening içindeki resim iki problemi gösterir.

::: figure fig:prox-opening {fig=c4-prox-opening width=1}
$c = (2, \frac12)$ çevresinde $f(x) = \frac12 (x - c)^{\mathsf T} Q (x - c)$ fonksiyonunun $f^*$, $f^*/2$ ve $f^*/5$ düzey eğrileri. Burada $f^*$, yuvar üzerindeki minimumdur. (a) $\lvert x_1 \rvert + \lvert x_2 \rvert \le 1$ yuvarı. Yuvarla kesişen en küçük düzey eğrisi $x^* = (1, 0)$ köşesine değer ve $f^* = 7/8$ olur. Orada $-\nabla f(x^*) = (\frac54, 1)$, yuvarın normal konisi içindedir. (b) $x_1^2 + x_2^2 \le 1$ yuvarı. Düzey eğrisi ona $x^* = (0.8858, 0.4640)$ noktasında değer ve $f^* = 0.6414$ olur. Orada sınır pürüzsüzdür.
:::

Birçok elemanı sıfır olan seyrek bir cevap çoğu zaman istediğimiz şeydir. Bunun bedeli, tam da ilgilendiğimiz noktalarda gradyanı olmayan bir fonksiyondur; oysa Bölüm 6'daki gradyan inişi bir gradyan ister.

Bu bölüm, pürüzsüz kısım üzerinde bir gradyan adımı atar ve pürüzsüz olmayan kısmı her adımda küçük bir minimizasyonla kesin olarak ele alır: proksimal operatör. 1-normu için bu, yumuşak eşiklemedir ve onun üzerine kurulan yöntemler Bölüm 6 ve 7'deki yöntemler kadar hızlıdır.

@sec:prox-subgradient yavaş alt gradyan yöntemini verir. @sec:prox-operator ve @sec:prox-moreau proksimal operatörü ve Moreau zarfını tanımlar. @sec:prox-gradient ve @sec:prox-fista, proksimal gradyan yöntemini ve FISTA'yı $O(1/k)$ ve $O(1/k^2)$ hızlarıyla verir. @sec:prox-admm ADMM'yi verir ve @sec:prox-link-p2 lasso ile P2'deki ridge regresyonunu karşılaştırır.

Programlar `examples/C4/proximal/` içindedir. Her şekil, sayılarını kontrol eden ve `figs/C4/` içinde bulunan bir programla çizilir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- alt gradyan yöntemini çalıştırmak ve adımları doğru seçerek $RG/\sqrt{k}$ hızını ispatlamak;
- bir gösterge fonksiyonunun, 1-normunun ve kuadratik bir fonksiyonun proksimal operatörünü hesaplamak ve bir adayı alt gradyan koşuluyla test etmek;
- bir proksimal operatörün sıkıca genişlemeyen olduğunu ispatlamak ve bir fonksiyonun Moreau zarfını hesaplamak;
- lassoyu proksimal gradyan yöntemiyle ve FISTA ile çözmek, adımı geri izlemeyle seçmek ve lasso yolunu izlemek;
- bir problemi ADMM için ayırmak, ölçekli biçimini yazmak ve primal ve dual artıklarla durdurmak;
- pürüzsüz bir kısmı ve pürüzsüz olmayan bir kısmı olan bir problem için bu yöntemler arasında seçim yapmak.

## Ön koşullar

Bölüm 1'i bilmeniz gerekir: kapalı dışbükey bir kümeye izdüşüm (@thm:cvxs-projection) ve izdüşümün genişlemeyen olması (@prop:cvxs-nonexpansive). Bölüm 2'yi bilmeniz gerekir: gösterge fonksiyonu (@def:cvxf-indicator), L-pürüzsüz ve kuvvetli dışbükey fonksiyonlar (@def:cvxf-l-smooth, @def:cvxf-strongly-convex) ve iniş lemması (@thm:cvxf-descent-lemma), alt gradyanlar (@def:cvxf-subgradient) ve kuralları (@prop:cvxf-subdifferential-rules), ve eşlenik (@def:cvxf-conjugate). Bölüm 4'ü bilmeniz gerekir: lassonun duali (@eq:ldual-lasso-dual) ve Fenchel dualitesi (@thm:ldual-fenchel). Bölüm 6'yı bilmeniz gerekir: izdüşümlü gradyan yöntemi (@def:gdes-projected-gradient) ve hızı (@thm:gdes-projected-rate). Bölüm 7'yi bilmeniz gerekir: Nesterov yöntemi (@def:nest-accelerated) ve enerjisi (@prop:nest-lyapunov). Bölüm 9, @sec:prox-admm kısmının kullandığı genişletilmiş Lagrange fonksiyonunu ve çarpanlar yöntemini verir; o kısım gerekenleri yeniden hatırlatır. A1'den [[cholesky-factorization|Cholesky ayrışımını]] bilmeniz gerekir.
