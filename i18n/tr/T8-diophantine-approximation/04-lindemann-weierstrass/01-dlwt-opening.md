---
title: Bir bağıntı ve bütün eşlenikleri
source: content/T8-diophantine-approximation/04-lindemann-weierstrass/01-dlwt-opening.md
source_hash: "4a91c583"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$1 - \sqrt2\,e$ sıfır olabilir mi? Sıfırsa $e = 1/\sqrt2$ olur. Bu yüzden $e = 2.718\ldots$ değerini hesaplayıp sıfır olmadığını görebiliriz. Biz $e$'nin büyüklüğüne ihtiyaç duymayan bir gerekçe arıyoruz. Katsayısı eşlenik olan sayıyla çarpalım:
$$ (1 - \sqrt2\,e)(1 + \sqrt2\,e) = 1 - 2e^2 . $$ {#eq:dlwt-first-product}
Birinci çarpan sıfırsa $1 - 2e^2 = 0$ olur. Bu, $e$ için tam sayı katsayılı bir bağıntıdır ve @thm:dliu-e bunu dışlar. Öbür çarpanın sıfır olması gerekmez. O, katsayıları rasyonel yaptığı için oradadır.

Sayılar $1 - \sqrt2\,e = -2.8442\ldots$ ve $1 - 2e^2 = -13.7781\ldots$ olur. Aynı yolla, hepsi birden sıfır olmayan bütün $\beta_0, \dots, \beta_m$ cebirsel sayıları için $\beta_0 + \beta_1e + \dots + \beta_me^m \neq 0$ olur: katsayıların eşlenikleri üzerinden çarpın. Demek ki $e$, $\overline{\mathbb{Q}}$ üzerinde de aşkındır. $1 + e^{\sqrt2} - 3e^{\sqrt3}$ ifadesindeki gibi, üsler de cebirsel sayılar olabilir mi?

## Teoremin iki biçimi

::: theorem thm:dlwt-linear (Lindemann-Weierstrass teoremi, doğrusal biçim) {lean="none: the pinned Mathlib has only LindemannWeierstrass.exp_polynomial_approx; later versions have linearIndependent_exp"}
$\alpha_1, \dots, \alpha_n$ birbirinden farklı cebirsel sayılar, $\beta_1, \dots, \beta_n$ de hepsi birden sıfır olmayan cebirsel sayılar olsun. O zaman şu geçerlidir:
$$ \beta_1e^{\alpha_1} + \dots + \beta_ne^{\alpha_n} \neq 0 . $$
:::

Başka bir deyişle, $\alpha \in \overline{\mathbb{Q}}$ olmak üzere $e^\alpha$ sayıları $\overline{\mathbb{Q}}$ üzerinde doğrusal bağımsızdır. Bu önermeye ya da aşağıdakine **Lindemann-Weierstrass teoremi** (Lindemann-Weierstrass theorem) denir.

::: theorem thm:dlwt-independence (Lindemann-Weierstrass teoremi, bağımsız biçim) {lean="none: not in the pinned Mathlib; later versions have algebraicIndependent_exp"}
$\alpha_1, \dots, \alpha_n$, $\mathbb{Q}$ üzerinde doğrusal bağımsız cebirsel sayılar olsun. O zaman $e^{\alpha_1}, \dots, e^{\alpha_n}$ sayıları $\mathbb{Q}$ üzerinde cebirsel bağımsızdır.
:::

Neyin yeni olduğunu en iyi ikinci biçim gösterir. Örneğin $1$ ve $\sqrt2$, $\mathbb{Q}$ üzerinde doğrusal bağımsızdır, bu yüzden $e$ ile $e^{\sqrt2}$ arasında hiçbir polinom bağıntısı yoktur. Koşul gereklidir: $\alpha_3 = 2\alpha_1 - \alpha_2$ eşitliğinden $e^{\alpha_3}e^{\alpha_2} = (e^{\alpha_1})^2$ elde ederiz.

$\alpha_1 = 0$ ve $\alpha_2 = \alpha \neq 0$ için birinci biçim, $e^\alpha$ sayısının aşkın olduğunu söyler. Bu, A5'in ispatsız verdiği önermedir (@prop:aclo-hermite-lindemann). $\alpha = i\pi$ alınınca yeniden @thm:dliu-pi elde edilir.

::: proposition prop:dlwt-equivalent (İki biçim denktir) {lean="none: a step of the proof on paper"}
@thm:dlwt-linear ve @thm:dlwt-independence teoremlerinin her biri öbürünü gerektirir. Doğrusal biçim ayrıca, ikinci biçimdeki $e^{\alpha_i}$ sayılarının $\overline{\mathbb{Q}}$ üzerinde cebirsel bağımsız olmasını gerektirir.
:::

Birinci yön, üsler üzerine bir gözlem ister. İkinci yön için üsleri bir tabanda yazar ve bir ortak payda kullanırız.

::: proof
*Doğrusal biçimden bağımsız biçime.* $\alpha_1, \dots, \alpha_n$ cebirsel ve $\mathbb{Q}$ üzerinde doğrusal bağımsız olsun. $P \neq 0$ da $x_1, \dots, x_n$ değişkenlerinin, katsayıları $\overline{\mathbb{Q}}$ içinde olan bir polinomu olsun. $P = \sum_kp_kx^k$ yazalım. Burada $k = (k_1, \dots, k_n)$ sonlu sayıda üs vektörünü tarar ve $p_k \neq 0$ olur. O zaman şu geçerlidir:
$$ P(e^{\alpha_1}, \dots, e^{\alpha_n}) = \sum_kp_ke^{k_1\alpha_1 + \dots + k_n\alpha_n} . $$ {#eq:dlwt-monomials}
Farklı $k$ ve $k'$ vektörleri farklı üsler verir. Gerçekten, $\sum_ik_i\alpha_i = \sum_ik'_i\alpha_i$ eşitliğinden tam sayı katsayılı $\sum_i(k_i - k'_i)\alpha_i = 0$ eşitliğini elde ederiz, dolayısıyla $k = k'$ olur. Demek ki @eq:dlwt-monomials, @thm:dlwt-linear içindeki gibi bir toplamdır ve sıfır değildir.

*Bağımsız biçimden doğrusal biçime.* Birbirinden farklı $\alpha_i$ sayılarıyla $\sum_{i=1}^n\beta_ie^{\alpha_i} = 0$ olduğunu varsayalım. $\beta_i = 0$ olan terimleri atalım. $\beta_1 \neq 0$ olan bir $\beta_1e^{\alpha_1}$ terimi tek başına sıfır değildir. Bu yüzden geriye en az iki terim kalır ve üslerden biri $0$'dan farklıdır. Dolayısıyla üslerin gerdiği $\mathbb{Q}$-vektör uzayının, $m \geq 1$ olmak üzere, bir $\gamma_1, \dots, \gamma_m$ tabanı vardır. $\alpha_i$ sayılarının bu tabandaki koordinatları rasyoneldir. $d$ bir ortak payda ve $\delta_j = \gamma_j/d$ olsun. O zaman $k_{ij} \in \mathbb{Z}$ için $\alpha_i = \sum_{j=1}^mk_{ij}\delta_j$ olur. $\delta_j$ sayıları cebirseldir ve $\mathbb{Q}$ üzerinde doğrusal bağımsızdır. @thm:dlwt-independence gereğince $y_j = e^{\delta_j}$ sayıları $\mathbb{Q}$ üzerinde cebirsel bağımsızdır. Bütün $i$ ve $j$ için $k_{ij} + M \geq 0$ olacak şekilde bir $M$ tam sayısı seçelim. Bağıntıyı $(y_1 \cdots y_m)^M$ ile çarpalım:
$$ P(y_1, \dots, y_m) = 0 \quad\text{burada}\quad P = \sum_{i=1}^n\beta_ix_1^{k_{i1}+M} \cdots x_m^{k_{im}+M} . $$
$\alpha_i$ sayıları birbirinden farklıdır, bu yüzden tek terimliler de birbirinden farklıdır ve $P \neq 0$ olur.

$P$'nin katsayıları cebirseldir, rasyonel değildir. $L$, $\mathbb{C}$ içinde bu katsayıları içeren ve $\mathbb{Q}$ üzerinde Galois olan bir sayı cismi, grubu da $G$ olsun. $P^\sigma$, $\sigma \in G$ elemanının katsayılara uygulanmasıyla $P$'den elde edilen polinom olsun. $R = \prod_{\sigma \in G}P^\sigma$ çarpımı, katsayılarına $G$'nin bir elemanı uygulanınca değişmez, bu yüzden katsayıları rasyoneldir (@thm:ftgt-galois-equiv). Bu çarpım sıfır değildir, çünkü bir cisim üzerindeki polinom halkasının sıfır böleni yoktur. Ama $R(y_1, \dots, y_m) = 0$ olur, çünkü $P$ çarpanlardan biridir. Bu, $y_j$ sayılarının bağımsızlığıyla çelişir.
:::

Son paragraf, @eq:dlwt-first-product eşitliğindeki yöntemin polinomlar için olanıdır. Onu iki kez daha kullanacağız. Doğrusal biçimi ispatlamak yeterlidir ve bu, sonraki dört kısmı alır.

## İspatın planı

1. Bağıntının yerine, katsayıları tam sayı olan ve üsleri tam eşlenik kümeleri hâlinde gelen, her kümede katsayıları eşit olan bir bağıntı koyun (@sec:dlwt-ring ve @sec:dlwt-reduction).
2. Her $\alpha_i$ üssü için bir $f_i$ yardımcı fonksiyonu alın ve Hermite'in integrallerinden bir $J_i$ sayısı kurun. Bağıntı, $J_i$'yi türev değerlerinin bir toplamına dönüştürür (@sec:dlwt-integrals).
3. $N = J_1 \cdots J_n$ çarpımı bir rasyonel tam sayıdır. $((p-1)!)^n$ ile bölünür ve sıfır değildir (@sec:dlwt-proof).
4. İntegraller, bir $c$ sabitiyle $\lvert N\rvert \leq c^p$ verir. Büyük bir $p$ asalı için bu, $((p-1)!)^n$ sayısından küçüktür ve bu bir çelişkidir.

Bu ispat Baker'ı izler [@baker1975b, Bölüm 1]. Lindemann teoremi 1882'de ifade etti [@lindemann1882], ilk tam ispatı da 1885'te Weierstrass verdi [@weierstrass1885b].

::: example ex:dlwt-degree-sine (Bir derece ve bir radyan)
$\sin 1^\circ$ aşkın mıdır? Bir derece $\frac{\pi}{180}$'dir. $\zeta = e^{i\pi/180}$ sayısı $\zeta^{360} = 1$ eşitliğini sağlar, bu yüzden cebirseldir. $\sin1^\circ = \frac{\zeta - \zeta^{-1}}{2i} = 0.01745\ldots$ sayısı da öyledir. Burada $i\pi/180$ üssü cebirsel değildir ve teorem hiçbir şey söylemez. Ama açı radyan cinsinden olunca $2i\sin1 = e^i - e^{-i}$ ifadesinin üsleri cebirseldir. $s = \sin 1$ cebirselse $e^i - e^{-i} - 2is\,e^0 = 0$, birbirinden farklı $i$, $-i$, $0$ üsleriyle bir bağıntıdır. Demek ki $\sin 1 = 0.84147\ldots$ aşkındır.
:::

::: check chk:dlwt-opening
1. $1 - \zeta e$ ifadesinin, birin üç küpkökü $\zeta$ üzerinden çarpımını açın.
2. $e^{\sqrt2}$ ve $e^{\sqrt8}$ cebirsel bağımsız mıdır? Üslerdeki sorun nedir?
3. İspatın ikinci yarısında $n = 2$, $\alpha_1 = \frac12$, $\alpha_2 = -\frac13$ olsun. $\delta_1$'i, $k_{i1}$ sayılarını ve en küçük $M$'yi verin.
:::
