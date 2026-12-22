---
title: "Bağlantı: sistemler için Newton yöntemi ve Newton sisteminin maliyeti"
source: content/C4-optimization/08-newton-quasi-newton/07-qnwt-link-c1.md
source_hash: "c24e586d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümün yöntemleri $\nabla f(x) = 0$ denklemini çözer, C1 ise doğrusal olmayan denklemleri çözer. C3 her adımın içindeki doğrusal sistemleri çözer. Bu kısım üçünü birbirine bağlar. Sonraki bölümler bu kısma bağlı değildir.

## Denklem sistemi olarak minimizasyon {#sec:qnwt-link-systems link=C1,C3}

[[newton-method-systems|Sistemler için Newton yöntemi]] (@def:nle-newton-system), $F(x) = 0$ denklemini $J_F(x_k) p_k = -F(x_k)$ adımlarıyla çözer. $F = \nabla f$ alınırsa $F$'nin Jacobi matrisi Hesse matrisi $\nabla^2 f$ olur ve adım, @eq:qnwt-newton-system ile verilen Newton adımıdır. Demek ki minimizasyon için Newton yöntemi, $\nabla f = 0$ sistemi için Newton yöntemidir. $\nabla^2 f(x^*) \succeq \mu I$ olsun ve $\nabla^2 f$ $L$-Lipschitz olsun. O zaman @thm:nle-newton-system, $\lVert \nabla^2 f(x^*)^{-1} \rVert \le 1/\mu$ ile geçerlidir ve yarıçapı $\mu/(2L)$'nin altında olan bir yuvarda $(2L/\mu) \lVert e_k \rVert^2$ hata sınırını verir. @thm:qnwt-local-quadratic aynı yuvarda $L/\mu$ çarpanını verir.

Minimizasyon bir yapı ekler ve yöntemler bu yapıyı kullanır.

| | C1: $F(x) = 0$ | bu bölüm: $f$'yi minimize etmek |
| --- | --- | --- |
| matris | $J_F(x)$, herhangi bir kare matris | $\nabla^2 f(x)$, simetrik |
| çözüm | pivotlamalı LU, $2n^3/3$ flop | Cholesky, $n^3/3$ flop |
| ilerlemenin ölçüsü | $\lVert F(x) \rVert$ | $f(x)$ değeri |
| başka çözümler | yok | maksimumlar ve eyer noktaları |
| yarı Newton güncellemesi | Broyden, rank bir | BFGS, rank iki, simetrik |

Bir maksimum ya da bir eyer noktası da $\nabla f = 0$ denklemini sağlar. Denklem farkı görmez ama $f$ değeri görür. Bu yüzden doğru araması ve güven bölgesi testi $f$'yi kullanır ve pozitif tanımlı bir matris adımı bir iniş yönü yapar.

### Kiriş yöntemi

Tek değişkende kiriş denklemi @eq:qnwt-secant şöyle yazılır: $b_{k+1} (x_{k+1} - x_k) = f'(x_{k+1}) - f'(x_k)$. Bu denklem $b_{k+1}$ sayısını belirler: $f'$ kirişinin eğimi. $x_{k+2} = x_{k+1} - f'(x_{k+1})/b_{k+1}$ adımı, $f'$'ye uygulanan [[secant-method|kiriş yöntemidir]] (@def:nle-secant). $f'''$ sınırlı olduğunda, $f''(x^*) > 0$ olan bir minimum noktasının yakınında, @thm:nle-secant-order gereğince mertebesi $(1 + \sqrt5)/2 \approx 1.618$'dir. Bu, @def:nle-superlinear anlamında [[superlinear-convergence|süperlineer yakınsama]]dır.

$n$ değişkende kiriş denklemi, simetrik bir matrisin $n(n+1)/2$ elemanı için $n$ denklem verir. Bu yüzden bir yöntem birçok güncelleme arasından seçim yapmak zorundadır. $F(x) = 0$ için Broyden yöntemi [@broyden1965], Frobenius normunda en küçük değişikliği alır:
$$ B_{k+1} = B_k + \frac{(y_k - B_k s_k) s_k^{\mathsf T}}{s_k^{\mathsf T} s_k} , $$
Bu, rankı bir olan ve simetrik olmayan bir matristir [@nocedal2006, Bölüm 11]. BFGS matrisi simetrik ve pozitif tanımlı tutar ve @thm:qnwt-bfgs-superlinear süperlineer yakınsamayı korur.

### Newton sisteminin maliyeti

Bir Newton adımı için Hesse matrisi ve yaklaşık $n^3/3$ flopluk bir [[cholesky-factorization|Cholesky ayrışımı]] gerekir (A1'deki @alg:cholesky, C3'ün Bölüm 3'ünde yeniden ele alınır). Bir BFGS adımı $O(n^2)$ maliyetlidir ve $n^2$ sayı saklar. Bir L-BFGS adımı $O(mn)$ maliyetlidir (@prop:qnwt-two-loop) ve $2mn$ sayı saklar. $n = 10^4$ ve bellek $m = 10$ için:

| yöntem | adım başına flop | saklanan sayı |
| --- | --- | --- |
| Cholesky ile Newton | $3.3 \cdot 10^{11}$ | $10^8$ |
| BFGS | yaklaşık $10^9$ | $10^8$ |
| L-BFGS | yaklaşık $8 \cdot 10^5$ | $2 \cdot 10^5$ |

Büyük Hesse matrisleri çoğunlukla seyrektir. Örneğin $f$, her biri birkaç değişkene bağlı terimlerin toplamı olduğunda böyledir. O zaman C3'ün seyrek Cholesky ayrışımı çok daha az işlem gerektirir. Dolgu, değişkenlerin sırasına bağlıdır (@thm:spm-fill-path). $k \times k$ ızgarasının matrisi için iç içe bölme $O(k^3)$ flop gerektirir (@thm:spm-nested-dissection-grid). Bu, $n = k^2$ için $O(n^{3/2})$'dir.

### Kesin olmayan Newton

Seyrek bir ayrışım bile çok pahalı olduğunda, kesin olmayan Newton yöntemleri Newton sistemini yalnızca yaklaşık olarak çözer. [[conjugate-gradient|Eşlenik gradyan yöntemi]] (C3'teki @alg:cgm-cg), $\nabla^2 f(x_k) p = -\nabla f(x_k)$ sistemi üzerinde çalışır ve şu koşulda durur:
$$ \lVert \nabla^2 f(x_k) p + \nabla f(x_k) \rVert \le \eta_k \lVert \nabla f(x_k) \rVert . $$ {#eq:qnwt-inexact}
$\eta_k \to 0$ ise $x^*$ yakınında yakınsama süperlineerdir, $\eta_k = O(\lVert \nabla f(x_k) \rVert)$ ise karesel olur [@nocedal2006, Teorem 7.2]. Eşlenik gradyan yöntemi yalnızca $\nabla^2 f(x) v$ çarpımlarını ister. Bir çarpım yaklaşık bir gradyan hesabı daha tutar: $(\nabla f(x + hv) - \nabla f(x))/h$ farkıyla ya da, kesin olarak, otomatik türev almayla hesaplanır. Böylece Hesse matrisi hiç oluşturulmaz. İç adımların sayısı Hesse matrisinin koşul sayısına bağlıdır (@cor:cgm-kappa-bound). Hesse matrisi pozitif tanımlı değilse yöntem, eşlenik gradyan yinelemesini negatif eğrilikli bir yönde durdurur [@nocedal2006, Kısım 7.1].

::: check chk:qnwt-link-systems
$f(x) = x^4/4 - x$ olsun. $x_0 = 2$ ve $x_1 = 1.5$ noktalarından $f'$ üzerinde kiriş yönteminin bir adımını, $x_1 = 1.5$ noktasından da bir Newton adımını yapın. Sonra $n = 10^5$ ve $m = 10$ için yoğun bir BFGS matrisinin belleğini L-BFGS'nin belleğiyle, çift duyarlıklı sayılar için bayt cinsinden karşılaştırın.
:::
