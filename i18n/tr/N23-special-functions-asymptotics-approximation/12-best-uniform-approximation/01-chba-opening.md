---
title: Üstel fonksiyon için en iyi doğru
source: content/N23-special-functions-asymptotics-approximation/12-best-uniform-approximation/01-chba-opening.md
source_hash: "24ed8ca7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Üç işaret

$[-1, 1]$ üzerinde $e^x$'e en iyi yaklaşan doğruyu arıyoruz. Grafik dışbükeydir, dolayısıyla iyi bir doğru onu iki kez keser. O zaman $e^x - c - sx$ hatası iki uçta en büyüktür ve en küçük değerini bunların arasında alır.

Kirişin eğimini, $s = \frac{e - e^{-1}}{2} = \sinh 1$'i alın. O zaman $-1$'deki ve $1$'deki hatalar eşittir ve ikisi de $\cosh 1 - c$'dir. $e^x - s$ türevi $t = \ln s = 0.161439$'da sıfırdır ve orada hata $s - c - s \ln s$'dir. $c$'yi, iki sayı yalnızca işaretçe farklı olacak biçimde seçeriz:
$$ c = \tfrac12 \big( \cosh 1 + s - s \ln s \big) = 1.264279 , \qquad d = \cosh 1 - c = \tfrac12 \big( e^{-1} + \sinh 1 \ln \sinh 1 \big) = 0.278802 . $$
Hata $-1$, $t$, $1$ noktalarında $d$, $-d$, $d$ değerlerini alır ve $-d$ ile $d$ arasında kalır.

Başka bir $q$ doğrusu daha iyi olabilir mi? $p(x) = c + sx$ olsun ve üç noktada $|e^x - q(x)| < d$ olduğunu varsayalım. O zaman $q - p = (e^x - p) - (e^x - q)$, orada $e^x - p$'nin işaretlerini, yani $+$, $-$, $+$ işaretlerini alır. Bir doğru bunu yapamaz. Demek ki $p$ en iyi doğrudur ve $E_1(e^x) = 0.278802$'dir.

Bu kısa ispat üç olgu kullandı: üç noktada dönüşümlü işaretli bir hata, hatanın oradaki büyüklüğü ve doğruların bir özelliği. 0 olmayan bir doğrunun en çok bir sıfırı vardır. $\mathcal{P}_n$ için aynı ispat $n + 2$ noktayla geçerlidir. @fig:chba-exponential şeklindeki dört noktayla $E_2(e^x) = 0.0450174$ verir.

## Sorduklarımız

N3, bir en iyi polinomun var olduğunu (@prop:sw-best-exists) ve hatasının ekstrem değerlerini dönüşümlü işaretlerle aldığını (@thm:sw-equioscillation) ispatlar. Geriye üç soru kalır.

1. *En iyi yaklaşım bir tane midir?* Polinomlar için öyledir ve @exr:sw-unique alıştırmasında bunun bir ispatı vardır. $[0, 1]$ üzerinde $x$'in katları için ise, sonraki kısımda gösterdiğimiz gibi, öyle değildir. Hangi uzaylarda bu özellik vardır?
2. *Dönüşümlü işaretler yalnızca polinomlara mı özgüdür?* Bir doğrunun az sayıda sıfırı olmasını ve $[-1, 1]$'in bir sıralaması olmasını kullandık. Bir çember üzerindeki trigonometrik polinomların ve üstel fonksiyonların toplamlarının da az sayıda sıfırı vardır.
3. *En iyi yaklaşım nasıl hesaplanır?* Doğru kolaydı, çünkü hatanın nerede ekstrem olduğunu biliyorduk. Genel olarak noktaları ve polinomu birlikte bulmak gerekir. N3'te bunun için bir algoritma vardır (@alg:sw-remez), ama yakınsadığının ispatı yoktur.

Haar birinci soruyu 1918'de sıfırlar üzerine bir koşulla cevapladı [@haar1918]. Bununla başlıyoruz.

::: check chk:chba-opening
1. $[-1, 1]$ üzerinde $e^x$ için en iyi doğrunun eğimi neden kirişin eğimidir?
2. Bir $q$ doğrusunun hataları, $[-1, 1]$'in $x_0 < x_1 < x_2$ olan üç noktasında $0.3$, $-0.25$, $0.27$'dir. Bu size $E_1(e^x)$ hakkında ne söyler?
:::
