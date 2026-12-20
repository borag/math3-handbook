---
title: "Doğrusal çok adımlı yöntemler ve Dahlquist denklik teoremi"
source: content/C1-numerical-analysis/11-multistep-methods/index.md
source_hash: "c92016dd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açık 2 adımlı
$$ y_{n + 2} + 4 y_{n + 1} - 5 y_n = h (4 f_{n + 1} + 2 f_n) $$
yönteminin mertebesi 3'tür; bu, mertebesi 2 olan Adams-Bashforth yönteminden bir fazladır ve maliyeti aynıdır: adım başına $f$'nin bir kez değerlendirilmesi. İkisini de $y' = y$, $y(0) = 1$ problemi üzerinde $t = 1$'e kadar çalıştırın; $y_1$ başlangıç değerini bir Runge-Kutta adımından alın. Hatalar @fig:lmm-opening içindeki resimdedir. $h = 0.025$ için ikinci mertebeden yöntemin $t = 1$ anındaki hatası $6.8 \cdot 10^{-4}$'tür. Üçüncü mertebeden yöntemin hataları ise $h = 0.1$, $0.05$ ve $0.025$ için $2.8$, $1.6 \cdot 10^{6}$ ve $9.3 \cdot 10^{18}$'dir. Adım küçüldükçe bu yöntemin hatası büyür.

::: figure fig:lmm-opening {fig=c1-lmm-opening width=0.8}
$y' = y$, $y(0) = 1$ problemi için $[0, 1]$ aralığındaki hata: yukarıdaki mertebesi 3 olan açık 2 adımlı yöntemle $h = 0.1$, $0.05$ ve $0.025$ için (vurgu rengi) ve mertebesi 2 olan Adams-Bashforth yöntemiyle $h = 0.025$ için (siyah). Ölçek logaritmiktir. Adım her yarıya indiğinde mertebesi 3 olan yöntem daha kötüleşir; $t = 1$ anında hatası $9.3 \cdot 10^{18}$'e ulaşır.
:::

Çok adımlı bir yöntem, bir sonraki değeri önceki birkaç değerden hesaplar. Bu, $f$ değerlendirmelerinden tasarruf sağlar; ancak yöntem artık $k$. mertebeden bir indirgeme bağıntısıdır ve bir indirgeme bağıntısının büyüyen çözümleri olabilir. Yukarıdaki mertebesi 3 olan yöntemin böyle bir çözümü vardır: $-5$'in kuvvetleri. Her yuvarlama hatası ve her yerel hata bunun bir kopyasını başlatır. Dolayısıyla küçük bir yerel hata yetmez. Yöntem aynı zamanda sıfır kararlı olmalıdır: katsayılarından kurulan bir polinomun kökleri kapalı birim diskin içinde olmalıdır. Dahlquist 1956'da tutarlılık ile sıfır kararlılığın birlikte yakınsamaya denk olduğunu ve sıfır kararlılığın mertebeyi sınırladığını ispatladı. Bu iki teorem bölümün merkezidir.

Önce Adams yöntemlerini interpolasyondan kuracak ve onları öngörücü ve düzeltici olarak eşleyeceğiz. Sonra genel doğrusal çok adımlı yöntemi inceleyeceğiz: katsayılarından elde edilen mertebesini, geriye doğru türev formüllerini, tutarlılığı, doğrusal fark denklemlerinin çözümlerini ve sıfır kararlılığı. Denklik teoremini eksiksiz, mertebe engelini ise küçük $k$ için ispatlayacağız. Bölüm, Adams yöntemlerinin Bölüm 10'daki Runge-Kutta çiftiyle yarıştığı Kepler problemiyle biter.

Programlar `examples/C1/multistep/` içindedir, şekil programları ise `figs/C1/` içindedir. Bölüm 12, bu bölümdeki geriye doğru türev formüllerinin ilk tercih olduğu katı problemlerle devam eder.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Adams-Bashforth, Adams-Moulton ve geriye doğru türev formüllerinin katsayılarını bir interpolasyon polinomundan türetmek;
- bir öngörücü-düzeltici çifti çalıştırmak ve yerel hatasını Milne tekniğiyle kestirmek;
- doğrusal çok adımlı bir yöntemin mertebesini ve hata sabitini katsayılarından hesaplamak;
- tutarlılığı ve kök koşulunu iki karakteristik polinomdan kontrol etmek;
- sabit katsayılı bir doğrusal fark denklemini, katlı kökler olduğunda da çözmek;
- doğrusal çok adımlı bir yöntemin ancak ve ancak tutarlı ve sıfır kararlı ise yakınsak olduğunu ve global hatasının $h^{p}$ büyüklüğünde olduğunu ispatlamak;
- birinci Dahlquist engelini ifade etmek ve $k \le 2$ için ispatlamak;
- bir çok adımlı kodun ne zaman bir Runge-Kutta kodundan üstün olduğuna karar vermek.

## Ön koşullar

Bölüm 10'dan şunları bilmeniz gerekir: @eq:osm-ivp biçimindeki [[initial-value-problem|başlangıç değer problemleri]] ve [[lipschitz-condition|Lipschitz koşulu]], [[local-truncation-error|yerel kesme hatası]], tek adımlı yöntemlerin [[order-of-a-method|mertebesi]] ve [[consistent-method|tutarlılığı]] (@sec:osm-one-step), [[discrete-gronwall-lemma|ayrık Gronwall lemması]] (@lem:osm-discrete-gronwall), [[classical-runge-kutta-method|klasik Runge-Kutta yöntemi]] ve Dormand-Prince çifti (@sec:osm-step-control). Ayrıca [[implicit-euler-method|kapalı Euler]] ve [[trapezoidal-method|yamuk yöntemlerini]], bunların sabit nokta yinelemesi ve Newton yöntemiyle çözümünü de bilmelisiniz (@sec:osm-implicit). Bölüm 3'ten [[lagrange-basis|Lagrange biçiminde]] polinom interpolasyonunu (@eq:itp-lagrange) ve hatasını (@thm:itp-error), A2'den [[companion-matrix|eşlik matrisini]] (@def:rcf-companion) ve [[jordan-form|Jordan biçimini]] (@thm:jor-existence), N1'den Taylor teoremini ve [[uniform-continuity|düzgün sürekliliği]] bilmeniz gerekir.
