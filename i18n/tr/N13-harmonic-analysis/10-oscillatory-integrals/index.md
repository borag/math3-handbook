---
title: "Salınımlı integraller ve durağan faz"
source: content/N13-harmonic-analysis/10-oscillatory-integrals/index.md
source_hash: "4a9523e7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$e^{i\lambda x^2}$ sayılarının modülü $1$'dir. Büyük $\lambda$ için bu sayılar hızlı döner ve $[-1, 1]$ üzerindeki integralleri küçüktür. Bu integral ne kadar küçüktür ve büyük kısmını aralığın hangi parçası verir?

@fig:hos-opening, kısmi integralleri karmaşık düzlemde bir eğri olarak gösteriyor. Eğri $x = 0$ yakınında hemen hemen düzdür ve iki uçta kıvrılarak dolanır.

::: figure fig:hos-opening {fig=n13-hos-opening width=0.8}
$-6 \le u \le 6$ için $\int_0^u e^{it^2} \, dt$ noktaları. Eğrinin hızı $1$'dir ve eğri gittikçe daha hızlı döner. $\pm \frac{\sqrt\pi}{2} \, e^{i\pi/4}$ noktalarının ikisinin de çevresinde dolanır. Bu noktalar arasındaki uzaklık $\sqrt\pi$'dir.
:::

$t = \sqrt\lambda \, x$ ile bu eğri $[-1, 1]$ üzerindeki integrali verir: integral yaklaşık $\sqrt{\pi/\lambda} \, e^{i\pi/4}$'tür. Bunun hemen hemen tümü, $x^2$'nin türevinin $0$ olduğu noktanın çevresinde, uzunluğu yaklaşık $\lambda^{-1/2}$ olan bir aralıktan gelir. Bu bölüm bunu doğru üzerinde ve $\mathbb{R}^n$'de kesinleştirir ve küreler, tam sayı noktaları ve maksimal fonksiyonlar için kullanır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- fazının hiçbir kritik noktası olmayan bir integralin $\frac1\lambda$'nın her kuvvetinden daha hızlı azaldığını göstermek;
- bir integrali van der Corput lemmasıyla sınırlamak;
- ana terimi kritik noktalardan hesaplamak;
- bir yüzey ölçüsünün Fourier dönüşümünün azalmasını bulmak;
- bir diskteki tam sayı noktalarını $O(R^{2/3})$ hatasıyla saymak;
- salınan operatörleri $L^2$ üzerinde sınırlamak;
- küreler için maksimal teoremi ispatlamak.

## Ön koşullar

N8'in Fourier dönüşümü ve Poisson toplama formülü (@thm:plch-plancherel, @thm:psum-lattice) ile $\mathbb{R}^n$'de değişken değiştirme gerekir. Bu kitaptan @thm:hmx-majorant, @thm:hip-marcinkiewicz ve @eq:hlp-cutoff ile verilen kesme fonksiyonları gerekir.

$\lambda$ harfi büyük bir pozitif parametredir. Pürüzsüz bir fonksiyonun her mertebeden türevi vardır ve $C_c^\infty(U)$, $U$ açık kümesinde kompakt destekli pürüzsüz fonksiyonların uzayıdır. Fourier dönüşümü $\hat f(\xi) = \int f(x) \, e^{-2\pi i x \cdot \xi} \, dx$'tir. $\mathbb{R}^n$ üzerindeki $g$ ve $t > 0$ için $g_t(x) = t^{-n} g(\frac xt)$ yazarız. Metin has olmayan integral demedikçe bütün integraller mutlak yakınsaktır. $C$ sabiti satırdan satıra değişebilir, ama hiçbir zaman $\lambda$'ya bağlı değildir.
