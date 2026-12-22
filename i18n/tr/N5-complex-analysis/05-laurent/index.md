---
title: Laurent serisi ve yalıtılmış tekil noktalar
source: content/N5-complex-analysis/05-laurent/index.md
source_hash: "db707a40"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f(z) = 1/(z(z - 1))$ fonksiyonu, $0$ ve $1$ noktaları çıkarılmış düzlemde holomorftur. $0$ çevresinde hiçbir kuvvet serisi onu temsil edemez, çünkü $0$ yakınında sınırlı değildir. Ama negatif kuvvetler içeren bir seri onu temsil edebilir. $0 < |z| < 1$ için $f(z) = -z^{-1} - 1 - z - z^2 - \cdots$ olur, $|z| > 1$ için de $f(z) = z^{-2} + z^{-3} + \cdots$ olur. Her seri, merkez çevresindeki bir halka üzerinde yakınsar ve halka, $f$'nin tanımlı olmadığı bir noktada biter. @fig:laur-opening halkaları gösteriyor.

::: figure fig:laur-opening {fig=n5-laur-opening width=0.9}
$f(z) = 1/(z(z - 1))$ fonksiyonunun $z - c$ kuvvetlerinin toplamı olduğu üç halka. (a) $c = 0$ çevresinde: $0 < |z| < 1$ delinmiş diski ve $1$ noktasından geçen birim çemberin dışı olan $|z| > 1$. (b) $c = 1$ çevresinde: $0 < |z - 1| < 1$ delinmiş diski. Her halka, $f$'nin tanımlı olmadığı $0$ ve $1$ noktalarında biter.
:::

Böyle bir seri bir Laurent serisidir. İlk kısım, bir halka üzerinde holomorf olan her fonksiyonun bir Laurent serisinin toplamı olduğunu ve katsayıların çemberler üzerindeki integrallerle verildiğini gösterir. İkinci kısım, bilinen kuvvet serilerinden Laurent serilerini hesaplar. $z/(e^z - 1)$ fonksiyonunun katsayıları olarak Bernoulli sayılarını bulur.

Bir fonksiyonun tanımlı olmadığı ama küçük bir delinmiş disk üzerinde holomorf olduğu noktaya yalıtılmış tekil nokta denir. Delinmiş disk üzerindeki Laurent serisi bu noktaları üç türe ayırır. Kaldırılabilir tekil noktada fonksiyon, holomorf bir fonksiyona genişler. Kutupta fonksiyon, $1/(z - a)$'nın bir kuvveti gibi $\infty$'a gider. Esaslı tekil noktada fonksiyonun değerleri her karmaşık sayıya yaklaşır. $\infty$ noktası da aynı şemaya uyar. Bunun bir sonucu olarak, bütün Riemann küresi üzerinde meromorf olan bir fonksiyon rasyonel bir fonksiyondur ve ispat onun basit kesirlerini verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir fonksiyonun holomorf olduğu her halka üzerinde Laurent serisini bulmak ve katsayılarını integraller olarak bulmak;
- bir yalıtılmış tekil noktanın kaldırılabilir mi, kutup mu, esaslı mı olduğuna karar vermek ve bir kutbun mertebesini bulmak;
- bir fonksiyonun tekil nokta yakınındaki davranışını bulmak için Riemann teoremini ve Casorati-Weierstrass teoremini kullanmak;
- bir fonksiyonun $\infty$ noktasındaki tekilliğini bulmak ve bir rasyonel fonksiyonu bir polinom ile esas kısımlarının toplamı olarak yazmak;
- yamuk kuralıyla, bir çember üzerindeki değerlerden Laurent katsayılarını hesaplamak.

## Ön koşullar

N1'den geometrik seriyi ve basit kesirlere ayırmayı (@thm:partial-fractions) bilmeniz gerekir. Bölüm 2'den kuvvet serilerini ve yakınsaklık disklerini (@thm:cps-cauchy-hadamard, @thm:cps-holomorphic) ile üstel fonksiyonu ve sinüsü (@thm:cps-exp-periodic) bilmeniz gerekir. Bölüm 3'ten çemberler üzerindeki integralleri (@prop:cint-circle-powers), uzunluk kestirimini (@thm:cint-estimate) ve düzgün bir limitin integrallerinin limitini (@prop:cint-uniform-limit) bilmeniz gerekir. Bölüm 4'ten bir dairesel halka üzerinde [[cauchy-integral-formula|Cauchy integral formülünü]] (@eq:cif-annulus), holomorf bir fonksiyonun Taylor serisini (@thm:cif-analytic), [[order-of-zero|sıfırın mertebesini]] (@def:cif-order-of-zero, @prop:cif-factor) ve [[liouville-theorem|Liouville teoremini]] (@thm:cif-liouville) bilmeniz gerekir.
