---
title: Bessel fonksiyonları
source: content/N23-special-functions-asymptotics-approximation/09-bessel-functions/index.md
source_hash: "10126ed0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir silindirdeki ısıyı, yuvarlak bir deliğin arkasındaki ışığı, bir davulun sesini ya da bir topun saçtığı bir dalgayı düşünün. Bu problemlerin her birinde doğal değişken, bir noktaya ya da bir eksene olan $r$ uzaklığıdır ve $r$'nin aynı fonksiyonları ortaya çıkar. Bunlar $J_\nu$ Bessel fonksiyonları ve akrabalarıdır. Sinüs ile kosinüsün bir tel için tuttuğu yeri çemberler için bunlar tutar. @fig:bsfn-drum onları iş başında gösteriyor.

::: figure fig:bsfn-drum {fig=n23-bsfn-drum width=0.9}
Yuvarlak bir davulun en düşük frekanstan yükseğe doğru ilk altı modu. Zar kesikli çizgiler üzerinde durgundur ve iki ton, her anda zıt yönlerde hareket eden parçaları gösterir. Her modun altında $(n, k)$ ve frekansın en düşük frekansa oranı vardır.
:::

Diferansiyel denklemler üzerine olan ilk cilt $J_\nu$ ile bir kuvvet serisi olarak karşılaştı. 0'daki bir kuvvet serisi, fonksiyonun uzakta ne yaptığını göstermez. Büyük $x$ için $J_0(x)$'in serisi, birbirini götüren çok büyük sayıların bir toplamıdır ve terimlerindeki hiçbir şey, $J_0$'ın aralarındaki uzaklık $\pi$'ye yakın olan sonsuz sayıda sıfırı olduğunu göstermez.

Bu bölüm $J_\nu(z)$'yi başka biçimlerde verir: bir doğru parçası, bir çember ve sonsuza giden bir yol üzerindeki integraller olarak ve sıfırlar üzerinden bir sonsuz çarpım olarak. Her biçim fonksiyonun bir yanını gösterir. İntegraller büyük $z$ için açılımı, umulabilecek kadar basit bir hata sınırıyla verir. Açılım sıfırları verir, önce kabaca, sonra bir asimptotik seriyle. Sıfırlar çarpımı ve tek bir sıfırın bile değerini kullanmadan $\sum j_{\nu,k}^{-2}$ toplamlarını verir. Sıfırlarla, bir disk üzerindeki bir fonksiyonu davulun modlarına açabiliriz. $J_\nu$'den argümanı ya da mertebeyi değiştirerek iki aile çıkar. $I_\nu$ ve $K_\nu$ modifiye fonksiyonları salınmak yerine büyür ve azalır, $j_n$ küresel fonksiyonları ise uzaydaki dalgalar içindir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- karmaşık mertebe ve argüman için $J_\nu$ ve $Y_\nu$ ile çalışmak ve Wronskiyenlerini hesaplamak;
- $J_\nu$'yü üç yolla bir integral olarak yazmak ve bir problemin gerektirdiği integrali seçmek;
- $\mathbb{R}^d$'de radyal bir fonksiyonun Fourier dönüşümünü bulmak;
- büyük $z$ için $J_\nu(z)$'nin Hankel açılımını vermek ve gerçek $\nu$ ile $x > 0$ için hatasını sınırlamak;
- $\nu > -1$ için $J_\nu$'nün sıfırlarının gerçek ve basit olduğunu ispatlamak, onları saymak ve yaklaşık değerlerini bulmak;
- çarpımdan, sıfırlar üzerindeki toplamları hesaplamak;
- $I_\nu$ ve $K_\nu$'yü kullanmak ve Airy fonksiyonunu $K_{1/3}$ ile yazmak;
- bir fonksiyonu bir Fourier-Bessel serisine açmak;
- bir düzlem dalgayı küresel dalgalara açmak;
- verilen $n$ ve $x$ için $J_n(x)$'in hesabında iyi bir yöntem seçmek.

## Ön koşullar

N1'den Newton yöntemi (@alg:newton), N2'den kapalı fonksiyon teoremi (@thm:implicit-function-two-variables) gerekir. N3'ten momentlerin sürekli bir fonksiyonu belirlediği teoremi (@prop:sw-moments) gerekir. N4'ten $J_\nu$'nün serisi ve indirgeme bağıntıları (@def:frob-bessel, @prop:frob-bessel-recurrence), Legendre polinomları (@def:frob-legendre-poly) ve Airy fonksiyonları (@eq:frob-ai-bi) gerekir. Bir alıştırma Sturm karşılaştırma teoremini (@thm:strm-comparison) kullanır.

N5'ten Cauchy teoremi (@thm:cint-simply-connected), [[identity-theorem]] (@thm:cif-identity), Weierstrass ve Liouville teoremleri (@thm:cif-weierstrass, @thm:cif-liouville) ve Hurwitz teoremi (@thm:argp-hurwitz) gerekir. Yansıma formülü ile beta integrali (@thm:gz-reflection, @prop:gz-beta-gamma) ve Hadamard çarpanlara ayırma teoremi (@thm:ent-hadamard) de gerekir. N6'dan baskın yakınsaklık (@thm:mct-dominated), Fubini teoremi (@thm:fub-fubini), Lebesgue integrali için temel teorem (@thm:ldiff-ftc) ve $\mathbb{R}^d$'de kutupsal koordinatlar (@thm:cvar-polar) gerekir. N7'den ortonormal aileler (@thm:hilb-parseval), N8'den Fourier dönüşümü gerekir. İki alıştırma Plancherel teoremini (@thm:plch-plancherel) ve Fourier serilerinin mutlak yakınsaklığını (@thm:fser-absolute-convergence) kullanır.

Bu cildin Bölüm 1'inden pozitif tam sayılarda [[digamma-function]], bir yarı doğru üzerindeki holomorf integraller (@lem:gmfn-parameter) ve Hankel integrali (@thm:gmfn-hankel) gerekir. Bölüm 5'ten [[asymptotic-expansion]] kavramı gerekir. Hiçbir ispat Bölüm 2, 3, 4, 6, 7 ya da 8'i kullanmaz.

$x > 0$ için $\ln x$ doğal logaritmadır. Karmaşık $z \ne 0$ için $\operatorname{Log} z = \ln |z| + i \operatorname{Arg} z$, $-\pi < \operatorname{Arg} z \le \pi$ ile esas logaritmadır ve $z^s = e^{s \operatorname{Log} z}$'dir. *Yarıklı düzlem* $\mathbb{C} \setminus (-\infty, 0]$'dır ve $\sqrt z = z^{1/2}$'dir. $j_{\nu,k}$ sayısı $J_\nu$'nün $k$ numaralı pozitif sıfırıdır ve $H_m = 1 + \frac12 + \dots + \frac1m$ bir harmonik sayıdır. Bir indisli $j_n$ fonksiyonu bir küresel Bessel fonksiyonudur (@def:bsfn-spherical).
