---
title: "Özet"
source: content/N11-elliptic-equations/10-krylov-safonov/summary.md
source_hash: "5aa1b5b1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Ölçülebilir $A$ ile $-A : D^2 u = f$ denkleminin zayıf biçimi yoktur. $A = I + b \, \frac{x \otimes x}{|x|^2}$ için $|x|^\gamma - 1$ fonksiyonu, $f = 0$ ile Dirichlet probleminin ikinci bir çözümüdür. Tam olarak $p < \frac{n}{2 - \gamma}$ için $W^{2,p}(B_1)$'dedir ve bu sınır $n$'nin altındadır (@prop:eks-nonuniqueness).
- Üst temas kümesinin bir noktasında bir düzlem grafiğe yukarıdan değer (@def:eks-contact). Bu düzlemlerin eğimleri bir yuvarı doldurur (@lem:eks-contact) ve yuvarın hacmi en çok $|\det D^2 u|$'nun integralidir.
- $\partial U$ üzerinde $u \le 0$ ise Alexandrov maksimum ilkesi, $u \in W^{2,n}_{\mathrm{loc}}(U) \cap C(\bar U)$ için $\max u$'yu $C_n \, \frac{d}{a_0} \, \lVert f_+ \rVert_{L^n}$ ile sınırlar; integral yalnızca $u$'nun büyük olduğu küme üzerindendir (@thm:eks-abp). Bu, sınırlı bir sürüklenmeyle de geçerlidir (@prop:eks-abp-drift).
- $c \ge 0$ için $W^{2,n}_{\mathrm{loc}}(U) \cap C(\bar U)$'daki güçlü bir çözüm biriciktir (@cor:eks-uniqueness). Hacmi küçük olan bir bölgede $c$'nin işareti serbesttir (@prop:eks-small-volume).
- $A$, $\bar U$ üzerinde sürekli ve $\partial U$ pürüzsüzse, her $f \in L^p(U)$, $p \ge n$, $p > 1$ için, $\partial U$ üzerinde $u = 0$ ile $Lu = f$'nin $W^{2,p}(U)$'da yalnız bir çözümü vardır (@thm:eks-solvability).
- Bir engel (@lem:eks-barrier) ve maksimum ilkesi şunu gösterir: $Q_3$'ün bir yerinde en çok $1$ olan bir $u \ge 0$ üst çözümü, $Q_1$'de ölçüsü en az $\mu$ olan bir küme üzerinde $M$'nin altındadır (@lem:eks-measure).
- Bir örtü lemması (@lem:eks-covering) bunu bütün ölçeklere taşır. Demek ki $|\{ u > t \} \cap Q_1|$, $t^{-\varepsilon}$ gibi azalır (@thm:eks-weak-harnack). $\frac{a_1}{a_0}$ büyükse üs küçük olmak zorundadır (@ex:eks-decay).
- Çözümler, yalnızca $n$, $a_0$ ve $a_1$'e bağlı sabitlerle, Harnack eşitsizliğini sağlar (@thm:eks-harnack) ve Hölder süreklidir (@thm:eks-holder).
- $F(D^2 u) = 0$'ın çözümlerinin farkları, sınırlı katsayılı doğrusal denklemleri çözer. Demek ki $C^2$ sınıfından çözümler için, $F$'nin dışbükeyliği olmadan, $C^{1,\gamma}$'da bir kestirim vardır (@prop:eks-c1-estimate).
- Bir ızgaranın dokuz noktası bir monoton şema için ancak ve ancak $a_{11}, a_{22} \ge |a_{12}|$ ise yeter. Bu, döndürülmüş bütün eksenler için ancak ve ancak özdeğerlerin oranı en çok $3 + 2 \sqrt2$ ise sağlanır (@prop:eks-nine-points). Pürüzsüz çözümler için hata $h^2$ mertebesindedir (@prop:eks-convergence). Ağırlıklar bir rastgele yürüyüşün olasılıklarını verir (@eq:eks-walk).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $A : D^2 u$ | a_ij katsayıları ile u'nun ikinci türevlerinin çarpımlarının toplamı | @sec:eks-opening |
| $\Gamma^+$ | bir fonksiyonun üst temas kümesi, yani bir düzlemin grafiğe yukarıdan değdiği noktalar | @sec:eks-abp |
| $C_n$ | Alexandrov maksimum ilkesinin 1/(n omega_n^(1/n)) sabiti, C_n olarak | @sec:eks-abp |
| $Q_l$ | merkezi 0 ve kenarı l olan kapalı küp, Q_l olarak | @sec:eks-measure |
| $Q_l(x_0)$ | merkezi x_0 ve kenarı l olan kapalı küp, Q_l(x_0) olarak | @sec:eks-measure |
| $\varphi$ | engel, yani Q_3 üzerinde en az 2 olan ve Q_1 dışında bir alt çözüm olan bir fonksiyon | @sec:eks-measure |
| $M$ | engelin en büyük değeri, ölçü kestirimindeki yükseklik | @sec:eks-measure |
| $\mu$ | Q_1'in, bir üst çözümün M'nin altında olduğu parçasının en küçük ölçüsü | @sec:eks-measure |
| $\varepsilon$ | bir üst çözümün büyük olduğu kümenin azalmasındaki üs | @sec:eks-covering |
| $\mathcal{S}$ | simetrik n x n matrislerin uzayı | @sec:eks-nonlinear |
| $F$ | simetrik bir matrisin bir fonksiyonu, tam doğrusal olmayan bir denklemin sol tarafı | @sec:eks-nonlinear |
| $F_{ij}$ | F'nin, matrisinin ij elemanına göre türevi, F_{ij} olarak | @sec:eks-nonlinear |
| $\delta_e^2 u$ | bir ızgara fonksiyonunun e yönündeki ikinci farkı | @sec:eks-computing |
| $w_e$ | bir fark şemasında e yönünün ağırlığı | @sec:eks-computing |
| $L_h$ | adımı h olan fark operatörü, L_h olarak | @sec:eks-computing |
