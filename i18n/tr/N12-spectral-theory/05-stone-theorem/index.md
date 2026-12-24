---
title: "Fonksiyonel hesap ve Stone teoremi"
source: content/N12-spectral-theory/05-stone-theorem/index.md
source_hash: "c250d17c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

N8, ısı denklemini ve serbest Schrödinger denklemini $e^{-4\pi^2 t |\xi|^2}$ ve $e^{-4\pi^2 i t |\xi|^2}$ çarpanlarıyla çözer. Bölüm 4'e göre bunlar $H = -\Delta$ için $e^{-tH}$ ve $e^{-itH}$ operatörleridir. İkinciler üniter bir grup oluşturur; bu grubun altında bir Gauss fonksiyonu yayılır, normu ise aynı kalır (@fig:ston-opening).

::: figure fig:ston-opening {fig=n12-ston-opening width=0.95}
(a) $u = e^{-\pi x^2}$ ve $H = -\frac{d^2}{dx^2}$ için $|e^{-itH} u|^2$ yoğunluğu, $t = 0$, $0.1$, $0.2$ ve $0.4$ anlarında. (b) $\lVert e^{-itH} u \rVert^2 = 1/\sqrt 2$ alanı sabit kalır, genişlik ise neredeyse doğrusal büyür.
:::

Sınırsız fonksiyonlar için fonksiyonel hesaptan sonra Stone teoremi, her güçlü sürekli üniter grubun tek bir öz-eşlenik $A$ için $e^{itA}$ olduğunu gösterir. Demek ki öz-eşlenik operatörler, izdüşüm değerli ölçüler ve üniter gruplar birbirini belirler. Sonraki kısımlar öz tanım kümelerini bulur, $e^{-itA} x$'in uzun zamandaki davranışını $x$'in spektral tipiyle ilişkilendirir ve $e^{it(A + B)}$'ye çarpımlarla yaklaşır; bu da bölünmüş adım yöntemini verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sınırsız bir öz-eşlenik operatörün fonksiyonel hesabını kullanmak: fonksiyonların bileşkesini almak, limite geçmek, spektral dönüşümle spektrum bulmak, $A^s$ ve $e^{-tA}$ operatörlerini kurmak;
- güçlü sürekli bir üniter grubu tanımak, üretecini bulmak ve Stone teoremini ispatlamak;
- tanım kümesinin yoğun ve değişmez bir alt uzayının bir öz tanım kümesi olduğunu ispatlamak ve bunu ötelemelere, genleşmelere ve $-\Delta$'ya uygulamak;
- $e^{-itA} x$'in uzun zamandaki davranışını, Wiener teoremi ve RAGE teoremiyle, $x$'in spektral ölçüsüyle ilişkilendirmek;
- Trotter çarpım formülünü ispatlamak ve Schrödinger denkleminin çözümlerini Lie ve Strang bölünmüş adımlarıyla hesaplamak.

## Ön koşullar

Bölüm 4'ten: spektral teorem ve fonksiyonel hesap (@thm:spub-spectral, @prop:spub-integral, @lem:spub-image), ayrıca Laplasyen, momentum ve salınıcı (@prop:spub-laplacian, @ex:spub-momentum, @prop:spub-oscillator). Bölüm 1-3'ten: öz tanım kümeleri, öz-eşleniklik ölçütü ve spektral alt uzaylar (@def:ubd-core, @thm:sadj-basic-criterion, @thm:spbd-spectral-subspaces). N8'den: ısı ve Schrödinger denklemleri (@thm:fpde-heat, @thm:fpde-schrodinger). N7'den: Banach-Steinhaus teoremi (@thm:omap-banach-steinhaus) ve kompakt operatörler (@prop:fred-finite-rank-limit).

$\mathcal{H}$, $\langle x, y \rangle$ iç çarpımı $y$'ye göre doğrusal olan karmaşık bir Hilbert uzayıdır. $A$, izdüşüm değerli ölçüsü $E$, spektral ölçüleri $\mu_x$ ve rezolventi $R(z) = (z - A)^{-1}$ olan öz-eşlenik bir operatördür. Bir üniter grup, $A$ üreteciyle $U(t) = e^{itA}$ olarak yazılır; bir $H$ Hamilton operatörünün kuantum zaman evrimi ise $e^{-itH}$'dir. Fourier dönüşümü $\hat u(\xi) = \int u(x) e^{-2\pi i x \xi} \, dx$'tir.
