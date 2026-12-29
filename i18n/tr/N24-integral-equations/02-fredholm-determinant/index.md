---
title: Fredholm denklemleri ve Fredholm determinantı
source: content/N24-integral-equations/02-fredholm-determinant/index.md
source_hash: "82e6cb2f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n$ bilinmeyenli $n$ doğrusal denklemden oluşan bir sistemin, tam olarak bir çözümü olup olmadığını söyleyen bir sayısı, determinantı vardır. Bir $u - \lambda K u = g$ integral denklemi, sonsuz çoklukta bilinmeyeni, yani $u(x)$ değerleri olan bir sistem gibidir. İntegralin yerine bir toplam koyar ve sonlu bir sistem elde ederiz. Terimlerin sayısı büyürken bu sistemlerin determinantlarının bir limiti vardır; Ivar Fredholm 1903'te bu limit için bir seri yazdı. Limit, bütün düzlemde holomorf olan bir $D(\lambda)$ fonksiyonudur ve sıfırları, $g = 0$ olan denklemin bir $u \ne 0$ çözümü olduğu $\lambda$'lardır.

::: figure fig:fdet-sine {fig=n24-fdet-sine width=0.82}
$-4 \le \lambda \le 100$ için $D(\lambda) = \frac{\sin \sqrt\lambda}{\sqrt\lambda}$ fonksiyonu. $[0, 1]$ üzerindeki $\min(x, y) - xy$ çekirdeğinin determinantıdır. Resimdeki sıfırları $\pi^2, 4\pi^2, 9\pi^2$'dir. Bu aralıkta, $u(0) = u(1) = 0$ ile $-u'' = \lambda u$ denkleminin ancak ve ancak bu $\lambda$'lar için bir $u \ne 0$ çözümü vardır.
:::

Sonlu ranklı çekirdekler için determinant bir polinomdur. $|x - y|^{-\alpha}$ gibi çekirdekler için bir teorem, çözümleri hiçbir determinant olmadan sayar. Sonra $D(\lambda)$'yı kurar, çözümü Cramer kuralındaki gibi bir oran olarak bulur ve $D$'nin her özdeğerin katlılığını da bildiğini gösteririz. Ardından N5'in tam fonksiyonlar için çarpım formülü, çekirdeğin integrallerini özdeğerler üzerinden toplamlara dönüştürür.

$D(\lambda)$ serisi, köşegen üzerindeki $k(x, x)$ değerlerine ihtiyaç duyar. Bir Hilbert uzayı üzerindeki bir operatörün köşegeni yoktur. Son iki kısım, yalnızca operatöre ihtiyaç duyan iki determinant tanımlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- dejenere çekirdekli bir integral denklemini çözmek ve karakteristik değerlerini bir matristen bulmak;
- zayıf tekilliği olan bir çekirdekli bir denklemin çözümü olup olmadığına devrik denklemle karar vermek;
- $D(\lambda)$'yı seriden, matrislerin bir limitinden ve özdeğerlerden hesaplamak ve büyümesini sınırlamak;
- $u - \lambda K u = g$'nin çözümünü $\lambda$'nın iki tam fonksiyonunun bir oranı olarak yazmak;
- bir özdeğerin katlılığını $D$'nin bir sıfırının mertebesinden okumak;
- bütün özdeğerler üzerinden $\sum \mu_j^n$ gibi toplamları çekirdeğin integrallerinden hesaplamak ve $n = 1$'e ne zaman izin olduğunu söylemek;
- birim operatör ile iki Hilbert-Schmidt operatörünün çarpımının toplamının determinantını, çarpım kuralı ve türeviyle birlikte kullanmak.

## Ön koşullar

N7'den kompakt operatörler ve onların alternatifi gerekir (@prop:fred-ideal, @thm:fred-riesz, @prop:fred-chains, @thm:fred-alternative, @prop:fred-solvability, @thm:fred-spectrum). Schur testi (@prop:bop-schur), Riesz-Fréchet teoremi (@thm:hilb-riesz-frechet) ve Hilbert-Schmidt operatörleri ile çekirdekleri (@def:cst-hilbert-schmidt, @prop:cst-hs-compact, @thm:cst-hilbert-schmidt-kernel) de gerekir. Bir Hilbert uzayında $\langle x, y \rangle$ iç çarpımı $y$'ye göre doğrusal, $x$'e göre eşlenik doğrusaldır.

N5'ten Cauchy kestirimleri (@thm:cif-estimates), holomorf fonksiyonların limitleri (@thm:cif-weierstrass), bir tam fonksiyonun mertebesi ve Hadamard'ın çarpımlar üzerine teoremi (@def:ent-order, @thm:ent-hadamard) gerekir.

N3'ten Arzelà-Ascoli ve Stone-Weierstrass teoremleri (@thm:asc-arzela-ascoli, @cor:sw-several-variables) gerekir. A1 ve A2'den determinantlar, karakteristik polinomun katsayıları (@prop:eig-charpoly-coefficients), Gram-Schmidt yöntemi ve Schur biçimi (@alg:cip-gram-schmidt, @thm:spec-schur) gerekir.

Fonksiyonların değerleri karmaşıktır ve $\log$ doğal logaritmadır. $\lambda$ harfi $K$'nin önündeki çarpandır, $\mu$ ise $K$'nin bir özdeğeridir.
