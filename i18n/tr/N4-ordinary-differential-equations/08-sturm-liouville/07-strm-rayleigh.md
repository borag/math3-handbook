---
title: Rayleigh bölümü
source: content/N4-ordinary-differential-equations/08-sturm-liouville/07-strm-rayleigh.md
source_hash: "05805493"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Simetrik bir matris için en küçük özdeğer, @thm:rayleigh gereğince Rayleigh bölümünün minimumudur. Rayleigh aynı fikri, sesle ilgili kitabındaki teller ve plakalar için kullandı. En düşük modun biçimine dair bir tahmin, onun frekansı için bir üst sınır verir ve iyi bir tahmin iyi bir sınır verir. Bu kısım ilkeyi Sturm-Liouville problemleri için ispatlar ve farklı katsayılı problemleri karşılaştırmak için kullanır.

## Rayleigh bölümü

$y(a) = y(b) = 0$ Dirichlet koşulları için, $[a, b]$ üzerinde sürekli, parçalı olarak $C^1$ sınıfından, $0$ olmayan ve $a$ ile $b$ noktalarında sıfır olan bir fonksiyona kabul edilebilir diyoruz. Böyle bir fonksiyonun Rayleigh bölümü şudur:
$$ R[y] = \frac{\displaystyle \int_a^b \big( p \, y'^2 + q \, y^2 \big) \, dt}{\displaystyle \int_a^b w \, y^2 \, dt} . $$ {#eq:strm-rayleigh}
$\lambda$ özdeğerine sahip bir $\varphi$ özfonksiyonu için kısmi integrasyon $\int (p \varphi'^2 + q \varphi^2) \, dt = \int \varphi \, L \varphi \, dt = \lambda \int w \varphi^2 \, dt$ verir, çünkü $p \varphi' \varphi$ sınır terimi iki uçta da sıfırdır. Dolayısıyla $R[\varphi] = \lambda$ olur. Pay, $y$ biçimindeki telin enerjisidir. Payda ise, $\omega^2$ çarpanı farkıyla, telin bu moddaki kinetik enerjisidir. Kabul edilebilir bir $y$'nin ikinci türevi olmak zorunda değildir: @fig:strm-expansion içindeki çadır kabul edilebilirdir.

::: theorem thm:strm-rayleigh (Rayleigh ilkesi)
Düzgün bir Sturm-Liouville problemi ele alalım.

1. Dirichlet koşullarıyla, her kabul edilebilir $y$ için $R[y] \ge \lambda_1$ olur. Eşitlik tam olarak ilk özfonksiyon $\varphi_1$'in katlarında sağlanır.
2. @eq:strm-conditions biçimindeki her koşul çifti için, $y \ne 0$ fonksiyonu $C^2$ sınıfından olsun, koşulları sağlasın ve $j < k$ için $\langle y, \varphi_j \rangle_w = 0$ olsun. O zaman $\int_a^b y \, L y \, dt \ge \lambda_k \| y \|_w^2$ olur. Eşitlik tam olarak $\varphi_k$'nin katlarında sağlanır.
:::

::: proof
Madde 1. @thm:strm-oscillation gereğince $\varphi_1$'in $(a, b)$ içinde sıfırı yoktur ve orada $\varphi_1 > 0$ alabiliriz. $a$ ve $b$ noktalarındaki sıfırları basittir. Bu yüzden kabul edilebilir bir $y$ için $v = y / \varphi_1$ bölümü uçlara yakın sınırlıdır ve $(a, b)$ üzerinde sürekli ve parçalı olarak $C^1$'dir. $y = \varphi_1 v$ ile $p y'^2 = p \varphi_1'^2 v^2 + 2 p \varphi_1 \varphi_1' v v' + p \varphi_1^2 v'^2$ olur ve $(p \varphi_1')' = (q - \lambda_1 w) \varphi_1$ denklemi şunu verir:
$$ \big( p \varphi_1 \varphi_1' v^2 \big)' = (q - \lambda_1 w) \, y^2 + p \varphi_1'^2 v^2 + 2 p \varphi_1 \varphi_1' v v' . $$
İkisi birlikte şunu verir:
$$ p y'^2 + q y^2 = \lambda_1 w y^2 + p \varphi_1^2 v'^2 + \big( p \varphi_1 \varphi_1' v^2 \big)' . $$
$[a + \delta, b - \delta]$ üzerinde integral alın. Son terim iki uçtaki değerleri verir. $\delta \to 0$ iken bu değerler $0$'a yakınsar, çünkü orada $\varphi_1 \to 0$ olur ve $v$ ile $\varphi_1'$ sınırlı kalır. $y$'nin köşelerinde $v$ fonksiyonu süreklidir, bu yüzden parçaların katkıları birbirini götürür. Dolayısıyla şu bulunur:
$$ \int_a^b \big( p y'^2 + q y^2 \big) \, dt = \lambda_1 \int_a^b w y^2 \, dt + \int_a^b p \, \varphi_1^2 \, v'^2 \, dt \ge \lambda_1 \int_a^b w y^2 \, dt , $$
Eşitlik tam olarak her parçada $v' = 0$ olduğunda, yani $y$ bir $\varphi_1$ katı olduğunda sağlanır.

Madde 2. $c_j = \langle y, \varphi_j \rangle_w$ olsun ve $d_j = \langle L y / w, \varphi_j \rangle_w = \int \varphi_j \, L y \, dt$ olsun. @prop:strm-lagrange gereğince $d_j = \int y \, L \varphi_j \, dt = \lambda_j c_j$ olur. @thm:strm-expansion teoremindeki Parseval özdeşliğini $y + L y / w$ ve $y - L y / w$ için uygulayıp çıkarırsak şunu buluruz:
$$ \int_a^b y \, L y \, dt = \langle y, L y / w \rangle_w = \sum_j c_j d_j = \sum_{j \ge k} \lambda_j c_j^2 \ge \lambda_k \sum_{j \ge k} c_j^2 = \lambda_k \| y \|_w^2 . $$
Eşitlik tam olarak, $\lambda_j > \lambda_k$ olan her $j$ için $c_j = 0$ olduğunda, yani $y = c_k \varphi_k$ olduğunda sağlanır.
:::

Dirichlet dışındaki koşullarda kısmi integrasyonun sınır terimi sıfır olmaz. $p(a) y'(a) = \cot\alpha \, y(a)$ ve $p(b) y'(b) = \cot\beta \, y(b)$ ile şunu verir:
$$ \int_a^b y \, L y \, dt = \int_a^b \big( p y'^2 + q y^2 \big) \, dt + \cot\alpha \, y(a)^2 - \cot\beta \, y(b)^2 , $$
burada $\alpha = 0$ ya da $\beta = \pi$ olduğunda ilgili terim yazılmaz. Neumann koşulları hiç sınır terimi vermez. Teoremin 2. maddesi bu sol tarafla ifade edilmiştir. Bu yüzden böyle koşullarda bölümün payı iki sınır terimini de içerir.

## Test fonksiyonlarından üst sınırlar

Madde 1, her kabul edilebilir fonksiyonu $\lambda_1$ için bir üst sınıra çevirir. $\lambda_1 = 20.7923$ olan @ex:strm-euler örneğindeki tel için, düzgün telin $\sin \pi t$ biçimi $R[\sin \pi t] = 21.2242$ verir ve $t (1 - t)$ parabolü şunu verir:
$$ R[t (1 - t)] = \frac{\int_0^1 (1 - 2t)^2 \, dt}{\int_0^1 t^2 (1 - t)^2 (1 + t)^{-2} \, dt} = \frac{1/3}{0.015567} = 21.4126 . $$
Yoğunluk sol uçta daha büyüktür, bu yüzden en düşük modun maksimumu ortanın solunda, $t = 0.45$ noktasındadır. @fig:strm-rayleigh içindeki resim, maksimumunu kaydırabilen $y_c = t (1 - t)(1 + c t)$ ailesinin bölümünü gösteriyor. Minimumu $c = -0.35$ için $20.976$'dır ve $\lambda_1$'e $\%0.9$ içinde yakındır. Özdeğerdeki hata, biçimdeki hatadan çok daha küçüktür. $\varphi_1$'in yakınında bölüm, simetrik bir matriste olduğu gibi, fonksiyondaki değişimin yalnızca karesi kadar değişir.

::: figure fig:strm-rayleigh {fig=n4-strm-rayleigh width=1.0}
$y(0) = y(1) = 0$ ile $-y'' = \lambda y / (1 + t)^2$ teli için, $-0.84 \le c \le 0.66$ aralığında $y_c = t(1 - t)(1 + ct)$ fonksiyonunun Rayleigh bölümü $R[y_c]$ (sürekli çizgi) ve ilk özdeğer $\lambda_1 = 20.792$ (kesikli çizgi). Her değer $\lambda_1$'in üzerindedir. $c = -0.35$ için $20.976$ olan minimum, ondan $\%1$'den az yukarıdadır ve $R[y_0] = 21.413$'tür.
:::

Alt sınır için başka bir akıl yürütme gerekir. Burada $w \le 1$ olduğundan, $[0, 1]$ üzerindeki düzgün tel $-y'' = \lambda y$ için madde 1 gereğince her kabul edilebilir $y$ için $R[y] \ge \int y'^2 / \int y^2 \ge \pi^2$ olur. Böylece $9.87 \le \lambda_1 \le 20.98$ bulunur. Aynı şekilde $w \ge \frac14$ olması $\lambda_1 \le 4 \pi^2$ verir.

## Özdeğerlerin karşılaştırılması

Son paragraftaki sınırlar genel bir kuralın bir durumudur. $[a, b]$ üzerinde Dirichlet koşullu iki problemin katsayıları $p \le \tilde p$, $q \le \tilde q$ ve $w \ge \tilde w$ koşullarını sağlıyorsa, her kabul edilebilir $y$ için $R[y] \le \tilde R[y]$ olur ve madde 1 $\lambda_1 \le \tilde\lambda_1$ verir. Yani daha sert bir tel, daha güçlü bir geri çağırıcı kuvvet ya da daha hafif bir tel daha yüksek bir temel sese sahiptir. Kural, Courant'ın min-max ilkesiyle [@courant1920] bütün özdeğerler için geçerlidir:
$$ \lambda_k = \min_{E} \ \max \big\{ R[y] : y \in E , \ y \ne 0 \big\} , $$ {#eq:strm-minmax}
burada $E$, $a$ ve $b$ noktalarında sıfır olan, sürekli ve parçalı olarak $C^1$ fonksiyonlar uzayının $k$ boyutlu alt uzayları üzerinden geçer. Bu, @exr:sym-courant-fischer alıştırmasındaki sonucun operatörler için biçimidir ve özfonksiyonların bilinmesini gerektirmez. Bununla her $k$ için $\lambda_k \le \tilde\lambda_k$ olur ve @ex:strm-euler örneğindeki tel için $k^2 \pi^2 \le \lambda_k \le 4 k^2 \pi^2$ sınırları $\frac14 \le w \le 1$ koşulundan çıkar. N7, @eq:strm-minmax formülünü tersi kompakt olan öz-eşlenik operatörler için ispatlar ve N9 onu Laplace operatörünün özdeğerleri için kullanır.

::: check chk:strm-rayleigh
1. Dirichlet koşullu $[0, 1]$ üzerindeki $-y'' = \lambda y$ için $R[\sin \pi t]$ değerini hesaplayın.
2. $\min(t, 1 - t)$ çadırı neden kabul edilebilirdir ve $-y'' = \lambda y$ için Rayleigh bölümü nedir?
3. Bir telin $[0, 1]$ üzerinde $1 \le w \le 2$ yoğunluğu vardır. $\lambda_1$ için sınırlar verin.
:::
