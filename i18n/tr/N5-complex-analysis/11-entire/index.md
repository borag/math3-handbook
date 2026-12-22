---
title: Tam fonksiyonlar ve Weierstrass çarpımları
source: content/N5-complex-analysis/11-entire/index.md
source_hash: "428d4ea5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir polinom, bir sabit çarpan farkıyla sıfırlarıyla belirlenir: $p(z) = c \prod_k (z - a_k)$. Euler, aynı şeyin sinüs için de geçerli olup olmadığını sordu. Sinüsün sıfırları tam sayılardır ve Euler şunu yazdı:
$$ \sin \pi z = \pi z \Big( 1 - \frac{z^2}{1^2} \Big) \Big( 1 - \frac{z^2}{2^2} \Big) \Big( 1 - \frac{z^2}{3^2} \Big) \cdots , $$
yani sonsuz dereceli bir polinom. @fig:ent-opening içindeki resim, gerçek sayı doğrusu üzerinde ilk kısmi çarpımları gösteriyor. Her birinin sıfırları doğru yerdedir ve daha çok çarpan girdikçe çarpımlar $\sin \pi x$'e yaklaşır.

::: figure fig:ent-opening {fig=n5-ent-opening width=0.58}
$N = 1$, $3$ ve $10$ için $P_N(x) = \pi x \prod_{n=1}^{N} (1 - x^2/n^2)$ kısmi çarpımları (ince) ve $\sin \pi x$ (kalın), $-3 \le x \le 3$ için. $P_N$ çarpımının sıfırları $0, \pm 1, \dots, \pm N$'dir. $x = 1/2$ noktasında değerler $1.178$, $1.074$ ve $1.024$'tür, limit ise $1$'dir.
:::

Bu bölüm Euler'in fikrini her [[entire-function]] için kesin hâle getirir. İlk iki kısımda bir sonsuz çarpımın ne zaman yakınsadığını söylüyor ve Euler formülünü ispatlıyoruz; Wallis çarpımı ve $\sum 1/n^2 = \pi^2/6$ bunun sonuçlarıdır.

$1 - z/a$ çarpanları her zaman yetmez: $a_n$ sıfırları yavaş büyüyorsa $\prod (1 - z/a_n)$ çarpımı ıraksar. Weierstrass üstel çarpanlar ekledi ve yığılma noktası olmayan herhangi bir sıfır kümesine sahip bir tam fonksiyon kurdu. Mittag-Leffler teoremi aynı işi kutuplar ve esas kısımlar için yapar.

Bölümün ikinci yarısı, bir fonksiyonun sıfırlarını büyümesine bağlar. Bunu Jensen formülü, mertebe ve Hadamard teoremi aracılığıyla yapar. Son kısım diske döner. Orada sonlu Blaschke çarpımları polinomların rolünü oynar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir sonsuz çarpımın ne zaman yakınsadığına karar vermek ve holomorf fonksiyonların bir çarpımının ne zaman holomorf olduğunu belirlemek;
- sinüs için çarpım formülünü ispatlamak ve onu toplamlar ve Wallis çarpımı için kullanmak;
- verilen sıfırlara sahip bir tam fonksiyon ile verilen kutuplara ve esas kısımlara sahip bir meromorf fonksiyon kurmak;
- sıfırları saymak için Jensen formülünü kullanmak;
- bir tam fonksiyonun mertebesini bulmak ve onu bir çarpım olarak yazmak için Hadamard teoremini kullanmak;
- çembere kadar sürekli olan, diski kendi üzerine gönderen holomorf dönüşümleri betimlemek;
- sinüsün kısmi çarpımlarını hatalarıyla birlikte hesaplamak ve Jensen formülünü yamuk kuralıyla kontrol etmek.

## Ön koşullar

N1'den gerekenler: seriler için [[absolute-convergence]] ve Wallis çarpımı (@thm:wallis-product). Bölüm 2'den gerekenler: esas logaritma (@def:cps-principal-log) ve M-testi (@prop:cps-m-test). Bölüm 3'ten gerekenler: basit bağlantılı bölgelerde logaritmalar (@cor:cint-log-simply-connected). Bölüm 4'ten gerekenler: [[order-of-zero]] (@def:cif-order-of-zero), [[liouville-theorem]] ve @thm:cif-weierstrass ile birlikte [[locally-uniform-convergence]]. Bölüm 5'ten gerekenler: bir kutup için [[principal-part]] ve [[meromorphic-function]]. Bölüm 6'dan gerekenler: @sec:res-sums kısmındaki toplamlar. Bölüm 8'den gerekenler: [[mean-value-property]] ve Schwarz formülü (@prop:harm-schwarz-formula). Bölüm 9'dan gerekenler: [[disc-automorphism]] (@thm:conf-disc-automorphisms).
