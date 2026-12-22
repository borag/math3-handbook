---
title: Fonksiyon dizileri ve serileri
source: content/N1-calculus/14-function-series/index.md
source_hash: "754cea1c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 4'te sonsuz sayıda sayıyı topladık. Bu bölümde sonsuz sayıda fonksiyonu toplarız. İlk örnek geometrik seridir: $|x| < 1$ olan her $x$ için
$$ 1 + x + x^2 + x^3 + \cdots = \frac{1}{1 - x} , $$
yani polinomların bir toplamı yeni bir fonksiyon verir. Bölüm 15 bu fikirden kuvvet serilerini kurar, Bölüm 16 ise $\exp$, $\sin$ ve $\cos$ fonksiyonlarını bu tür toplamlar olarak tanımlar. Bundan önce, terimlerin hangi özelliklerinin toplama geçtiğini bilmemiz gerekir. Cevap “hepsi” değildir. @fig:fs-xn-pointwise, $[0, 1]$ üzerinde $x^n$ kuvvetlerini gösteriyor. Bunların her biri süreklidir ve her noktada bir limitleri vardır, ama limit fonksiyonu $x = 1$ noktasında sıçrar.

::: figure fig:fs-xn-pointwise {fig=n1-xn-pointwise width=0.8}
$n = 1, 2, 4, 8, 32$ için $[0, 1]$ üzerinde $x^n$ fonksiyonlarının grafikleri. Her $x < 1$ noktasında değerler 0'a yakınsar; $x = 1$ noktasında hepsi 1'dir. Limit fonksiyonu $[0, 1)$ üzerinde 0, 1 noktasında 1'dir (kalın gri doğru ve dolu nokta). $n$ ne kadar büyükse grafik, 1'e yükselmeden önce 0'ın yakınında o kadar uzun kalır.
:::

Bölüm önce “bir fonksiyon dizisi yakınsar” ifadesini iki biçimde kesinleştirir. Noktasal yakınsaklık her seferinde tek bir noktaya bakar ve sürekliliği, integralleri ve türevleri kaybeder. Düzgün yakınsaklık bütün noktalarda aynı anda işleyen tek bir $N$ ister ve sürekliliği ile integralleri korur. Türevler için türevlerin düzgün yakınsaklığı gerekir. Weierstrass M-testi, bir sayı serisinden bir fonksiyon serisinin düzgün yakınsaklığını verir. Onunla hiçbir noktada türevi olmayan sürekli bir fonksiyon kurarız. Son kısım, $[a, b]$ üzerindeki her sürekli fonksiyonun polinomların düzgün limiti olduğunu Bernstein polinomlarıyla ve onları hesaplayan bir algoritmayla ispatlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir fonksiyon dizisinin noktasal limitini bulmak ve $\lVert f_n - f \rVert_D$ düzgün normuyla yakınsaklığın düzgün olup olmadığına karar vermek: bir sınırla ya da limitten uzak kalan noktalarla;
- sürekli fonksiyonların düzgün limitinin sürekli olduğunu ispatlamak ve monoton yakınsaklıktan düzgün yakınsaklık elde etmek için Dini teoremini kullanmak;
- teoremlerin koşulları altında bir limit ile bir integralin, bir limit ile bir türevin yerini değiştirmek ve koşullar sağlanmadığında karşı örnekler vermek;
- bir fonksiyon serisinin düzgün yakınsaklığını Weierstrass M-testiyle, bir kısmi toplamın hatası için bir sınırla birlikte ispatlamak;
- Takagi fonksiyonunun neden sürekli olduğunu ve hiçbir noktada türevi olmadığını açıklamak;
- Bernstein polinomlarını de Casteljau algoritmasıyla hesaplamak ve onlarla Weierstrass yaklaşım teoremini ispatlamak.

## Ön koşullar

Bölüm 2 ve 3'ten dizilerin limitlerini (@def:sequence-limit), limitlerin katı olmayan eşitsizlikleri koruduğunu (@prop:limit-preserves-le), Cauchy dizilerini ve Cauchy ölçütünü (@thm:cauchy-criterion) ve Bolzano-Weierstrass teoremini (@thm:bolzano-weierstrass) bilmeniz gerekir. Bölüm 4'ten sayı serilerini (@def:series-converges), geometrik seriyi (@prop:ser-geometric), karşılaştırma testini (@thm:comparison-test) ve seriler için Cauchy ölçütünü (@prop:ser-cauchy) bilmeniz gerekir. Bölüm 5 ve 6'dan sürekliliği (@def:continuous-at, @cor:cont-sequential), uç değer teoremini (@thm:extreme-value) ve düzgün sürekliliği (@def:uniformly-continuous, @thm:heine-cantor) bilmeniz gerekir. @sec:fs-integrals-derivatives, Bölüm 7'deki türevi (@def:derivative), Bölüm 10'daki Riemann integralini (@def:riemann-integral) ve Bölüm 11'deki analizin temel teoremini (@thm:ftc-first, @thm:ftc-second) kullanır. $\sin$ ve $\cos$ fonksiyonları yalnızca örneklerde geçer; onları Bölüm 16 tanımlar.
