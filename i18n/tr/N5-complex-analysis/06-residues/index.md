---
title: Rezidü teoremi ve gerçek integraller
source: content/N5-complex-analysis/06-residues/index.md
source_hash: "2e4c721c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yalıtılmış bir tekil nokta yakınında holomorf bir fonksiyonun Laurent serisi vardır. Fonksiyonun bu noktanın çevresindeki küçük bir çember üzerindeki integrali, serinin yalnızca bir katsayısını, yani $1/(z - a)$ teriminin katsayısını korur. Bu sayı rezidüdür. Rezidü teoremi şunu söyler: kapalı bir eğri boyunca integral, içerideki rezidülerin toplamının $2\pi i$ katıdır ve her rezidü eğrinin indisiyle sayılır. Böylece bir integral, cebirle bulunan birkaç sayının toplamına dönüşür.

Teorem, N1 yöntemlerinin ulaşamadığı gerçek integraller ve toplamlar için bir araçtır. @fig:res-opening ilk örneği gösteriyor. $1/(1 + x^4)$ fonksiyonunun gerçek sayı doğrusu üzerindeki integrali büyük bir yarım çemberle kapatılır. Bu yarım çember dört kutuptan ikisini içine alır. Yarım çember üzerindeki integral $0$'a yakınsar ve iki rezidü $\pi/\sqrt2$ değerini verir.

::: figure fig:res-opening {fig=n5-res-opening width=0.55}
$[-R, R]$ aralığını ve ardından $C(0, R)$ çemberinin üst yarısını izleyen kapalı eğri (burada $R = 2$) ve $\frac{1}{1 + z^4}$ fonksiyonunun dört kutbu $e^{i\pi(2k+1)/4}$. $e^{i\pi/4}$ ve $e^{3i\pi/4}$ kutupları içeridedir ve rezidüleri $-\frac14 e^{i\pi/4}$ ile $-\frac14 e^{3i\pi/4}$'tür. Toplamın $2\pi i$ katı $\frac{\pi}{\sqrt2} \approx 2.2214$ eder. Bu, $\frac{1}{1 + x^4}$ fonksiyonunun $\mathbb{R}$ üzerindeki integralidir.
:::

Bölüm önce rezidüleri tanımlar ve kutuplardaki rezidüleri hesaplayan kuralları verir. Sonra rezidü teoremini, Bölüm 3'teki Cauchy teoreminin genel biçiminden ispatlar. Sonraki kısımların her biri, bir tür kapalı eğriyle bir tür gerçek integrali ele alır. Bir trigonometrik fonksiyonun tam bir periyodu birim çemberle, rasyonel fonksiyonlar yarım çemberlerle çözülür. Fourier integralleri Jordan lemmasını ve girintili eğrileri kullanır, kuvvetler ve logaritmalar ise anahtar deliği konturunu kullanır. Sonra bütün tam sayılarda kutupları olan bir fonksiyon, serilerin toplamlarını rezidülere dönüştürür ve $\sum 1/n^2 = \pi^2/6$ sonucunu verir. Son kısım Fresnel integrallerini bir daire dilimiyle hesaplar ve bir kontur yönteminin ne zaman işe yaramadığını açıklar.

Bölümün programı rezidüleri küçük bir çember üzerinde yamuk kuralıyla hesaplar ve her değeri doğrudan bir sayısal integrasyonla kontrol eder.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- basit kutuplarda, yüksek mertebeden kutuplarda ve sonsuzda rezidüleri hesaplamak;
- rezidü teoremini ifade edip ispatlamak ve kapalı eğriler boyunca integralleri rezidülerden hesaplamak;
- ek yayların yok olmasını sağlayan kestirimlerle trigonometrik integralleri, rasyonel fonksiyonların integrallerini ve doğru üzerindeki Fourier integrallerini hesaplamak;
- doğru üzerindeki kutuplar, kuvvetler ve logaritmalar için girintili ve anahtar deliği konturlarını kullanmak;
- $\pi \cot \pi z$ ile $\sum 1/(n^2 + b^2)$ ve $\sum 1/n^2$ gibi serileri toplamak ve değerleri sayısal olarak kontrol etmek.

## Ön koşullar

N1'den has olmayan integraller (@def:improper-integral, @prop:improper-comparison), Gauss integrali (@thm:gaussian-integral) ve basit kesirler (@thm:partial-fractions) gerekir. Bölüm 3'ten [[contour-integral]], [[length-estimate]] (@thm:cint-estimate), [[index-of-curve]] (@def:cint-index) ve [[cauchy-theorem|Cauchy teoreminin]] genel biçimi (@thm:cint-general) gerekir. Bölüm 2'den logaritmanın dalları ve kuvvetler (@def:cps-branch-log, @def:cps-power) gerekir. Bölüm 4'ten integral formülü (@thm:cif-general-formula), Bölüm 5'ten Laurent serileri ve kutuplar (@thm:laur-laurent, @def:laur-pole, @def:laur-principal-part) gerekir.
