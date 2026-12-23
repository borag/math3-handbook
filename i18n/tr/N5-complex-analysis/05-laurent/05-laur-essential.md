---
title: Esaslı tekil noktalar
source: content/N5-complex-analysis/05-laurent/05-laur-essential.md
source_hash: "f8ed4da5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kaldırılabilir bir tekil noktanın yakınında bir fonksiyon sınırlı kalır, bir kutbun yakınında ise $\infty$'a gider. Esaslı bir tekil noktanın yakınında bunların hiçbiri olmaz ve çok daha fazlası doğrudur. Değerler her karmaşık sayıya yaklaşır.

## Casorati ve Weierstrass teoremi

Bu noktalar üzerine ilk sonuç **Casorati-Weierstrass teoremi**dir (Casorati-Weierstrass theorem).

::: theorem thm:laur-casorati-weierstrass (Casorati-Weierstrass teoremi)
$f$ fonksiyonunun $a$ noktasında bir esaslı tekil noktası olsun ve $f$, $D'(a, r)$ üzerinde holomorf olsun. O zaman $0 < s \le r$ olan her $s$ için $f(D'(a, s))$ değer kümesi $\mathbb{C}$ içinde yoğundur.
:::

::: proof
Tersini varsayalım. O zaman bir $s$, bir $w \in \mathbb{C}$ noktası ve bir $\varepsilon > 0$ vardır ve $D'(a, s)$ içindeki her $z$ için $|f(z) - w| \ge \varepsilon$ olur. $h = 1/(f - w)$ fonksiyonu $D'(a, s)$ üzerinde holomorftur ve $|h| \le 1/\varepsilon$ olur. @thm:laur-riemann-removable gereğince $a$, $h$ için kaldırılabilir bir tekil noktadır. $h$ fonksiyonunun $D'(a, s)$ üzerinde sıfırı yoktur, bu yüzden özdeş olarak $0$ değildir.

Genişletilmiş fonksiyonda $h(a) \ne 0$ ise $f = w + 1/h$ fonksiyonu $a$ yakınında holomorftur ve $a$, $f$ için kaldırılabilir bir noktadır. $h(a) = 0$ ise $h$ fonksiyonunun $a$ noktasında mertebesi sonlu bir $m$ olan bir sıfırı vardır. @prop:laur-reciprocal gereğince $f - w = 1/h$ fonksiyonunun $a$ noktasında mertebesi $m$ olan bir kutbu vardır. $f$ ile $f - w$ aynı esas kısma sahip olduğundan $f$ fonksiyonunun da vardır. Her iki durumda da $a$ bir esaslı tekil nokta değildir. Bu, varsayımla çelişir.
:::

::: lean thm:laur-casorati-weierstrass
:::

Teorem, @thm:laur-riemann-removable ve @thm:laur-pole-order ile birlikte tekil noktaları $a$ yakınında $|f|$ fonksiyonunun davranışına göre sınıflandırır. $f$, $a$ yakınında sınırlı ise $a$ kaldırılabilir bir noktadır. $|f(z)| \to \infty$ ise $a$ bir kutuptur. $z \to a$ iken $f(z)$ için $\mathbb{C} \cup \{\infty\}$ içinde limit yoksa $a$ esaslıdır.

## $e^{1/z}$ fonksiyonu

$e^{1/z}$ için yoğunluktan çok daha fazlası doğrudur. Sıfırdan farklı her değer, $0$ merkezli her delinmiş diskte, hem de sonsuz kez alınır.

::: example ex:laur-exp-values ($e^{1/z}$ fonksiyonunun $0$ yakınındaki değerleri)
$w \ne 0$ olsun. $e^{1/z} = w$ denklemi, bir $k$ tam sayısı için $1/z = \operatorname{Log} w + 2\pi i k$ olduğunda sağlanır (@def:cps-principal-log). Çözümler şunlardır:
$$ z_k = \frac{1}{\operatorname{Log} w + 2\pi i k} , \qquad |z_k| \le \frac{1}{2\pi |k| - \pi} \quad (k \ne 0) , $$
çünkü $|\operatorname{Im} \operatorname{Log} w| \le \pi$ olur. Bu noktalar $0$'a yakınsar, bu yüzden her $D'(0, s)$ delinmiş diski bunlardan sonsuz çoğunu içerir. $e^{1/z} \ne 0$ olduğundan $0$ değeri hiçbir zaman alınmaz.
:::

@fig:laur-essential, $|e^{1/z}|$ fonksiyonunun her pozitif değeri $0$ yakınında neden aldığını gösteriyor. $z = x + iy$ için $|e^{1/z}| = e^{\operatorname{Re}(1/z)}$ ve $\operatorname{Re}(1/z) = x/(x^2 + y^2)$ olur. $t \ne 0$ için $\operatorname{Re}(1/z) = t$ seviye kümesi, $0$ noktası çıkarılmış $|z - \frac{1}{2t}| = \frac{1}{2|t|}$ çemberidir. Bu çemberlerin her biri $0$'dan geçer. Sanal eksen üzerinde $|e^{1/z}| = 1$ olur.

::: figure fig:laur-essential {fig=n5-laur-essential width=0.5}
$t = \pm 1, \pm 2, \pm 4$ için $|e^{1/z}| = e^t$ olan eğriler ve $t = 0$ olan sanal eksen. Bunlar $0$'dan geçen, sanal eksene teğet, merkezleri $\frac{1}{2t}$ ve yarıçapları $\frac{1}{2|t|}$ olan çemberlerdir. $t > 0$ olan çemberler sağda yer alır. $0$ merkezli her delinmiş disk bunların hepsiyle kesişir.
:::

@fig:laur-casorati, $e^{1/z}$ fonksiyonunun verilen iki değeri aldığı noktaları gösteriyor. $2i$ değerine ait noktalar @fig:laur-essential içindeki $\operatorname{Re}(1/z) = \ln 2$ çemberi üzerindedir. $-1$ değerine ait noktalar ise sanal eksen üzerindedir.

::: figure fig:laur-casorati {fig=n5-laur-casorati width=0.5}
$1 \le |k| \le 8$ için $e^{1/z_k} = 2i$ olan $z_k$ noktaları (dolu noktalar) ve $e^{1/z_k} = -1$ olan noktalar (boş noktalar), ayrıca $|z| = 0.1$ ve $|z| = 0.05$ çemberleri ile $\operatorname{Re}(1/z) = \ln 2$ çemberinin bir yayı. $e^{1/z} = -1$ olan noktalar sanal eksen üzerindeki $1/((2k + 1)\pi i)$ noktalarıdır. $0$ merkezli her disk, sonlu sayıda nokta dışında bütün noktaları içerir.
:::

## Picard teoremi

1879 ve 1880 yıllarında Émile Picard, $e^{1/z}$ örneğinin genel durumu gösterdiğini ispatladı. Teoremini ispatsız veriyoruz. İspatlar, bu kitabın kurmadığı araçlar gerektirir. Modüler fonksiyon ya da Bloch ve Montel teoremleri bunlara örnektir.

::: theorem thm:laur-picard (Picard'ın büyük teoremi) {lean="none: the great theorem of Picard is not in Mathlib"}
$f$ fonksiyonunun $a$ noktasında bir esaslı tekil noktası olsun. O zaman $a$ merkezli ve $f$ fonksiyonunun holomorf olduğu her delinmiş diskte $f$, en çok bir istisna dışında her karmaşık değeri sonsuz kez alır.
:::

$e^{1/z}$ fonksiyonu $0$ değerini almaz, bu yüzden bir istisna olabilir. İlgili bir önerme Picard'ın küçük teoremidir: sabit olmayan bir tam fonksiyon, en çok bir istisna dışında her karmaşık değeri alır. $e^z$ fonksiyonu $0$ değerini almaz. @exr:laur-little-picard, Bölüm 11'deki bir çarpanlara ayırma teoremiyle küçük teoremi sonlu mertebeden tam fonksiyonlar için ispatlar.

::: check chk:laur-essential
1. $e^{1/z} = 1$ olan bütün $z$ değerlerini ve bunlardan $|z| < 0.01$ olanları bulun.
2. $f$ fonksiyonunun $a$ noktasında bir esaslı tekil noktası olsun. $z_n \to a$ ve $f(z_n) \to 0$ olan $z_n$ noktalarının var olduğunu gösterin.
3. $\sin(1/z)$ fonksiyonunun $0$ noktasında bir esaslı tekil noktası olduğunu gösterin ve $z_n \to 0$ iken $\sin(1/z_n) = 2$ olan $z_n$ noktalarını bulun.
:::
