---
title: "Enerji yöntemleri ve teklik"
source: content/N9-partial-differential-equations/08-energy-methods/index.md
source_hash: "508ea2ea"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sıcak bir çubuk ile gerilmiş bir tel aynı biçimle başlar ve ikisinin de uçları $0$'da tutulur. Çubuk soğur ve biçimini unutur. Tel salınır, sürtünme yoksa sonsuza dek salınır. İkisini tek bir sayı ayırt eder. Çubuk için bu, $u^2$'nin integralidir ve düşer. Tel için kinetik ve elastik enerjinin toplamıdır ve değişmez (@fig:pne-opening).

::: figure fig:pne-opening {fig=n9-pne-opening width=0.75}
Uçlarda değerleri $0$ olmak üzere $(0, 1)$ aralığı üzerinde iki enerji; her biri $t = 0$'daki değerine bölünmüştür. Başlangıç $g(x) = \sin \pi x + \frac12 \sin 3\pi x$'tir. $u_t = u_{xx}$ ısı denklemi $\frac12 \int_0^1 u^2 \, dx$'i, $t = 0$'da $u_t = 0$ ile $u_{tt} = u_{xx}$ dalga denklemi ise $\frac12 \int_0^1 (u_t^2 + u_x^2) \, dx$'i verir.
:::

Böyle bir integral, $u$ için hiçbir formül bilinmediğinde, yalnızca denklemle izlenebilir. Verileri $0$ olan bir çözümün enerjisi $0$'dır, dolayısıyla kendisi $0$'dır. Demek ki problemin en çok bir çözümü vardır. Bu bölüm bu fikri üç model denklemin hepsi için ve hep aynı yolla kullanır: çarpın, kısmi integrasyon yapın ve işarete bakın.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Dirichlet, Neumann ve Robin problemleri için ve sınırlı bir küme üzerindeki ısı ve dalgalar için tekliği ispatlamak;
- Dirichlet integrali en küçük olan fonksiyonu bulmak ve böyle bir fonksiyonun ne zaman olmadığını söylemek;
- dalgaların her boyutta sonlu bir hızı olduğunu ve $\mathbb{R}^3$'teki Cauchy probleminin iyi konulmuş olduğunu ispatlamak;
- ısının ve sönümlü dalgaların azalmasını sınırlamak ve bir ısı akışının geçmişinin biricik olduğunu ispatlamak;
- bir fark şemasının koruduğu ya da yitirdiği enerjiyi bulmak.

## Ön koşullar

Bu kitaptan harmonik fonksiyonlar için maksimum ilkesi (Bölüm 3), Kirchhoff formülü ve sıçramalı şema (Bölüm 6), enerji uzayı ve Laplace operatörünün özdeğerleri (Bölüm 7) gerekir. Kısım 8.1, 8.4 ve 8.5, Bölüm 7'yi kullanmaz. N6'dan integral altında türev alma (@thm:mct-parameter-derivative) gerekir. N7'den Riesz-Fréchet teoremi (@thm:hilb-riesz-frechet) gerekir.

$U$, $n \ge 1$ olmak üzere $\mathbb{R}^n$'nin açık bir alt kümesidir. Dışa doğru birim normal $\nu$'yü ya da $\partial U$ üzerinde bir integral kullanıyorsak $U$ sınırlı ve $\partial U$ pürüzsüzdür. $n = 1$ için bu, birbirlerine uzaklıkları pozitif olan aralıkların sonlu bir birleşimi demektir ve $\partial U$ üzerindeki integral, uç noktalar üzerinden bir toplamdır. *$\bar U$ üzerinde $C^k$ sınıfından* şu demektir: $\bar U$'yu içeren bir açık küme üzerinde $C^k$ sınıfından. $\bar U \times [0, T]$ ve $\bar U \times (0, T]$ için aynı yolla $\mathbb{R}^{n+1}$'in bir açık alt kümesini alırız. @eq:plp-divergence diverjans teoremi böyle fonksiyonlar için geçerlidir. $\mathbb{R}^n \times [0, T]$ için ve $\Omega$ açık olmak üzere $\Omega \times [0, T]$ için Bölüm 6'nın uzlaşımını koruruz: $0 < t < T$ için türevler, $0 \le t \le T$ için sürekli fonksiyonlara genişler. Fonksiyonlar gerçek değerlidir; $\lVert \cdot \rVert$ ve $\langle \cdot, \cdot \rangle$, $L^2(U)$'nundur.
