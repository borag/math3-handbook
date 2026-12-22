---
title: "C8'in N4 ve G4'ten hatırlattıkları"
source: content/C8-classical-mechanics/00-front/03-c8-recall.md
source_hash: "3da0965c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kitap, N4'ün, G4'ün ve kapanışının geri kalanının tanımladıklarını yeniden tanımlamaz. Bu sayfa kitabın hatırlattıklarını, her düşünce grubu için kısa bir paragrafla ve bölümlerin onları ilk kullandığı sırayla listeler. Her paragraf önceki ciltlerin etiketlerini verir, dolayısıyla tanımın ya da teoremin kendisini açabilirsiniz. Sayfa, kitap boyunca izlenen sistemlerle biter. Kısa bir Python programı bu sayfanın her sayısını kontrol etti.

## Bölüm 1'den itibaren kullanılanlar

**Akışlar ve ilk integraller.** N4, $\mathbf{f}$ yerel Lipschitz olduğunda $\mathbf{x}' = \mathbf{f}(\mathbf{x})$'in her başlangıç değeri için bir çözümü olduğunu ispatladı (@thm:exu-picard-lindelof). Çözümler $\varphi_t$ akışını oluşturur (@def:exu-flow, @thm:exu-flow); akışın eğrileri yörüngelerdir (@def:exu-orbit). Bir denge noktası $\mathbf{f}$'nin bir sıfırıdır (@def:foe-equilibrium). Bir ilk integral, $\nabla H \cdot \mathbf{f} = 0$ olan bir $H$ fonksiyonudur, dolayısıyla her çözüm boyunca sabittir (@def:exu-first-integral). Her bölüm bu sözcükleri kullanır.

**Kütle, hız ve periyot.** Okul ciltleri kütleyi (S4), dönen bir noktanın açısal hızını (@def:rad-angular-speed) ve periyodik bir fonksiyonun periyodunu (@def:wav-periodic) ölçer. Bölüm 1 bunları noktaların hareketi için kullanır.

**Kütle merkezi ve eylemsizlik momenti.** N2, yoğunluğu olan bir cismin kütle merkezini ve bir eksene göre eylemsizlik momentini tanımladı (@def:centre-of-mass, @def:moment-of-inertia). Bölüm 1 bir noktalar sisteminin kütle merkezini kullanır, Bölüm 6 ise momentlerden eylemsizlik tensörünü kurar.

**Korunumlu alanlar.** $\mathbf{F} = \nabla f$ olan bir $f$ fonksiyonu, yani bir potansiyeli, varsa $\mathbf{F}$ alanı korunumludur (@def:conservative-field). Eğrisel integralleri yalnızca uç noktalara bağlıdır (@thm:conservative-iff-path-independent). Bölüm 1 kuvveti $-\nabla U$ olarak alır ve toplam enerjinin sabit olduğunu ispatlar.

**Düzlemdeki korunumlu sistemler.** N4, $V$ potansiyel enerjisiyle $x'' = -V'(x)$ denklemini inceledi (@def:phpl-conservative). Enerji bir ilk integraldir (@thm:phpl-energy). Kapalı bir yörüngenin periyodunu bir integral verir (@prop:phpl-period), $V$'nin bir minimumu da bir merkezdir (@cor:phpl-minimum). Faz portresi, düzlemdeki bir sistemin yörüngelerini gösterir (@sec:lsys-planar). Ayırıcı eğri, bir eyere yakınsayan bir yörüngedir (@sec:phpl-portraits). Bölüm 1, 7 ve 10 sarkacı bu biçimde kullanır.

**Vektörel çarpım.** A1, $\mathbb{R}^3$'te $\mathbf{u} \times \mathbf{v}$'yi tanımladı (@def:cross-product). Bölüm 1 onunla $M = m \, \mathbf{x} \times \mathbf{x}'$ açısal momentumunu, Bölüm 6 ise bir katı cismin açısal hızını kurar.

**Konikler.** S24 elipsi iki odağıyla (@def:con-ellipse), dış merkezliği bir odak ve bir doğrultmanla (@def:fdx-conic) tanımladı; bir odağı kutupta olan bir koniğin $r = ep/(1 - e \cos\theta)$ kutupsal denklemini de verdi (@thm:plr-conic). Bölüm 1 Kepler yörüngesini bu biçimde bulur. Bölüm 3 sikloidi (@def:pmc-cycloid) ve parametrik eğrileri (@def:pmc-curve) kullanır.

**Runge-Kutta yöntemi.** N4, 4. mertebeden klasik yöntemi verdi (@alg:foe-rk4, @prop:dep-rk4-order). Bölüm 1, 2 ve 4'ün programları onu kullanır, Bölüm 8 ise onu simplektik yöntemlerle karşılaştırır.

## Bölüm 2'den itibaren kullanılanlar

**Altmanifoldlar ve seviye kümeleri.** $F$'nin bir $c$ regüler değeri, $F^{-1}(c)$'nin her noktasında $dF$'nin örten olduğu bir değerdir (@def:sie-regular-value). O zaman $F^{-1}(c)$ gömülü bir altmanifolddur (@def:sie-embedded-submanifold, @thm:sie-regular-level-set). $dF$'nin örten olmadığı bir nokta, pürüzsüz dönüşümün bir kritik noktasıdır (@def:sie-critical-point). Bölüm 2 kısıtlı bir sistemin konumlarını bir seviye kümesi yapar, Bölüm 10 ise integrallerin seviye kümelerini tor yapar.

**Lagrange çarpanları.** N2, kısıtlı bir problemin Lagrange çarpanlarını ve Lagrange fonksiyonunu tanımladı (@def:lagrange-multiplier) ve birden çok kısıt için çarpan kuralını ispatladı (@thm:lagrange-several-constraints). Lagrange fonksiyonu, Bölüm 2'nin Lagranjiyeni değildir. Bölüm 2 çarpanları kısıtların kuvvetleri olarak okur, Bölüm 3 ise onları kısıtlı varyasyonel problemler için kullanır.

**Teğet demet ve kotanjant demet.** $TM$ teğet demeti, $M$'nin bütün noktalarındaki hız vektörlerini içerir (@def:tgt-tangent-bundle). $T_p^*M$ kotanjant uzayı $T_pM$'nin dualidir ve elemanları kovektörlerdir (@def:tgt-cotangent-space). Bunlar $T^*M$ kotanjant demetini oluşturur (@def:tgt-cotangent-bundle). Bölüm 2'de Lagranjiyen $TQ$ üzerinde, Bölüm 7'de Hamilton fonksiyonu $T^*Q$ üzerinde yaşar.

**Metrikler ve Killing alanları.** Bir Riemann metriği, her teğet uzay üzerinde pürüzsüz bir iç çarpımdır (@def:tlie-riemannian-metric). Lie türevi, bir tensörün bir akış boyunca değişimini ölçer (@def:tlie-lie-derivative); bir Killing alanı ise metriği korur (@def:tlie-killing). Bölüm 2'nin kinetik enerjisi $Q$ üzerinde bir metriktir. Bölüm 3 onun uzunluklarını, Bölüm 5 ise Killing alanlarını kullanır.

**Frobenius teoremi.** Bir distribüsyonun iki alanının parantezi yine onun içindeyse distribüsyon involütiftir (@def:frb-involutive). Frobenius teoremi, bunun ancak ve ancak distribüsyon integrallenebilir ise geçerli olduğunu söyler (@def:frb-integrable, @thm:frb-frobenius). Bölüm 2 onu, hızlar üzerindeki kısıtları konumlar üzerindeki kısıtlardan ayırt etmek için kullanır; Bölüm 10 da onu yeniden kullanır.

## Bölüm 3'ten itibaren kullanılanlar

**Kritik noktalar ve dışbükey fonksiyonlar.** N2, $\mathbb{R}^n$'deki kritik noktaları (@def:critical-point) ve dışbükey fonksiyonları (@def:convex-function-rn) tanımladı ve ikinci türev testini verdi (@thm:second-derivative-test-rn). Bölüm 3, etkinin bir kritik noktasının ne zaman bir minimum olduğunu sorar. Bölüm 7 Legendre dönüşümü için dışbükeyliği, Bölüm 10 ise N2'nin simidini (@sec:surf-parametrized) kullanır.

## Bölüm 4'ten itibaren kullanılanlar

**Doğrusallaştırma.** Bir $\mathbf{p}$ denge noktasındaki doğrusallaştırma $\mathbf{y}' = D\mathbf{f}(\mathbf{p}) \mathbf{y}$'dir (@def:lzn-linearization). Hiperbolik bir denge noktasının yakınındaki portreyi belirler (@thm:lzn-hartman-grobman), ama bir merkezde belirlemez (@prop:lzn-center-fails). Bölüm 4 potansiyelin bir minimumunda, Bölüm 6 ise durağan bir dönmede doğrusallaştırır.

**Kararlılık.** N4, kararlı bir denge noktasını tanımladı (@def:lyap-stable) ve Lyapunov ile Chetaev'in teoremlerini ispatladı (@thm:lyap-stability, @thm:lyap-chetaev). $\mathbb{R}^{2m}$'deki bir Hamilton sistemini $\mathbf{x}' = J \nabla H(\mathbf{x})$ olarak tanımladı ve $H$'nin bir ilk integral olduğunu ispatladı (@def:lyap-hamiltonian, @prop:lyap-hamiltonian). Bölüm 4, 6 ve 7 ikisini de kullanır.

**Düzlemdeki doğrusal sistemler.** İz ve determinant, $\mathbf{x}' = A\mathbf{x}$'in orijininin türünü belirler (@thm:lsys-classification); merkez ve eyer bunun iki durumudur (@def:lsys-center, @def:lsys-saddle). Zorlanmış bir osilatörün genliğinin bir rezonans eğrisi vardır (@prop:lsys-resonance). Bölüm 4 ve 11 bu olguları kullanır.

**Floquet teorisi.** Periyodik bir doğrusal sistemin bir monodromi matrisi (@def:lvar-monodromy) ve Floquet çarpanları (@thm:lvar-floquet, @def:lvar-floquet-multiplier) vardır. Hill denklemi, iz $|\Delta| < 2$ koşulunu sağladığında kararlı, $|\Delta| > 2$ olduğunda kararsızdır (@thm:lvar-hill). Mathieu denkleminin bir kararlılık haritası vardır (@alg:lvar-mathieu-chart). Bölüm 4 bunları parametrik rezonans için kullanır.

**Simetrik matrisler.** Gerçek bir simetrik matrisin özvektörlerden oluşan ortonormal bir tabanı (@thm:spectral-real), yani esas eksenleri (@cor:principal-axes) vardır. Rayleigh bölümü en küçük ve en büyük özdeğerin arasında yer alır (@def:rayleigh-quotient, @thm:rayleigh). Bölüm 4 bunlarla normal modları, Bölüm 6 ise asal eylemsizlik momentlerini bulur.

**Doğrusal cebirin formları.** A2, simetrik bir formun imzasını tanımladı (@def:form-signature) ve alterne bir formun simplektik bir tabanı olduğunu, dolayısıyla rankının çift sayı olduğunu ispatladı (@def:form-symplectic-basis, @thm:form-symplectic-basis). Bölüm 4 imzayı, Bölüm 8 ise Darboux teoreminin doğrusal durumu için simplektik tabanı kullanır.

**Dalgalar.** S19 genliği ve sinüzoidi adlandırdı (@def:wav-amplitude, @def:wav-sinusoid). Bölüm 4 her normal modu bir sinüzoit olarak yazar.

## Bölüm 5'ten itibaren kullanılanlar

**Lie grupları.** G4, Lie gruplarını (@def:lgp-lie-group), Lie cebirlerini (@def:lgp-lie-algebra), tek parametreli alt grupları (@def:lgp-one-parameter-subgroup) ve üstel dönüşümü (@def:lgp-exponential) tanımladı. $G$'nin $M$ üzerindeki pürüzsüz bir etkisi (@def:lgp-smooth-action), Lie cebirinin her elemanını $M$ üzerinde bir alana, onun infinitezimal üretecine dönüştürür (@sec:lgp-actions). $SO(3)$'ün Lie cebiri, vektörel çarpımla birlikte $\mathbb{R}^3$'tür (@prop:lgp-so3-cross). Üstelini Rodrigues formülü verir (@prop:lgp-rodrigues) ve $S^3$, $SO(3)$'ü iki kez örter (@thm:lgp-su2-so3). Bölüm 5 momentum dönüşümlerini bunların üzerine kurar, Bölüm 6 ise katı cisimleri bunlarla döndürür.

## Bölüm 7'den itibaren kullanılanlar

**Faz uzayında hacim.** Varyasyonel denklem, bir çözüm boyunca doğrusallaştırmadır (@def:dep-variational). Liouville formülü $\det D\varphi_t$'yi diverjansın integralinin üsteli olarak verir (@thm:dep-liouville), dolayısıyla diverjansı sıfır olan bir akış hacmi korur (@prop:dep-volume). Bölüm 7 bundan Liouville teoremini ispatlar, Bölüm 8 ise varyasyonel denklemi yeniden kullanır.

**Formlar ve simplektik form.** G4, içsel çarpımı tanımladı (@def:dfm-interior-product) ve formlar üzerinde $\mathcal{L}_X = d \, i_X + i_X \, d$ Cartan formülünü ispatladı (@thm:dfm-cartan). $T^*M$ üzerinde totolojik 1-formu (@def:dfm-tautological-form) ve simplektik formu (@def:dfm-symplectic-form) kurdu. Hamilton vektör alanını $i_{X_H}\omega = dH$ belirler (@def:dfm-hamiltonian-field) ve alanın akışı $H$'yi ve $\omega$'yı korur (@thm:dfm-hamiltonian-flow). Bölüm 7, 8 ve 10 bu olgulara dayanır.

**İntegral.** Hacim formu, hiç sıfırı olmayan, derecesi en yüksek olan bir formdur (@def:stk-volume-form). Stokes teoremi $\int_M d\omega = \int_{\partial M} \omega$ der (@thm:stk-stokes). $H^1(T^2)$ de Rham grubunun tabanı $[d\theta], [d\varphi]$'dir (@def:drc-de-rham-group, @prop:drc-torus). Bölüm 7 Liouville hacmini, Bölüm 10 ise çevrimler üzerindeki integraller olarak etkileri kullanır.

**Vektör alanları ve akışlar.** G4, bir vektör alanının akışını kurdu (@def:vff-flow) ve kompakt bir manifold üzerindeki bir alanın tam olduğunu ispatladı (@def:vff-complete, @thm:vff-compact-complete). Simit üzerindeki Kronecker akışı, eğim irrasyonel olduğunda yoğundur (@prop:vff-kronecker). İki tam alanın parantezi ancak ve ancak akışları değişmeli ise sıfırdır (@def:vff-lie-bracket, @thm:vff-commuting-flows). Bir alanın sıfır olmadığı bir noktanın yakınında, bir harita onu $\partial/\partial x^1$ yapar (@thm:vff-flow-box). Bölüm 7, 8 ve 10 bu olguları kullanır.

## Bölüm 10'dan itibaren kullanılanlar

**Periyodik yörüngeler.** N4, periyodik yörüngeleri (@def:pbt-periodic-orbit) ve bir periyodik yörüngenin Poincaré dönüşümünü (@def:pbt-poincare-map) tanımladı. Bölüm 10 ve 11 bunları kullanır, Bölüm 11 ise darbeli rotorun Poincaré dönüşümünü çizer.

## Örnek sistemler

Kitap boyunca altı sistem izlenir.

- **Sarkaç** $H = p^2/2 - \cos q$. $\pi/2$ genliğiyle periyodu, $K = 1.854075$ olmak üzere $4K = 7.416299$'dur; küçük salınımlar için ise $2\pi = 6.283185$'tir. $p = \pm 2\cos(q/2)$ ayırıcı eğrisi 16 alanını sınırlar, dolayısıyla üzerindeki etki $16/(2\pi) = 8/\pi = 2.546479$'dur. Bölüm 1, 2, 3, 4, 7, 8, 10 ve 11 onu kullanır.
- **Harmonik osilatör** $H = (p^2 + q^2)/2$. Bütün hareketlerinin periyodu $2\pi$'dir. Bölüm 3, 4, 5, 7, 8, 9, 10 ve 11 onu kullanır.
- $GM = 1$ olan ve 1 uzaklığından, dik açıyla, 1.2 hızıyla başlayan **Kepler yörüngesi**. Enerjisi $E = -0.28$, yarı asal ekseni $a = -1/(2E) = 1.785714$ ve dış merkezliği $e = 0.44$'tür. Periyodu $2\pi a^{3/2} = 14.9933$'tür. Merkeze uzaklıkları $a(1 - e) = 1$'den $a(1 + e) = 2.571429$'a kadar değişir. Bölüm 1, 3, 5, 7, 8, 9 ve 10 onu kullanır.
- Kütleleri ve uzunlukları eşit olan ve $g/l = 1$ koşulunu sağlayan **çift sarkaç**. Konfigürasyon uzayı $T^2$ simididir. En alçak konumunun yakınında normal frekansları 0.765367 ve 1.847759'dur; bunlar $\nu^2 = 2 \mp \sqrt{2}$ denkleminin kökleridir. Bölüm 2, 4 ve 10 onu kullanır.
- Asal momentleri $(I_1, I_2, I_3) = (1, 2, 3)$ olan **serbest katı cisim**. Konfigürasyon uzayı $SO(3)$'tür. En küçük ve en büyük momentin eksenleri etrafındaki dönmeler kararlıdır. Orta eksen etrafındaki, açısal hızı 1 olan bir dönme kararlı değildir: küçük hatalar $0.577350 = 1/\sqrt{3}$ olmak üzere $e^{0.577350 \, t}$ gibi büyür. Bölüm 2, 6 ve 10 onu kullanır.
- **Küresel sarkaç**, yani yer çekimi altında bir küre üzerindeki bir nokta. Konfigürasyon uzayı $S^2$ küresidir; enerji ve düşey eksene göre $M_z$ açısal momentumu onun integralleridir. Bölüm 2, 5 ve 7 onu kullanır.
